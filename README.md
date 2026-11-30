# The Night the Internet Broke — Mirai Botnet Analysis

Individual cybersecurity presentation given at **OsloMet** (Oslo, Norway, 2026), analysing the Mirai IoT botnet through the research paper *Understanding the Mirai Botnet* (USENIX Security 2017).

📄 Slides: [`mirai-botnet-presentation.pdf`](mirai-botnet-presentation.pdf) (15 slides, also available as `.pptx`)

## The story in short

- **The attack (Sept–Oct 2016)**: a 623 Gbps attack takes down a security blog, about 35 times larger than anything it had faced. A month later the source code is published, and an attack on a DNS provider makes Twitter, Netflix, PayPal and Spotify unreachable.
- **The investigation**: 19 researchers combined six data sources: a network telescope (unused addresses that capture scans), internet-wide scans, honeypots (fake vulnerable devices), domain tracing, monitoring of attack commands, and victim records.
- **The giveaway**: the malware left the same fingerprint on every scan packet, which let the researchers count 116.2 billion Mirai scans.
- **The spread**: 834 devices infected in the first minute, 65,000 in 20 hours, about 600,000 at the peak, mostly in Brazil, Colombia and Vietnam.
- **The weakness**: cameras, routers and DVRs were taken over with only **62 factory-default username/password pairs** (such as `admin`/`admin`). Most of these devices have no screen, so owners never knew there was a password to change.
- **After the leak**: 33 rival groups ran their own copies at the same time, launching 15,194 attacks against 5,046 targets in 85 countries.

## Lessons for IoT security

1. Secure by default: no shared default passwords
2. Automatic security updates
3. Notify owners when a device is compromised
4. Make devices identifiable on the network
5. Keep supporting older devices instead of abandoning them

## Critical assessment

- **Strong points**: 96% agreement between independent data sources, 7 months of real measurements, records from victims.
- **Limits**: only about 3 in 10 infected devices could be identified, operators of each variant were not proven, and the study stops in February 2017, while later botnets (Mozi, Mēris) show the threat continued.

## Reference

Antonakakis, M., April, T., Bailey, M., Bernhard, M., Bursztein, E., Cochran, J., Durumeric, Z., Halderman, J. A., Invernizzi, L., Kallitsis, M., Kumar, D., Lever, C., Ma, Z., Mason, J., Menscher, D., Seaman, C., Sullivan, N., Thomas, K., & Zhou, Y. (2017). *Understanding the Mirai Botnet*. In Proceedings of the 26th USENIX Security Symposium (pp. 1093–1110). USENIX Association.
