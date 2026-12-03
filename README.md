# Graphiques STD – Pléiades (v4.3)

Application web (Voici + GitHub Pages) qui trace, à partir de l'export CSV horaire de Pléiades STD :
- les températures opératives de zones (avec la température extérieure), filtrées par groupe / niveau / orientation ;
- les apports internes et solaires empilés d'une zone ;
- un export automatique de séries de graphiques (planche d'images).

Python tourne entièrement dans le navigateur : aucun serveur, aucun fichier envoyé, tout reste local.
## Lien de la page
[https://ciol894.github.io/STD-Graphs/](https://ciol894.github.io/STD-Graphs/)
## Contenu du dépôt

```
.github/workflows/deploy.yml   construction + publication automatique à chaque commit sur main
build-environment.yml          outils de construction (voici, ipywidgets, plotly)
environment.yml                paquets chargés dans le navigateur (pandas, numpy, plotly, ipywidgets)
content/STD_Graphs.ipynb       l'application
README.md
.gitignore
```

## Déploiement

1. **Créer un dépôt public** sur GitHub (ex. `STD_Graphs`), branche `main`.
2. **Envoyer les fichiers** en gardant l'arborescence (le dossier `.github/workflows/` est indispensable).
   Par l'interface web : *Add file → Upload files*, glisser le contenu du dossier dézippé
   (si `.github` n'apparaît pas, créer le fichier à la main : *Add file → Create new file*, nom
   `.github/workflows/deploy.yml`, coller le contenu).
3. **Activer Pages** : *Settings → Pages → Build and deployment → Source : GitHub Actions*.
4. **Lancer la construction** : faire un commit, ou *Actions → Build and deploy → Run workflow*.
   Attendre la coche verte (3 à 6 min la première fois).
5. **Ouvrir l'application** :
   `https://<utilisateur>.github.io/<depot>/voici/render/STD_Graphs.html`
   (la racine `https://<utilisateur>.github.io/<depot>/` liste les notebooks disponibles).

Si l'action échoue à l'étape *Deploy* : *Settings → Environments → github-pages* doit autoriser la branche `main`.
Si ton dépôt RE2020 a déjà un workflow Voici qui fonctionne, tu peux réutiliser le sien : il suffit d'ajouter
`plotly` (et `ipywidgets`) dans **les deux** fichiers d'environnement.

## Mise à jour

Remplacer `content/STD_Graphs.ipynb` en gardant le même nom, faire le commit, attendre la coche verte,
puis recharger la page avec **Ctrl + F5** (sinon le navigateur garde l'ancienne version en cache).

## Premier test à faire en ligne

1. La page s'ouvre et l'interface apparaît (le premier chargement prend 10 à 30 s).
2. Import d'un petit CSV, puis du plus gros (PROMEGA, 90 Mo) : noter le temps de chargement.
3. Tracer un graphique de températures : il doit s'afficher, et l'icône 📷 doit télécharger une image.
4. Export automatique → *Télécharger la planche d'images* → ouvrir le fichier → *Télécharger toutes les images*.
5. *Sauvegarder le classement (JSON)* puis le recharger.

## Utilisation en local (optionnel)

Le notebook reste utilisable dans JupyterLab (choisir le noyau Python 3 à l'ouverture). Les images
générées côté Python (ZIP) demandent `pip install -U plotly kaleido` ; en ligne, elles passent par la planche.

## Historique

- **v4.3** : version orientée GitHub Pages (rendu Plotly embarqué, planche d'images téléchargeable directement, options locales masquées en ligne).
- **v4.2** : diagnostic de l'export d'images Python.
- **v4.1** : compteurs croisés dans les menus Groupes / Niveaux / Orientations.
- **v4.0** : classement Groupes / Niveaux / Orientations, couleurs modifiables, export automatique.
- **v3.0** : ordonnée réglable, zone d'inconfort, entrée « Tous ».
- **v2.0** : tuiles colorées, heures en abscisse.
- **v1.0** : première version.
