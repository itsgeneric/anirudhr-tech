# anirudhr.tech

The landing page for my project demos: [Siteseer](https://chatbot.anirudhr.tech), [Lumen](https://edu.anirudhr.tech) and [RAGQRAG](https://github.com/itsgeneric/ragqrag). My research and CV are at [anirudhr.me](https://anirudhr.me).

One static page served by nginx in a small container on Azure Container Apps, which scales to zero when idle. GitHub Actions builds the image and publishes it to GHCR on every push.

```bash
docker build -t anirudhr-tech . && docker run -p 8080:8080 anirudhr-tech
```
