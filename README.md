# Linux-Workshop in Kloster Drübeck vom 03.12.2026

Das PDF wird mit Pandoc aus dem Markdown-Dokument erzeugt.

```bash
pandoc --pdf-engine=weasyprint Sicher_auf_der_Kommandozeile.md --css=styles.css -o Sicher_auf_der_Kommandozeile.pdf
```
