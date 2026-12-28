# AkumaBox Encrypted CI Builder

Automated GitHub Actions runner that decrypts `source.tar.gz.enc` in memory/ephemeral runner space using repository secrets, runs tests, lint, signed release builds, VirusTotal scans, and publishes final releases to the private repository.
