# KADR Website

Разработчик / Developer — **vasky**.

Official bilingual static website for KADR, a proprietary local AI engineering application for KOMPAS-3D.

**[Скачать бесплатную KADR Preview для Windows x64](https://github.com/valeravaskin90-debug/KADR-Website/releases/tag/kadr-preview-2026.12.06)** · **[Официальный сайт](https://valeravaskin90-debug.github.io/KADR-Website/)**

[Карта релизов](https://valeravaskin90-debug.github.io/KADR-Website/#roadmap) · [Release roadmap](https://valeravaskin90-debug.github.io/KADR-Website/en/#roadmap)

KADR принимает инженерные задания на русском языке, помогает уточнять размеры и передаёт команды на построение в КОМПАС-3D. В Preview доступны интерфейс моделирования и работа с проектами. Для CAD нужен отдельно установленный КОМПАС-3D с подходящей лицензией. Для локального AI нужен Ollama с моделью `qwen3:8b`.

The public repository contains the bilingual website, reviewed screenshots and Pages configuration. GitHub Releases hosts the Windows binary preview. The application source and AI weights remain private.

## Preview

```powershell
python -m http.server 8766 --directory website --bind 127.0.0.1
```

Open http://127.0.0.1:8766/ and http://127.0.0.1:8766/en/.

## Validate and update

```powershell
python tools/validate_website.py
git diff --check
git add website
git diff --cached --stat
git commit -m "Update public website"
git push origin main
```

GitHub Pages publishes only `website/`. In repository Settings → Pages select GitHub Actions. The expected project address is `https://OWNER.github.io/KADR-Website/`.

English examples describe Russian commands. The release page lists setup, verification and known limitations.

## Rights

All rights reserved by the project owner. No MIT/Apache or other open-source license is granted to the KADR core or these website assets. KOMPAS-3D trademarks and interface elements belong to their respective owners. This project is not affiliated with ASCON.

See ASSET_PROVENANCE.md for screenshot sources and review notes.
