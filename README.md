# Site vitrine PhysioKbNyon

Site vitrine professionnel pour un cabinet de physiothérapie à Nyon, présentant les services, le cabinet, l'équipe, les informations pratiques et un blog éditorial.

## Objectif

Ce projet fournit une expérience publique claire et performante pour les patients et futurs patients. Il met en valeur les prestations du cabinet, les ressources éditoriales sur la physiothérapie et les moyens de prise de rendez-vous.

## Technologies principales

- **Astro** pour les pages publiques et le rendu côté serveur
- **React** pour les composants interactifs
- **Tailwind CSS** pour la mise en forme
- **Node.js** pour le runtime applicatif
- **Conteneurisation Docker** pour l'exécution déployée
- **GitHub Actions** pour les automatisations de publication

## Fonctionnalités

- Présentation des services de physiothérapie et de massothérapie
- Présentation du cabinet, de l'équipe et des équipements
- Formulaire de prise de rendez-vous et de demande de contact
- Zone réservée aux professionnels autorisés
- Articles éducatifs sur la santé et la rééducation
- Bannières de consentement et mesures de respect de la vie privée
- Carte, coordonnées et informations pratiques

## Architecture générale

L'application est organisée autour de composants Astro et d'îlots React. Les contenus du blog sont structurés comme des ressources éditoriales vérifiables, puis rendus sous forme de pages publiques. Les fonctionnalités peuvent être déployées avec une architecture applicative conteneurisée et des automatisations GitHub Actions.

Les détails d'exploitation, les configurations d'infrastructure, les identifiants et les procédures de déploiement ne sont pas publiés dans ce dépôt.

## Référencement naturel

Le site utilise une structure sémantique, des métadonnées dédiées, des données structurées adaptées au contenu, une sitemap dynamique, des URLs lisibles et des contenus organisés autour de l'intention de recherche.

Le référencement local prend en compte les besoins des personnes recherchant des services de physiothérapie à Nyon, dans la région de La Côte et en Suisse romande.

## SEO, GEO et contenus éditoriaux

Le projet associe une optimisation pour les moteurs de recherche classiques à une préparation des contenus pour les moteurs génératifs. Les articles privilégient :

- Des réponses directes, structurées et compréhensibles
- Une terminologie médicale prudente et des conseils contextualisés
- Des données locales pertinentes
- Des liens internes cohérents
- Des métadonnées spécifiques à chaque page
- Des données structurées sur les articles et les questions fréquentes

## Automatisation éditoriale

L'IA assiste la sélection de sujets et la rédaction initiale des articles de blog. Une validation humaine reste prévue avant publication : les propositions sont examinées, corrigées si nécessaire, puis intégrées dans une Pull Request GitHub. Cette étape permet de vérifier l'exactitude, la pertinence locale, le ton éditorial et les exigences SEO.

Le principe de fonctionnement est décrit dans [la documentation publique du blog](./docs/BLOG_AUTOMATION.md).

## Licence

Ce projet est publié sous une **licence propriétaire**. Aucun droit de copie, modification, redistribution ou exploitation commerciale n'est accordé sans autorisation écrite préalable du titulaire des droits.

Consulter le fichier [LICENSE](./LICENSE).