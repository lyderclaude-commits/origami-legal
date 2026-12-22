# origami-legal

Pages légales publiques de l'application **Origami – Budget simple** (politique de confidentialité,
conditions d'utilisation, mentions légales), servies par GitHub Pages.

Le code de l'application est dans un dépôt privé. Ces pages sont générées depuis ce dépôt privé :

```bash
node scripts/build-legal-site.mjs ../origami-legal
```

Ne pas modifier les fichiers HTML à la main : modifier `docs/*.md` ou `legal/editeur.json` dans le dépôt de l'app, puis régénérer.
