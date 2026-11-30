# Installation

## Prérequis
- Python 3.10 ou supérieur (recommandé : Python 3.12)
- Git installé et configuré avec votre identité GitHub

## Mise en place locale
1. Cloner le dépôt de l'équipe :
   git clone https://github.com/gestion-notes-groupe4/gestion-notes.git
   cd gestion-notes
2. Créer un environnement virtuel et installer les dépendances :
   python -m venv .venv
   source .venv/Scripts/activate
   pip install -e ".[dev]"
3. Activer les hooks Git partagés :
   git config core.hooksPath .githooks
4. Lancer les tests :
   pytest