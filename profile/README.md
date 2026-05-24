<p align="center">
  <img src="https://github.com/optiflowic.png" width="100" alt="Optiflowic" />
</p>

<p align="center"><strong>Optimize · Flow · ic</strong> — Providing the optimal flow for developers.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white" alt="TypeScript" />
</p>

---

Optiflowic is an independently maintained open-source initiative focused on building lightweight, practical libraries and tools that make development workflows smoother and more efficient.

## Projects

### [kumolo](https://github.com/optiflowic/kumolo)

A high-fidelity AWS emulator for local development and testing.

> If it works on kumolo, it works on real AWS — and vice versa.

Supports S3, DynamoDB, and STS with real AWS SDK v2 compatibility. Drop-in replacement — no code changes needed.

```bash
docker run -p 5566:5566 ghcr.io/optiflowic/kumolo:latest
```

### [ghkit](https://github.com/optiflowic/ghkit)

A CLI tool for installing GitHub repository templates — issue templates, PR templates, CODEOWNERS, and more.

```bash
ghkit add all --path ./your-repo
```

---

## Philosophy

> Less friction. Better flow.

We believe great developer tools should be simple to adopt, easy to reason about, and genuinely useful in day-to-day work.
