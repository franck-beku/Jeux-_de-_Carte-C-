# 🎮 Jeu de Cartes en C# 

Projet réalisé dans le cadre du cours **INF1035 – Concepts avancés en objet**  
Il présente une implémentation complète d’un **jeu de cartes automatisé** en C#, utilisant les principes avancés de la programmation orientée objet.

---

## 🧠 Fonctionnalités principales

- Création et gestion d’un **jeu complet de 52 cartes**
- Mélange, distribution, pioche et dépôt
- Gestion de plusieurs joueurs
- **Règles spéciales intégrées :**
  - **Valet** → change la couleur  
  - **As** → saute le joueur suivant  
  - **Dix** → inverse la direction du jeu  
  - **Sept** → pioche 2 (avec possibilité de contre)
- Notifications via le **pattern Observer**
- Stratégie automatique de minimisation des points
- Partie complète gérée automatiquement jusqu’au gagnant

---

## ⚙️ Fonctionnement du jeu

1. **Initialisation**
   - Le programme démarre dans `Program.cs`.
   - Une instance de `JeuxDePeche` est créée.
   - Trois joueurs sont ajoutés à la partie.

2. **Distribution des cartes**
   - La classe `PaireDeCartes` génère et mélange un paquet de 52 cartes.
   - Chaque joueur reçoit un certain nombre de cartes en main.
   - Une première carte est posée sur la pile de dépôt pour démarrer la partie.

3. **Déroulement des tours**
   - À chaque tour, le joueur courant tente de jouer une carte compatible avec la dernière carte de la pile (même valeur ou même couleur).
   - Si le joueur ne peut pas jouer, il pioche une carte depuis la pile de pioche.
   - Certaines cartes appliquent des **règles spéciales** (saut de tour, changement de couleur, inversion de sens, pioche forcée, etc.).

4. **Notifications et stratégie**
   - Lorsqu’un joueur n’a plus qu’une seule carte, une notification est envoyée aux autres via le pattern **Observer**.
   - Une stratégie de minimisation des points peut être appliquée sur les autres joueurs.

5. **Fin de la partie**
   - La partie se termine lorsqu’un joueur n’a plus de cartes en main.
   - Le gagnant est affiché dans la console.

---

## 🧩 Structure du projet

Le projet est organisé autour d’un ensemble de **classes**, **interfaces** et **types** représentant les éléments d’un jeu de cartes.

### **Interfaces**

- **IObservateur** : définit la méthode qu’un joueur doit implémenter pour recevoir des notifications.  
- **ISujet** : définit les méthodes que la table de jeu doit fournir pour gérer ses observateurs (ajouter, retirer, notifier).

### **Types simples**

- **Valeur** et **Couleur** *(enums)* : définissent la valeur et la couleur d’une carte.  
- **Carte** *(struct)* : représente une carte du jeu.

### **Classes principales**

- **Personne** : classe de base.  
- **Joueur** : hérite de Personne et implémente IObservateur.  
- **PaireDeCartes** : gère le paquet (création, mélange, pioche).  
- **TableDeJeu** : implémente ISujet et gère la pioche, le dépôt et les notifications.  
- **JeuxDePeche** : logique principale de la partie.

---

Cette structure correspond exactement à l’organisation réelle du projet, telle qu’implémentée dans les fichiers `.cs`.
