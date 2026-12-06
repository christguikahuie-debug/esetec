# Site ESETEC – 100 % HTML + CSS (sans PHP, sans JavaScript)

```
esetec/
├── index.html  apropos.html  formations.html  actualites.html  contact.html
├── css/style.css        mise en page + animations (diaporama, menu mobile, filtres)
├── css/chargement.css   écran de chargement univers du savoir »
└── images/logo.png
```

## Ouvrir le site   
Double-cliquez sur `index.html`, ou copiez le dossier `esetec` dans `C:\wamp64\www\` et ouvrez http://localhost/esetec/.

## Modifier
- **Actualités** : dans `actualites.html`, dupliquez un bloc `<article class="card" data-cat="...">` (data-cat : concours, evenement ou campus).
- **Durée du chargement** : dans `css/chargement.css`, `2.4s` (début du fondu) et `2.2s` (barre et pourcentage) ; dans `css/style.css`, `--t0:2s` (départ du diaporama).
- **Supprimer le chargement** : retirez le bloc `<div id="chargement">…</div>` des pages et la ligne `<link … chargement.css>`.
- **Contact** : le formulaire ouvre la messagerie du visiteur (mailto). Pour un envoi direct sans serveur, un service externe de formulaires est nécessaire.
