# Comment prendre le contrôle d'un poste client et effectuer un dépannage avec RustDesk

## Objectif

Cette procédure explique comment le personnel technique du Collège BIPBIP doit configurer RustDesk et se connecter au poste d'un utilisateur pour diagnostiquer et résoudre un incident à distance.

## Portée

Destiné exclusivement aux techniciens du support informatique intervenant sur les 140 postes du campus.

## Étapes

### 1. Installation et configuration initiale (serveur du collège)

- Installez le client RustDesk personnalisé fourni par l'administration informatique sur votre poste de travail.
- Vérifiez dans **Paramètres > Réseau** que l'adresse du serveur ID/Relais interne du collège et la clé publique sont bien configurées.
- Connectez-vous avec vos identifiants institutionnels (SSO/LDAP) pour accéder au carnet d'adresses centralisé.

### 2. Connexion au poste du client

- Ouvrez RustDesk et repérez le champ **Contrôler un bureau distant** en haut de la fenêtre.
- Saisissez l'**ID** fourni par le client (ou double-cliquez sur le poste dans l'annuaire centralisé), puis cliquez sur **Connecter**.
- Lorsque l'invite apparaît, entrez le **Mot de passe temporaire** du client et validez.

### 3. Utilisation des outils d'assistance

Une fois la session ouverte, utilisez la barre d'outils supérieure pour accéder aux fonctionnalités intégrées :

- **Chat :** pour communiquer par écrit avec l'utilisateur.
- **Transfert de fichiers :** pour envoyer un script, un pilote ou récupérer un fichier journal (log).
- **Annotations (Dessin) :** pour encercler un élément à l'écran et guider visuellement l'utilisateur.
- **Actions :** pour envoyer la combinaison Ctrl+Alt+Suppr ou redémarrer le poste à distance.

## Conseils d'utilisation

- **Courtoisie :** Prévenez toujours l'utilisateur via le chat avant de déplacer sa souris ou d'ouvrir un menu.
- **Performance :** Sur le réseau local (LAN) du collège, privilégiez la connexion IP directe pour bénéficier d'une latence minimale (< 2 secondes) et d'une fluidité de 60 FPS.
- **Clôture :** Fermez proprement l'onglet de session une fois le problème résolu afin de révoquer immédiatement votre accès au poste.