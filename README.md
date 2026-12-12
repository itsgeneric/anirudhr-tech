# anirudhr.tech

The landing page for my project demos: [Siteseer](https://chatbot.anirudhr.tech), [Lumen](https://edu.anirudhr.tech) and [RAGQRAG](https://ragqrag.anirudhr.tech). My research and CV are at [anirudhr.me](https://anirudhr.me).

One static page served by nginx in a small container on Azure App Service. GitHub Actions builds the image and publishes it to GHCR on every push.

```bash
docker build -t anirudhr-tech . && docker run -p 8080:8080 anirudhr-tech
```
