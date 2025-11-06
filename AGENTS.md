
---

# 🧮 Scora — MVP Product Brief

## 🎯 Objectif

**Scora** est une application mobile **offline-first** permettant de **gérer facilement les scores de jeux de société** entre amis.
Elle remplace l’usage de feuilles de calcul ou de calculatrices pendant les parties et permet de **créer, suivre et comparer les scores** en temps réel, quelle que soit la mécanique du jeu (score le plus haut ou le plus bas).

---

## 💡 Public cible

* Joueurs occasionnels ou réguliers de jeux de société
* Groupes d’amis ou familles qui font souvent des parties ensemble
* Environnements sans connexion Internet (chalets, soirées, week-ends, etc.)

---

## 🧱 Architecture technique (MVP)

* **Framework** : React Native (Expo)
* **Persistance locale** : AsyncStorage (ou SQLite selon complexité)
* **Offline-first** : aucune dépendance à un serveur pour les données principales
* **Langue** : Français
* **Distribution** : APK partageable (pas de store nécessaire)

---

## 📱 Structure de l’application

### 1. 🏠 **Home Screen**

**But** : Accueil de l’utilisateur avec accès rapide à ses parties précédentes.

**Composants / fonctionnalités :**

* Liste des parties enregistrées

  * Nom du jeu
  * Date
  * Liste des joueurs
  * Durée (optionnelle)
* Bouton **➕ Nouvelle Partie**
* Barre de recherche ou filtre par jeu (optionnel MVP+)
* Navigation vers l’écran de gestion des joueurs

---

### 2. 🎮 **Game Screen**

**But** : Interface principale pour suivre une partie et gérer les scores.

**Composants / fonctionnalités :**

* Nom du jeu (editable)
* Liste des joueurs (affichée en colonnes ou lignes)
* Boutons :

  * ➕ Ajouter un joueur
  * ➖ Supprimer un joueur
* Champ “Objectif de la partie” :

  * 🔼 **Plus haut score gagne**
  * 🔽 **Plus bas score gagne**
* Tableau des tours :

  * Ajout d’un **tour** (ligne ou section)
  * Entrée de scores par joueur
* Calcul automatique du total de chaque joueur
* Affichage **classement en temps réel** selon l’objectif choisi
* Bouton **Fin de partie / Enregistrer**
* Option de **duplication de la partie** (pour rejouer avec mêmes joueurs)

---

### 3. 👥 **Players Screen**

**But** : Gestion des joueurs et équipes récurrentes.

**Composants / fonctionnalités :**

* Liste de tous les joueurs enregistrés

  * Nom
  * (optionnel) avatar, emoji ou couleur associée
* Actions CRUD :

  * ➕ Créer un joueur
  * ✏️ Modifier un joueur
  * 🗑️ Supprimer un joueur
* Création de **groupes de joueurs récurrents**

  * Exemple : “Team du samedi”, “Famille Dupont”
* Sélection rapide d’un groupe au moment de créer une nouvelle partie

---

## ⚙️ Données et modèles

### Partie (Game)

```ts
{
  id: string;
  name: string;
  date: string;
  players: string[]; // liste d'IDs de joueurs
  scores: { [playerId: string]: number[] }; // par tour
  objective: "highest" | "lowest";
}
```

### Joueur (Player)

```ts
{
  id: string;
  name: string;
  color?: string;
  avatar?: string;
}
```

### Groupe (Group)

```ts
{
  id: string;
  name: string;
  playerIds: string[];
}
```

---

## 🧭 Navigation (expo-router ou React Navigation)

| Écran    | Route       | Description                                |
| -------- | ----------- | ------------------------------------------ |
| Home     | `/`         | Liste des parties + bouton Nouvelle Partie |
| Game     | `/game/:id` | Écran d’une partie active                  |
| New Game | `/game/new` | Configuration initiale de partie           |
| Players  | `/players`  | Gestion des joueurs et groupes             |

---

## 🧰 Fonctionnalités secondaires (MVP+)

* Export d’une partie en CSV ou JSON
* Mode sombre / clair
* Petites animations (ajout de tour, changement de classement)
* Historique détaillé d’une partie
* Backup/restore local (JSON file)

---

## 🚀 Priorités MVP (ordre de dev)

1. Base projet Expo + navigation
2. Stockage local (AsyncStorage ou SQLite)
3. CRUD joueurs
4. Création et suivi de partie
5. Classement en temps réel
6. Persistance des parties
7. Gestion de l’objectif (plus haut/bas score)

---
