# Déployer le site avec publication d'actualités (GitHub + Netlify + Decap CMS)

Cette solution est **gratuite** et ne demande aucune connaissance en développement une fois configurée.

## Comment ça fonctionne

1. Le site (fichiers HTML/CSS) est stocké sur **GitHub**.
2. **Netlify** héberge le site et le republie automatiquement à chaque modification.
3. La page `/admin` (Decap CMS) permet d'ajouter/modifier/supprimer des actualités via un formulaire, sans toucher au code.
4. Chaque publication depuis `/admin` met à jour le fichier `data/actualites.json`, ce qui déclenche une republication automatique.

## Étape 1 — Créer un dépôt GitHub

1. Va sur [github.com](https://github.com) et crée un compte si besoin.
2. Crée un nouveau dépôt (par ex. `site-espoir-enfance`), en **public** ou **privé**.
3. Mets-y tous les fichiers de ce dossier (`index.html`, `admin/`, `data/`), en conservant la même arborescence :
   ```
   /index.html
   /admin/index.html
   /admin/config.yml
   /data/actualites.json
   ```
   Tu peux les glisser-déposer directement depuis l'interface web de GitHub ("Add file" → "Upload files").

## Étape 2 — Connecter le dépôt à Netlify

1. Va sur [netlify.com](https://netlify.com) et crée un compte (tu peux te connecter directement avec ton compte GitHub).
2. Clique sur **"Add new site" → "Import an existing project"**.
3. Choisis GitHub, puis sélectionne ton dépôt.
4. Laisse les réglages de build par défaut (pas de commande de build nécessaire, dossier de publication = racine `/`).
5. Clique sur **"Deploy site"**. Ton site est en ligne en quelques secondes, avec une adresse du type `https://nom-aleatoire.netlify.app`.

## Étape 3 — Activer l'authentification (Netlify Identity)

C'est ce qui protège la page `/admin` pour que seules les personnes autorisées puissent publier.

1. Dans le tableau de bord Netlify de ton site, va dans **"Site configuration" → "Identity"**.
2. Clique sur **"Enable Identity"**.
3. Dans **"Registration"**, choisis **"Invite only"** (recommandé, pour éviter que n'importe qui s'inscrive).
4. Descends jusqu'à **"Services" → "Git Gateway"** et clique sur **"Enable Git Gateway"**. C'est ce qui permet à Decap CMS d'écrire dans ton dépôt GitHub sans que chaque personne ait besoin d'un compte GitHub.

## Étape 4 — Inviter les personnes qui publieront

1. Toujours dans **"Identity"**, onglet **"Users"**, clique sur **"Invite users"**.
2. Entre leur adresse email. Elles recevront un lien pour créer leur mot de passe.

## Étape 5 — Publier une actualité

1. Va sur `https://TON-SITE.netlify.app/admin/`.
2. Connecte-toi avec l'email invité.
3. Clique sur **"Actualités"**, ajoute une entrée à la liste (titre, catégorie, texte, date, image optionnelle).
4. Clique sur **"Publish"**.
5. En quelques secondes, Netlify redéploie le site et la nouvelle actualité apparaît sur la page d'accueil.

## Étape 6 (optionnel) — Nom de domaine personnalisé

Dans **"Domain management"** sur Netlify, tu peux relier un nom de domaine que tu possèdes déjà (ex. `espoir-enfance.org`), ou en acheter un directement depuis Netlify.

## Notes importantes

- **Pas de serveur à gérer** : tout est statique, rapide et peu coûteux (gratuit dans la plupart des cas d'usage).
- **Sécurité** : seules les personnes invitées via Netlify Identity peuvent publier.
- **Historique** : chaque publication crée un commit Git — tu peux donc voir qui a publié quoi, et revenir en arrière si besoin.
- **Images** : les images ajoutées via `/admin` sont stockées dans `images/actualites/` et référencées automatiquement.
- Si tu préfères ne pas utiliser Netlify, l'alternative équivalente s'appelle **Vercel** avec le backend Decap CMS "GitHub" (nécessite alors que chaque éditeur ait un compte GitHub).
