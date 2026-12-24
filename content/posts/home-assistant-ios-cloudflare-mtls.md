+++
title = 'Securing Home Assistant on iOS with Cloudflare Tunnel and client certificates'
date = 2026-12-24T21:00:00+01:00
draft = false
tags = ['home-assistant', 'cloudflare', 'mtls', 'ios', 'security', 'nixos']
+++

Home Assistant is the one service in my homelab that I really do not want exposed to the internet with just a login form. The iOS companion app needs to reach it from anywhere, though, and Cloudflare Access - which works nicely in a browser - does not play well with native apps that cannot complete an interactive SSO flow.

<!--more-->

The setup I describe here uses two separate hostnames:

- `ha.example.com` for browsers, protected by Cloudflare Access (passkeys, with Google as a fallback);
- `ha-ios.example.com` for the Home Assistant companion app, protected by a client certificate at the Cloudflare edge.

The request path for the app looks like this:

```mermaid
flowchart TD
    phone["iPhone<br/>(client certificate)"] --> edge["Cloudflare edge<br/>TLS terminates here"]
    edge -->|"WAF: verified, unrevoked,<br/>pinned certificate?"| tunnel["Cloudflare Tunnel<br/>(cloudflared on NixOS)"]
    tunnel --> ha["Home Assistant :8123"]
```

Cloudflare blocks requests without the certificate before they ever reach the tunnel. Home Assistant still requires its own login on top of that, so the phone has to get past two independent checks.

## A note on app support

This was not always possible on iOS. Android has supported client certificates
for years; the relevant Android companion-app change was merged in July 2022.
The iOS companion app only gained mTLS support in 2026: experimental support
landed in app version 2026.4.0 (April 2026), 2026.4.1 improved certificate
compatibility, and 2026.8.0 fixed widgets, Assist audio, and certificate import
during server setup for mTLS servers. Version 2026.9.1 added a prompt when a
server requires or rejects a certificate.

So if you tried this earlier and concluded that only Android could do it, that
was correct at the time. Use a current iOS app (2026.9.1 or newer; I tested
2026.12.0). Apple Watch and some background operations are still rough edges.

## Protect the browser hostname with passkeys

The browser hostname is only as strong as its Access login. Google plus MFA
works, and it is what many homelab setups use, but "MFA" covers a wide range of
authenticators. SMS and email codes can be intercepted, TOTP codes can be
phished, and push-based MFA can be worn down with repeated prompts.

Cloudflare Access now supports passkeys natively as an identity provider, so
you no longer need Google (or another external IdP) just to get a strong login:

1. In **Zero Trust → Integrations → Identity providers**, add **Passkeys**.
2. Open the application in **Access controls → Applications**, enable passkeys
   under its login methods, and keep the existing e-mail/group policy.
3. Enroll at least two passkeys - for example, the phone and a hardware
   security key - before removing the old login methods. A single synced
   passkey is convenient, but it should not be your only way in.
4. Keep Google or one-time PIN as a temporary fallback until you have verified
   the passkeys from a clean browser session, then disable the fallback for
   this application.

A passkey on a hardware key with a PIN or biometric check is the strongest
option: it is phishing-resistant, bound to the site, and does not rely on a
shared secret or a code you can be tricked into typing somewhere else. A
passkey stored in a password manager is much more convenient and still
phishing-resistant, but its security then depends on the password manager's
sync and account protection.

Passkeys are only one part of the picture: the Cloudflare account itself
should also be protected with passkeys or hardware security keys. Someone who
can log in to the Cloudflare dashboard can change the Access policy and the WAF
rule, so protecting that account is at least as important as protecting Home
Assistant.

## Two kinds of mTLS at Cloudflare

This was the first thing that tripped me up. Cloudflare has two similarly named features:

- **Access mTLS** is configured as an Access policy and currently requires an Enterprise or pay-as-you-go Zero Trust plan.
- **Zone-level Client Certificates** are available on the free plan (up to 100 active certificates per zone). You upload or generate a certificate in SSL/TLS → Client Certificates, associate it with a hostname, and enforce it with a WAF custom rule.

For a personal homelab the second option is the one to use. The [Cloudflare Client Certificates docs](https://developers.cloudflare.com/ssl/client-certificates/) describe the mechanism, and the [mTLS learning path](https://developers.cloudflare.com/learning-paths/mtls/mtls-cloudflare/) compares it with Access mTLS.

There is one important detail: enabling a client certificate on a hostname only makes Cloudflare *request* a certificate. It does not reject requests without one. The block has to come from a WAF rule.

## 1. Publish a second hostname through the tunnel

Keep the browser and app hostnames separate. Add a proxied CNAME for `ha-ios.example.com` pointing to `<tunnel-uuid>.cfargotunnel.com`, then add the hostname to the tunnel's ingress rules pointing at the same Home Assistant origin as the browser hostname.

My tunnel is remote-managed, so DNS and ingress live in Cloudflare rather than in the NixOS configuration. The `cloudflared` side only needs the tunnel credentials. On NixOS it looks roughly like this:

```nix
sops.secrets.cloudflared_credentials = {
  sopsFile = ../../secrets/cloudflared.yaml;
};

services.cloudflared = {
  enable = true;
  tunnels."<tunnel-uuid>" = {
    credentialsFile = config.sops.secrets.cloudflared_credentials.path;
    default = "http_status:404";
  };
};
```

For a remotely-managed tunnel, add the public hostname in the Cloudflare dashboard (or via the tunnel configuration API). Do not add an Access application for `ha-ios.example.com` - the companion app should reach it through the certificate rule, not through an interactive login page.

## Why not reuse the browser hostname?

The browser hostname is not "open" in the sense of being unprotected - it sits
behind Cloudflare Access (passkeys, with Google as a fallback), and Home Assistant still requires its
own login after that. The problem is that the companion app cannot complete the
interactive Access login flow.

You could try to use one hostname for both, but then you have to pick a single
enforcement path for two very different clients. With Access on the hostname,
the app gets stuck at the SSO prompt. If you remove Access and rely only on
mTLS, every browser on every device also needs a client certificate. You can
require both, but that adds friction for humans and still leaves the app
dealing with an Access policy it cannot satisfy.

Two hostnames keep the browser flow (Access) and the app flow (mTLS) independent:
each client only sees the gate it can actually handle. The important point is
that the main hostname must stay protected by Access - the separate app
hostname is not a substitute for securing the browser URL. Both hostnames end
up at the same Home Assistant instance and the same HA login.

## 2. Create a certificate for the iPhone

Generate the key and CSR locally, so the private key never leaves the machine:

```bash
umask 077
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out iphone.key
openssl req -new -sha256 -key iphone.key \
  -subj "/CN=ha-ios-iphone" -out iphone.csr
```

In Cloudflare, go to **SSL/TLS → Client Certificates → Add Certificate**, choose the Cloudflare-managed CA, and paste the CSR. Pick a validity period you will remember to renew. Download the issued certificate as `iphone.pem`.

Then package the certificate and key into a password-protected `.p12` file, which is what iOS wants:

```bash
openssl pkcs12 -export -inkey iphone.key -in iphone.pem \
  -name "Home Assistant iPhone" -out ha-ios-iphone.p12
```

Grab the SHA-256 fingerprint in the format Cloudflare's WAF expects:

```bash
openssl x509 -in iphone.pem -noout -fingerprint -sha256 \
  | cut -d= -f2 | tr -d ':' | tr '[:upper:]' '[:lower:]'
```

In **SSL/TLS → Client Certificates → Hosts**, add `ha-ios.example.com`. That associates the hostname with the Cloudflare-managed CA. Without this step, Cloudflare never asks for a certificate and `cf.tls_client_auth.cert_verified` is never true.

Use one certificate per device. If a phone is lost, revoke just that certificate and update the WAF rule.

## 3. Enforce it with a WAF custom rule

In **Security → Custom rules**, create a rule with the action **Block**:

```text
(http.host eq "ha-ios.example.com")
and not (
  cf.tls_client_auth.cert_verified
  and not cf.tls_client_auth.cert_revoked
  and lower(cf.tls_client_auth.cert_fingerprint_sha256) eq "<fingerprint>"
)
```

The expression blocks a request when any of the following is true:

- no client certificate was presented;
- the certificate did not verify against the associated CA;
- the certificate was revoked;
- the certificate verified, but it is not the one pinned by fingerprint.

The explicit `cert_revoked` check matters - a revoked Cloudflare-managed certificate can still be reported as verified. Pinning the fingerprint also makes sure that a different certificate issued by the same managed CA is not accepted.

## 4. Test from a computer first

Do not touch the phone until the edge behaves correctly:

```bash
# Expected: 403 from Cloudflare
curl -sS -o /dev/null -w '%{http_code}\n' https://ha-ios.example.com/

# Expected: Home Assistant (or its login/API response)
curl -sS -o /dev/null -w '%{http_code}\n' \
  --cert-type P12 --cert 'ha-ios-iphone.p12:<password>' \
  https://ha-ios.example.com/
```

If the certificate gets through, you should be able to reach the Home Assistant login page. The WebSocket endpoint matters too, since the companion app talks to `/api/websocket`:

```bash
curl --http1.1 -i -N --max-time 5 \
  --cert-type P12 --cert 'ha-ios-iphone.p12:<password>' \
  -H 'Connection: Upgrade' -H 'Upgrade: websocket' \
  -H 'Sec-WebSocket-Version: 13' \
  -H "Sec-WebSocket-Key: $(openssl rand -base64 16)" \
  https://ha-ios.example.com/api/websocket
```

You are looking for `101 Switching Protocols` followed by `auth_required`.

## 5. Import the certificate into the app

In the Home Assistant companion app, open **Settings → Companion app → your server → Connection → Client Certificate → Import Certificate**, select the `.p12` file, and enter its password.

This is the part I initially got wrong: installing the certificate as an iOS configuration profile (Settings → General → VPN & Device Management) only covers Safari and other system browsers. The Home Assistant app keeps its own certificate store and ignores the system profile.

Set the app's **External URL** to `https://ha-ios.example.com`. For **Internal URL**, point it at the local Home Assistant address (or a LAN-only hostname). On the home network the app will then bypass Cloudflare entirely, which is faster and gives you a fallback if something goes wrong at the edge.

After importing the certificate, restart the app. In my case the certificate was not presented until the app was fully restarted; Cloudflare's Security Events showed requests from the app's user agent being blocked by the WAF rule before the restart, and `200` responses after it.

## Things that can go wrong

- **iOS profile vs app store.** As above, the app's certificate is separate from the system profile.
- **Restart the app after import.** If the Security Events show requests but no certificate, restarting the app is the first thing to try.
- **Background updates.** The companion app sends some background traffic to `/api/webhook/...`. Depending on the app version, those requests may not present the client certificate. If location or sensor updates stop working, check Cloudflare's Security Events for `403`s on `/api/webhook/`. A narrow path exception is possible, but it weakens the guarantee; I would first try an internal URL when on the home network and only add an exception if background updates are essential.
- **Apple Watch.** The Watch app cannot present a client certificate, so it is not covered by this setup. If that bothers you, an analog watch will never fail a certificate challenge. For Watch access, keep a local network or VPN path (which is a good fallback anyway); do not weaken the mTLS rule just for the Watch.
- **HTTP/3 / QUIC.** Client certificates have had inconsistent behavior over HTTP/3 in some clients. If a client keeps failing to present a certificate that is clearly installed, try disabling HTTP/3 for the zone on the Cloudflare SSL/TLS settings page.
- **No lockout safety net.** Keep a local URL or VPN access as a fallback. Do not let the only path to Home Assistant depend on a certificate that might expire or be revoked.
- **This is not a replacement for Home Assistant auth.** Keep HA's own login, use MFA for administrators, and keep the instance up to date. mTLS is an additional gate at the edge, not a reason to relax the application.

## Summary

For a small setup, zone-level mTLS plus a WAF rule is a nice balance: it is free, it works with the Home Assistant iOS app, and it keeps the Home Assistant login page away from random internet traffic. The browser hostname can stay behind Cloudflare Access, while the app hostname requires a certificate that only your devices have.

The main lessons from doing this for real: associate the hostname with the managed CA, enforce the certificate with a WAF rule (not just the certificate setting), and import the `.p12` inside the companion app - then restart it. Once that is done, the phone gets in through two separate locks: a certificate at Cloudflare and the normal Home Assistant authentication.

## References

- [Cloudflare Access passkeys](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/passkeys/)
- [Cloudflare changelog: Access passkeys](https://developers.cloudflare.com/changelog/post/2026-11-06-access-passkeys/)
- [Cloudflare Client Certificates](https://developers.cloudflare.com/ssl/client-certificates/)
- [Home Assistant iOS: experimental mTLS support](https://github.com/home-assistant/iOS/pull/4362)
- [Home Assistant iOS 2026.4.0 release notes](https://github.com/home-assistant/iOS/releases/tag/release%2F2026.4%2F2026.1862)
- [Home Assistant iOS 2026.9.1 release notes](https://github.com/home-assistant/iOS/releases/tag/release%2F2026.9.1%2F2026.2985)
- [Home Assistant Android: TLS client authentication](https://github.com/home-assistant/android/pull/2526)
