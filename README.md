# DinoWeb

## Présentation

DinoWeb est une application web qui simule un réseau social à destination des étudiants. Elle fonctionne entièrement dans le navigateur : il n'y a ni serveur, ni base de données distante. Les informations (profils, publications, etc.) sont conservées localement grâce à l'API localStorage.

Le projet a été réalisé dans un cadre pédagogique, afin de mettre en pratique la création d'une application web dynamique et la persistance de données côté client.

## Fonctionnalités

- Système de connexion / inscription
- Possibilité de modifier le profil
- Visibilité sur les statistiques de l'utilisateur
- Page de feed
- Possibilité de publier un post
- Possibilité de voir les posts des autres utilisateurs
- Système d'abonnement / like
- Mise en avant des abonnements
- Déconnexion du site

## Stack technique

Langage, framework, base de données et principales librairies :

- Langage : HTML, CSS, JavaScript
- Stockage : localStorage

## Lancement

Les commandes exactes, dans l'ordre, à exécuter depuis un clone vierge du dépôt :

```bash
# Cloner le dépôt
git clone https://github.com/Axel-Bnt/DinoWeb.git
# Se placer dans le dossier du projet
cd DinoWeb

# Ouvrir la page d'accueil dans un navigateur
double-clic sur index.html
```
## Structure du projet
```text
DinoWeb/
│
├── DinoWeb/
│   ├── html/
│   │   ├── feed.html
│   │   ├── profil.html
│   ├── css/
│   │   ├── accueil.css
│   │   ├── feed.css
│   │   ├── profil.css
│   ├── js/
│   │   ├── accueil.js
│   │   ├── feed.js
│   │   ├── profil.js
│   └── accueil.html
│
└── README.md
```

## Pistes d'amélioration

- Ajouter une messagerie privée
- Améliorer l'accessibilité mobile
- Sécuriser l'authentification (hachage des mots de passe...)

## Auteur

Axel Benoit – @Axel-Bnt
