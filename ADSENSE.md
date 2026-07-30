# ADSENSE — Promptory

## Ce qui a été fait

- `ads.txt` créé à la racine avec ton extrait AdSense.
- Script AdSense (`ca-pub-1795413868017320`) ajouté dans le `<head>` de `index.html` et `prompt.html`.
- Les 4 emplacements publicitaires existants ont été transformés en vraies unités AdSense (format responsive `data-ad-format="auto"`).

## Ce qu'il te reste à faire : créer 4 unités de pub

Dans ton tableau de bord AdSense → **Annonces** → **Par unité d'annonce** → **Annonce display**, crée une unité pour chaque emplacement ci-dessous, puis récupère son `data-ad-slot` (une suite de chiffres) et remplace le texte indiqué dans le fichier.

| Emplacement | Fichier | Nom suggéré | Texte à remplacer |
|---|---|---|---|
| Bandeau haut, page d'accueil | `index.html` | Accueil - Haut | `SLOT_INDEX_HAUT` |
| Bandeau bas, page d'accueil | `index.html` | Accueil - Bas | `SLOT_INDEX_BAS` |
| Bandeau haut, fiche prompt | `prompt.html` | Fiche - Haut | `SLOT_FICHE_HAUT` |
| Bandeau bas, fiche prompt | `prompt.html` | Fiche - Bas | `SLOT_FICHE_BAS` |

### Étapes détaillées

1. Va sur [adsense.google.com](https://www.google.com/adsense/).
2. Menu **Annonces** > onglet **Par unité d'annonce** > **Annonce display**.
3. Donne le nom suggéré (colonne ci-dessus), choisis **Responsive**, clique **Créer**.
4. Google affiche un code avec une ligne `data-ad-slot="1234567890"` : copie uniquement ce numéro.
5. Ouvre le fichier concerné, cherche le texte à remplacer (ex. `SLOT_INDEX_HAUT`) et remplace-le par ce numéro.
6. Répète pour les 4 emplacements.
7. Vérifie, commit et push (voir `prompt.md`).

## Vérification

- Les pubs peuvent mettre **jusqu'à 48h** à s'afficher après la première mise en ligne.
- Si un bandeau reste vide après 48h, vérifie dans AdSense que le site est bien approuvé et que l'unité est "Active".
- `ads.txt` doit rester accessible à `https://ton-domaine/ads.txt` pour que les pubs se diffusent correctement.

## Historique

- 2026-07-30 : Intégration initiale d'AdSense (script + 4 unités + ads.txt).
