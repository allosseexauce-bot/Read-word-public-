# READ WORLD

Site public : https://allosseexauce-bot.github.io/Read-word-public-/

## État du dépôt
Cette première publication met en place la base visuelle responsive du site READ WORLD (thème noir/or, accueil, zones catalogue, auteurs, partenaires, contact et compte).

**Important :** cette version est une base front-end. Les formulaires affichent explicitement qu'ils ne transmettent pas encore de données. L'authentification Google, le catalogue réel, les paiements, les commissions et les téléchargements sécurisés ne sont pas activés.

## Architecture de production prévue
- Front-end : interface web responsive.
- Appwrite : base `readworld`, collections existantes `books`, `orders`, `order_items`, `profiles`, `translations`, `jobs`.
- Bucket `livres` : privé, jamais public.
- API serveur : vérification des comptes et commandes payées avant toute URL de téléchargement.
- Paiements : confirmation uniquement après vérification d'un webhook signé et idempotent.
- Secrets : variables d'environnement serveur uniquement, jamais dans le navigateur ou Git.

## Déploiement GitHub Pages
Le workflow GitHub Actions publie `index.html` sur GitHub Pages après activation de Pages avec la source **GitHub Actions** dans Settings → Pages.

## À configurer avant la mise en production
1. Autoriser GitHub Pages dans Settings → Pages.
2. Configurer Google OAuth dans Appwrite.
3. Déployer l'API sécurisée avec les variables d'environnement privées.
4. Relier les collections existantes sans inventer de titres, prix, couvertures ou fichiers.
5. Configurer le fournisseur de paiement et ses webhooks signés.
6. Tester les contrôles d'accès et les téléchargements privés.

Ne jamais publier de clé API Appwrite, de secret OAuth ou de clé de paiement dans ce dépôt.
