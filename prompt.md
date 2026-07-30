# PROMPT — Ai need prompts

Ce fichier centralise les modalités, règles, informations et l'historique du projet.
À copier-coller en début de conversation avec n'importe quelle IA pour reprendre le travail.

## Règles impératives (à respecter par toute IA travaillant sur ce projet)

1. **Toujours utiliser AskUserQuestion** dès qu'il y a le moindre doute, même minime, même si la compréhension semble évidente — pour éviter les corrections après coup. Ne pas hésiter à poser plusieurs questions.
2. **Réduire au maximum la consommation de tokens.**
3. **Être concis** mais clair, compréhensible et efficace.
4. **Une modification du site impacte tous les comptes**, sauf preuve du contraire.
5. **Toujours pousser sur GitHub** après une modification, sauf preuve du contraire.
6. **Signaler toute incohérence** via AskUserQuestion avant d'agir.

## Profil utilisateur

- Niveau en code : débutant/pas très à l'aise → privilégier des explications simples, éviter le jargon non expliqué.
- Utilise plusieurs IA/conversations en alternance sur ce projet → ce fichier doit rester à jour pour permettre la reprise du contexte.

## Projet

Site statique de navigation de prompts IA ("Ai need prompts", domaine aineedprompts.com), prêt à déployer sur Netlify.

## Emplacement de travail

`C:\Users\daich\Downloads\AI Need Prompts`

## Fichiers importants

- `index.html` : page d'accueil, recherche et filtres combinés par catégorie et IA.
- `prompt.html` : fiche de prompt dynamique, alimentée par le paramètre d'URL `?id=`.

## État actuel

- Les filtres Catégorie + IA sont fonctionnels sur `index.html`.
- Les cartes ouvrent les fiches sur `prompt.html`.
- Les fiches comprennent deux emplacements publicitaires et un bouton de copie.
- Le dépôt Git local est initialisé, avec le distant `https://github.com/Junikairou/aineedprompts.git`.
- `prompt.md` remplace l'ancien `HANDOFF.md` (renommé le 2026-07-30).

## Procédure de travail

1. Modifier les fichiers avec l'outil d'édition.
2. Vérifier les changements : `git status --short`.
3. Vérifier les liens entre les fiches, par exemple avec `Select-String -Path index.html -Pattern 'prompt.html\?id='`.
4. Ajouter explicitement les fichiers concernés (jamais `git add -A` ni `git add .`).
5. Créer un commit descriptif : `git commit -m "Description concise"`.
6. Publier : `git push`.
7. Mettre à jour ce fichier après chaque évolution importante.

## Règles établies

- Ne jamais utiliser `git add -A` ni `git add .`.
- Garder le site sans dépendances : HTML, CSS et JavaScript natifs.
- Chaque nouvelle fiche doit être ajoutée à la fois dans les données de `prompt.html` et dans les cartes de `index.html`.
- Préserver les filtres croisés catégorie + IA et les emplacements publicitaires sur les fiches.

## Journal des modifications

- 2026-07-30 : Renommage de `HANDOFF.md` en `prompt.md`, ajout des règles impératives de collaboration.
- 2026-07-30 : Intégration Google AdSense (`ca-pub-1795413868017320`) : script dans `index.html` et `prompt.html`, `ads.txt` créé, guide `ADSENSE.md` ajouté.
- 2026-07-30 : Site en attente de validation AdSense → passage en annonces automatiques (script seul, sans unités manuelles) ; les 4 bandeaux visuels d'origine restaurés.
- 2026-07-30 : Renommage du site en "Ai need prompts" (logo, titres, meta, footer).
- 2026-07-30 : Passage de 7 à 50 prompts (10 catégories x 5 : Rédaction, Business, Design, Développement, Marketing, Productivité, Éducation, Santé & bien-être, RH & recrutement, Finance ; 9 IA : ChatGPT, Claude, Midjourney, Cursor, Notion AI, Gemini, Perplexity, DeepSeek, Grok).
- 2026-07-30 : Ajout d'un exemple de résultat sur chaque fiche `prompt.html`, adapté au type de contenu (calendrier, code, liste, etc.).
- 2026-07-30 : Nettoyage complet — dossier de travail renommé `promptai` → `AI Need Prompts`, dernières mentions de l'ancien nom (« Promptory ») remplacées dans `ADSENSE.md` et les clés `localStorage` de `index.html`/`prompt.html` (`promptory-theme` → `ainp-theme`).
- 2026-07-30 : Dépôt GitHub distant renommé `Junikairou/promptai` → `Junikairou/aineedprompts` ; remote local mis à jour en conséquence.
- 2026-07-30 : `ADSENSE.md` fusionné dans `prompt.md` (section « AdSense ») puis supprimé, pour réduire le nombre de fichiers du dossier.

## AdSense

- État actuel : en attente de validation du site.
- `ads.txt` créé à la racine avec l'extrait AdSense (nécessaire pour la validation).
- Script AdSense (`ca-pub-1795413868017320`) présent dans le `<head>` de `index.html` et `prompt.html`.
- Mode choisi : **annonces automatiques** — Google décide seul où placer les pubs, aucune unité manuelle pour l'instant.
- Les 4 bandeaux "Publicité" pointillés d'origine sont restaurés tels quels (visuels uniquement, pas de vraie pub dedans) en attendant la validation.
- Une fois le site validé par Google : soit garder les annonces automatiques, soit revenir intégrer les 4 unités manuelles dans les emplacements existants.

## Prochaines actions

- Attendre la validation du site par Google AdSense.
- Une fois validé, décider entre garder les annonces automatiques ou créer les 4 unités manuelles (voir section AdSense ci-dessus).
- Vérifier que `git push` fonctionne (authentification GitHub côté PC à confirmer).
