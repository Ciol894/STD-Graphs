# STD Graphs

Outil de mise en forme des résultats de **simulation thermique dynamique (STD) Pléiades**.
Il lit l'export CSV horaire par zone et produit des graphiques prêts à insérer dans un rapport
(températures, puissances, apports, humidité, distribution de l'inconfort).

L'outil est un notebook Jupyter avec une interface à boutons : **aucune ligne de code à écrire**.

> 🔗 **Version en ligne** : `https://<compte>.github.io/<depot>/` *(à compléter)*

---

## Sommaire
- [Utilisation rapide](#utilisation-rapide)
- [Fonctionnalités](#fonctionnalités)
- [Préparer l'export Pléiades](#préparer-lexport-pléiades)
- [Utilisation en local](#utilisation-en-local)
- [Déploiement GitHub Pages](#déploiement-github-pages)
- [Limites connues](#limites-connues)
- [Structure du notebook](#structure-du-notebook)

---

## Utilisation rapide

1. Ouvrir la version en ligne (ou le notebook en local).
2. **Importer** le CSV horaire Pléiades : le chargement démarre dès que le fichier est choisi.
3. **1 · Modèle** : choisir un graphique (*Confort d'été*, *Bilan d'apports*, *Distribution de l'inconfort*…).
4. **2 · Zones** : sélectionner les zones (clic sur les tuiles ou filtres Groupes / Niveaux / Orientations).
5. **3 · Période** : semaine la plus chaude, la plus froide, période personnalisée ou année complète.
6. Cliquer sur **TRACER LE GRAPHIQUE**, puis télécharger l'image (**PNG / JPEG / SVG**).

🔒 **Confidentialité** : en ligne comme en local, le fichier est traité **dans votre navigateur ou sur votre PC**.
Rien n'est envoyé sur un serveur. En contrepartie, rien n'est conservé : pensez à télécharger vos images et
votre classement (JSON) avant de fermer la page.

---

## Fonctionnalités

### Modèles de graphiques en un clic
| Modèle | Contenu |
|---|---|
| Confort d'été | T opérative + T extérieure, semaine la plus chaude, zone d'inconfort |
| Confort d'hiver | T opérative + T extérieure, semaine la plus froide |
| Bilan d'apports d'une zone | Apports empilés (couleurs chaudes) + T opérative |
| Besoins clim / chauffage mensuels | Énergie par mois (Wh), en histogramme |
| Humidité | HR (axe gauche) + T opérative (axe droit) |
| Distribution de l'inconfort | Heures ou degrés-heures au-dessus d'un seuil : un point par zone, violon de distribution, ligne de référence, zone hachurée |
| Personnalisé | Choix libre des variables, des axes et des aires |

### Variables lues dans l'export
T extérieure, T opérative, humidité relative, puissances de chauffage et de climatisation, apports solaires nets,
puissance dissipée, éclairage, occupation, consommation d'éclairage.
Les variables absentes du fichier ne sont pas proposées.

### Sélection et classement des zones
- **Mode Sélectionner** : un clic sur une tuile ajoute ou retire la zone. Les filtres **Groupes ET Niveaux ET
  Orientations** se combinent (ex. *Chambres* + *R+1* + *Sud*).
- **Mode Classer** : création de groupes libres. Niveaux et orientations sont détectés automatiquement depuis
  les noms de zones, et modifiables.
- Sauvegarde et rechargement du classement en **JSON** (réutilisable sur une autre variante du projet).

### Mise en forme
- Deux axes verticaux, chacun limité à une unité. Variables en **ligne** ou en **aire** (empilées zone par zone).
- Abscisse **heure / jour / mois**. En jour et en mois, les puissances sont sommées (W → Wh) et tracées en histogramme.
- **Grille de graphiques** : un petit graphique par zone, même échelle, avec la T extérieure dans chacun.
- Légende compacte à pastilles, **en bas**, **en haut** ou **à droite**.
- Grilles horizontale et verticale au choix, cadre fin autour des graphiques, pas de graduation entiers.
- Styles : *WSP léger* (par défaut), *WSP bandeau noir*, *Sobre*.
- Titre, sous-titre et bas de page modifiables, sinon générés automatiquement.

### Export automatique
Génère un **ZIP d'images** : un graphique par groupe, par niveau ou par orientation, avec les réglages de
l'onglet Graphiques.

---

## Préparer l'export Pléiades

Dans Pléiades, exporter les **résultats horaires détaillés par zone** au format CSV.

L'outil attend :
- une 1re ligne d'en-tête avec `mois`, `jour`, `heure` puis les grandeurs (`Température (°C)`, `P CLim (W)`…) ;
- une 2e ligne avec le nom de chaque zone ;
- une colonne de température extérieure (`Températures` / `extérieure`).

Séparateur `,` ou `;` reconnu automatiquement.

---

## Utilisation en local

Recommandée pour les très gros fichiers ou une utilisation hors connexion.

```bash
pip install jupyterlab ipywidgets pandas numpy plotly
jupyter lab
```

Ouvrir `STD_Graphs.ipynb`, puis **Run → Run All Cells**.

En local, utilisez plutôt **Parcourir… (PC)** ou collez le chemin du fichier : par défaut, JupyterLab
refuse l'envoi par bouton des fichiers de plus de 10 Mo.

---

## Déploiement GitHub Pages

La version en ligne repose sur **[Voici](https://github.com/voila-dashboards/voici)** : le notebook est
exécuté dans le navigateur par le noyau `xeus-python`, sans serveur.

Chaque `push` sur la branche principale relance l'action GitHub qui construit et publie le site.

**Conseils pour garder un build rapide :**
- n'ajouter au dossier publié que le notebook (pas de CSV de test, d'images ni de ZIP) ;
- enregistrer le notebook **sans sorties** (*Edit → Clear Outputs of All Cells*) ;
- garder `environment.yml` minimal et figer les versions ;
- activer `cache-environment: true` dans l'étape `setup-micromamba`.

⚠️ Dans le code, ne jamais commencer une ligne par les mots `pip` ou `mamba` : le noyau en ligne les
interprète comme des commandes d'installation.

---

## Limites connues

- **Mémoire en ligne** : la lecture a été optimisée (un CSV de 219 Mo testé avec environ 85 Mo de mémoire
  supplémentaire pendant la lecture, mesure faite en local). En cas d'erreur de mémoire dans le navigateur,
  recharger la page ou utiliser la version locale.
- **Police** : les images utilisent la police disponible sur le PC (Source Sans Pro, sinon Segoe UI, sinon Arial).
- **Occupation** : la sortie Pléiades des apports occupants est en kW malgré le libellé (W) ; l'outil la convertit.
- **Heures occupées** (distribution de l'inconfort) : approchées par « apports occupants > 0 ».

---

## Structure du notebook

| Cellule | Rôle |
|---|---|
| 0 | Mode d'emploi |
| 1 | Imports, variables lues, palette de couleurs |
| 2 | Lecture du CSV Pléiades |
| 3 | Classement des zones (groupes, niveaux, orientations) |
| 4 | Construction des graphiques (Plotly) et export d'images |
| 5 | Interface (ipywidgets) |
| 6 | Lancement de l'interface |

Pour ajouter une variable : compléter le dictionnaire `VARIABLES` de la cellule 1.
