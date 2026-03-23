# AI Exposure — Community Resources

Educational resources, research, and guides from [Entelijan](https://entelijan.com) on AI infrastructure exposure and security.

## About AI Exposure

AI Exposure is an external attack surface management platform that continuously monitors the public internet for exposed AI/ML infrastructure — inference APIs, model endpoints, agent orchestrators, GPU clusters, and more. We help organizations discover and remediate unintended AI exposure before it becomes a security incident.

## Resources

- **[Guides](guides/)** — Practical guides for securing AI infrastructure
- **[Research](research/)** — Published research findings and threat landscape analysis
- **[Methodology](methodology/)** — How our scanning and classification works
- **[Advisories](advisories/)** — AI infrastructure security advisories (AIE-series)
- **[Whitepapers](whitepapers/)** — In-depth technical papers on AI security topics
- **[FAQ](faq/)** — Frequently asked questions about AI Exposure

## Our Scanning Practices

AI Exposure conducts responsible internet measurement research:

- **GET requests only** — we never send POST, PUT, DELETE, or attempt authentication
- **No exploitation** — we do not test vulnerabilities, brute-force credentials, or access non-public endpoints
- **Rate-limited** — all scanning is bandwidth-limited to minimize network impact
- **Standard discovery ports only** — we probe known AI service ports (e.g., 11434/Ollama, 7860/Gradio)
- **RFC 6890 compliant** — private, reserved, multicast, and DoD ranges are excluded

## Opt Out

To exclude your IP range from future scans, visit [aiexposure.entelijan.com/opt-out](https://aiexposure.entelijan.com/opt-out) or email [research@entelijan.com](mailto:research@entelijan.com).

## Contact

- **Website**: [aiexposure.entelijan.com](https://aiexposure.entelijan.com)
- **Email**: [research@entelijan.com](mailto:research@entelijan.com)
- **Corporate**: [entelijan.com](https://entelijan.com)

## License

Content in this repository is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) unless otherwise noted.
