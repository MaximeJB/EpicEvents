# Epic Events CRM

Application de gestion de relation client (CRM) pour Epic Events, une entreprise d'organisation d'événements.

## 📋 Description

Epic Events CRM est une application en ligne de commande qui permet de gérer :
- Les **clients** et leurs informations de contact
- Les **contrats** associés aux clients
- Les **événements** organisés pour les clients
- Les **collaborateurs** et leurs permissions par département

L'application implémente un système de permissions basé sur les rôles (RBAC) avec trois départements :
- **Sales** (Commercial) : Gestion des clients et création d'événements
- **Support** : Gestion des événements assignés
- **Gestion** : Administration complète du système

## ✨ Fonctionnalités principales

### Menu principal interactif
- Interface utilisateur riche avec Rich (tableaux, panels, ASCII art)
- Navigation intuitive par menus
- Design avec bordures personnalisées et couleurs

### Gestion des clients
- Créer un client (Sales/Gestion)
- Lister les clients (filtré selon le rôle)
- Modifier les informations client
- Recherche et affichage détaillé

### Gestion des contrats
- Créer des contrats (Gestion uniquement)
- Lister et filtrer les contrats :
  - `--unsigned` : contrats non signés
  - `--unpaid` : contrats non entièrement payés
- Modifier les contrats (Sales pour leurs clients, Gestion pour tous)
- Signature de contrats avec notification Sentry

### Gestion des événements
- Créer des événements pour contrats signés (Sales)
- Assigner un support à un événement (Gestion)
- Modifier les événements (Support pour les leurs, Gestion pour tous)
- Filtrer les événements :
  - `--no-support` : événements sans support assigné (Gestion)
  - `--mine` : événements qui me sont assignés (Support)

### Gestion des collaborateurs
- Créer des utilisateurs (Gestion uniquement)
- Modifier les rôles et départements
- Supprimer des collaborateurs
- Système de superuser pour droits étendus

### Sécurité
- Authentification JWT avec tokens persistants
- Mots de passe hachés avec Argon2
- Principe du moindre privilège
- Protection contre les injections SQL (ORM)
- Journalisation avec Sentry

## 🔧 Prérequis

- **Python** 3.11 ou supérieur (le code utilise `datetime.UTC`)
- **PostgreSQL** (ou autre base de données compatible SQLAlchemy)
- **Compte Sentry**

## 📦 Installation

### 1. Cloner le repository

```bash
git clone https://github.com/MaximeJB/EpicEvents.git
cd EpicEvents
```

### 2. Créer un environnement virtuel

```bash
# Windows
python -m venv .venv
.venv\Scripts\activate

# Linux/macOS
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Installer les dépendances

```bash
pip install -r requirements.txt
```

### 4. Configurer les variables d'environnement

Créez un fichier `.env` à la racine du projet :

```env
DATABASE_URL=postgresql+psycopg2://username:password@localhost:5432/epicevents
SECRET_KEY=votre-cle-secrete-jwt-ici
SENTRY_DSN=https://votre-dsn-sentry@sentry.io/...
```

**Important** : Remplacez les valeurs par vos propres informations. La durée de validité des jetons (24 h) et l'algorithme de signature (HS256) sont fixés dans `app/auth.py`.

### 5. Créer la base de données PostgreSQL

```bash
# Se connecter à PostgreSQL
psql -U postgres

-- Créer la base de données
CREATE DATABASE epicevents;

-- Créer un utilisateur (optionnel)
CREATE USER epicevents_user WITH PASSWORD 'votre_mot_de_passe';
ALTER DATABASE epicevents OWNER TO epicevents_user;

-- Quitter psql
\q
```

### 6. Initialiser la base de données

```bash
python init_db.py
```

Cette commande :
- Crée toutes les tables nécessaires
- Insère les 3 rôles par défaut (sales, support, gestion)

### 7. Créer un premier utilisateur (administrateur)

Vous devrez créer manuellement le premier utilisateur gestion directement dans la base de données ou via un script Python.

**Option : Via script Python** 

Créez un fichier `create_admin.py` :

```python
from getpass import getpass

from app.db import SessionLocal
from app.models import User, Role
from app.auth import hash_password

db = SessionLocal()

role_gestion = db.query(Role).filter(Role.name == "gestion").first()
password_hash = hash_password(getpass("Mot de passe de l'administrateur : "))

admin = User(
    email="admin@epicevents.com",
    password_hash=password_hash,
    name="Administrateur",
    department="gestion",
    role_id=role_gestion.id,
    is_superuser=True
)

db.add(admin)
db.commit()
print(f"✓ Administrateur créé : {admin.email}")
db.close()
```

Exécutez : `python create_admin.py`

## 🚀 Utilisation

### Lancement de l'application

**Menu principal interactif** (recommandé) :
```bash
python main.py run
```

**Interface Click CLI classique** :
```bash
python main.py --help
```

### Authentification

**Se connecter** :
```bash
python main.py auth login
# Entrez votre email et mot de passe
```

**Vérifier l'utilisateur connecté** :
```bash
python main.py auth whoami
```

**Se déconnecter** :
```bash
python main.py auth logout
```

## 📁 Architecture du projet

```
EpicEvents/
│
├── app/
│   ├── __init__.py
│   ├── models.py              # Modèles SQLAlchemy (User, Client, Contract, Event)
│   ├── auth.py                # Authentification JWT + Argon2
│   ├── db.py                  # Configuration base de données
│   ├── cli_app.py             # Configuration CLI Click
│   │
│   ├── managers/              # Couche d'accès aux données (Data Access Layer)
│   │   ├── __init__.py
│   │   ├── user.py            # Opérations CRUD utilisateurs
│   │   ├── client.py          # Opérations CRUD clients
│   │   ├── contract.py        # Opérations CRUD contrats
│   │   └── event.py           # Opérations CRUD événements
│   │
│   └── views/                 # Interface CLI (Couche présentation)
│       ├── __init__.py
│       ├── auth.py            # Commandes login/logout/whoami
│       ├── client.py          # Commandes client
│       ├── contract.py        # Commandes contrat
│       ├── event.py           # Commandes événement
│       └── user.py            # Commandes collaborateur
│
├── tests/                     # Tests unitaires et d'intégration (129 tests)
│   ├── conftest.py            # Fixtures pytest
│   ├── test_auth.py           # Tests authentification et autorisation
│   ├── test_models.py         # Tests modèles de données
│   ├── test_crud_user.py      # Tests CRUD utilisateurs
│   ├── test_crud_client.py    # Tests CRUD clients
│   ├── test_crud_contract.py  # Tests CRUD contrats
│   ├── test_crud_event.py     # Tests CRUD événements
│   └── test_e2e_workflow.py   # Tests end-to-end workflows
│
├── main.py                    # Point d'entrée principal
├── init_db.py                 # Script d'initialisation DB
├── requirements.txt           # Dépendances Python
├── .env                       # Variables d'environnement (non versionné)
├── .gitignore
└── README.md
```

## 🧪 Tests

### Lancer tous les tests

```bash
# Activer l'environnement virtuel
.venv\Scripts\activate  # Windows
source .venv/bin/activate  # Linux/macOS

# Lancer pytest depuis la racine du dépôt
python -m pytest -v
```

`python -m pytest` ajoute la racine du dépôt au chemin d'import ; lancé seul, `pytest` échoue sur `ModuleNotFoundError: No module named 'app'`.

### Lancer les tests avec couverture

`pytest-cov` est installé avec `requirements.txt`. Les tests utilisent une base SQLite en mémoire et une clé de test : ni PostgreSQL ni fichier `.env` ne sont nécessaires.

```bash
python -m pytest --cov=app.models --cov=app.auth --cov=app.managers --cov-report=term-missing tests/
```

## 🔐 Permissions par rôle

| Fonctionnalité | Sales (Commercial) | Support | Gestion |
|----------------|-------------------|---------|---------|
| **Clients** |
| Créer un client | ✅ (assigné auto) | ❌ | ✅ |
| Lister les clients | ✅ (ses clients) | ✅ (tous) | ✅ (tous) |
| Modifier un client | ✅ (ses clients) | ❌ | ✅ (tous) |
| **Contrats** |
| Créer un contrat | ❌ | ❌ | ✅ |
| Lister les contrats | ✅ (ses clients) | ✅ (tous) | ✅ (tous) |
| Modifier un contrat | ✅ (ses clients) | ❌ | ✅ (tous) |
| Signer un contrat | ✅ (ses clients) | ❌ | ✅ (tous) |
| **Événements** |
| Créer un événement | ✅ (ses clients) | ❌ | ❌ |
| Lister les événements | ✅ (ses clients) | ✅ (ses événements) | ✅ (tous) |
| Modifier un événement | ❌ | ✅ (ses événements) | ✅ (tous) |
| Assigner un support | ❌ | ❌ | ✅ |
| **Collaborateurs** |
| Créer un utilisateur | ❌ | ❌ | ✅ |
| Lister les utilisateurs | ❌ | ❌ | ✅ |
| Modifier un utilisateur | ❌ | ❌ | ✅ |
| Supprimer un utilisateur | ❌ | ❌ | ✅ |

## 🛡️ Sécurité

### Mesures de sécurité implémentées

1. **Hachage des mots de passe** : Argon2 (algorithme moderne résistant aux GPU)
2. **Authentification JWT** : Tokens avec expiration (24 h)
3. **Principe du moindre privilège** : Permissions strictes par rôle
4. **Protection contre l'injection SQL** : Utilisation exclusive de l'ORM SQLAlchemy
5. **Variables d'environnement** : Données sensibles dans `.env` (non versionné)
6. **Journalisation Sentry** : Tracking des événements métier et erreurs

### Événements journalisés dans Sentry

- ✅ Toutes les exceptions inattendues (automatique)
- ✅ Création d'un collaborateur
- ✅ Modification d'un collaborateur
- ✅ Signature d'un contrat

## 📊 Qualité du code

### Rapport de tests (mesuré le 5 décembre 2026)

**129 tests réussis. Couverture de la logique métier (modèles, authentification, couche d'accès aux données) : 93 %.**

```
Name                       Stmts   Miss  Cover
----------------------------------------------
app/auth.py                   63      1    98%
app/managers/__init__.py       0      0   100%
app/managers/client.py        39      5    87%
app/managers/contract.py      58      8    86%
app/managers/event.py         66      4    94%
app/managers/user.py          54      6    89%
app/models.py                 56      0   100%
----------------------------------------------
TOTAL                        336     24    93%

129 passed
```

La couche de présentation en ligne de commande (`app/views/`, `app/cli_app.py`) n'est pas couverte par des tests automatisés : mesurée sur tout le paquet `app`, la couverture est de 17 %.

**Commande pour reproduire** :
```bash
python -m pytest --cov=app.models --cov=app.auth --cov=app.managers --cov-report=term-missing tests/
```

## ⚠️ Limites connues

- Le jeton JWT est conservé en clair dans le fichier `.epicevents_token` du dossier courant ; il n'existe pas de révocation côté serveur avant son expiration (24 h).
- La couche de présentation en ligne de commande n'est pas testée automatiquement.

## 📜 Licence

Ce projet est développé dans le cadre d'un exercice de formation OpenClassrooms.

## 👤 Auteur

Maxime JEAN BAPTISTE. Projet réalisé en octobre et novembre 2025 dans le cadre de ma formation OpenClassrooms préparant le titre RNCP38038 « Développeur concepteur logiciel ».
