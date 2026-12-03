# Security Policy

[Tailwake home](README.md)

This policy covers Tailwake (Basic) and Tailwake Pro for iPhone and iPad, published by Nai Liao.

## Reporting a vulnerability

Report privately in either of these ways:

- On GitHub, open this repository's **Security** tab and choose **[Report a vulnerability](https://github.com/cp529414/Tailwake/security/advisories/new)**. Only you and the repository maintainers can see the report.
- Email **[cp529414@gmail.com](mailto:cp529414@gmail.com)** with "Security" in the subject.

Please include:

- the edition and version (shown in the app's About section),
- what an attacker could do, and the steps to reproduce it,
- whether you believe it is being exploited.

Do not post vulnerabilities in GitHub Discussions or Issues, and do not send real SSH credentials, private keys, or other secrets.

## What to expect

- An acknowledgement within 7 days.
- An assessment and, if confirmed, a planned fix date within 30 days.
- A fix released through the App Store as a free update. Once the update is available, the fix is described in the release notes or in this repository.
- Credit in that description, if you want it.

Please give a reasonable time to release a fix before disclosing details publicly.

## Support period

Tailwake and Tailwake Pro receive free security updates until at least **December 31, 2031**. If support is to end after that date, it will be announced here at least one year in advance.

## Scope

In scope: the iOS apps, including how they store credentials, connect to SSH relay devices, and send Wake-on-LAN packets.

Out of scope: your own routers, relay devices, and computers; Apple's services; and the Google and Unity advertising SDKs in Basic, which should be reported to those vendors. Tailwake will still update an SDK when its vendor ships a security fix.
