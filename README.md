# TaskFlow

TaskFlow est une application web simple de gestion des tâches développée avec Flask. Ce projet a pour objectif de mettre en pratique les concepts DevOps et DevSecOps, notamment les tests automatisés, l'intégration continue et l'analyse de sécurité du code et des dépendances.

## Objectifs du projet

- Développer une application web avec Flask.
- Automatiser les tests avec pytest.
- Mettre en place un pipeline CI avec GitHub Actions.
- Analyser le code Python avec Bandit.
- Vérifier les vulnérabilités connues des dépendances avec pip-audit.

## Technologies utilisées

- Python 3.13
- Flask
- pytest
- Bandit
- Git et GitHub
- GitHub Actions
- pip-audit

## Fonctionnalités

- Afficher la page d'accueil.
- Ajouter une tâche.
- Vérifier le comportement de l'application avec des tests automatisés.
- Détecter les problèmes de sécurité potentiels dans le code Python.

## Installation

### 1. Cloner le dépôt

```bash
git clone https://github.com/ichrakhammami/TaskFlow.git
cd TaskFlow
```

### 2. Créer un environnement virtuel

Sous Windows avec PowerShell :

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 3. Installer les dépendances

```bash
python -m pip install -r requirements.txt
```

## Lancer l'application

```bash
python app.py
```

Ouvre ensuite l'adresse locale affichée dans le terminal, généralement http://127.0.0.1:5000.

## Tests automatisés

Pour exécuter les tests :

```bash
python -m pytest -v
```

Les tests vérifient la page d'accueil, l'ajout d'une tâche et le comportement en cas de tâche vide.

## Analyse de sécurité avec Bandit

Pour analyser le code Python et détecter les problèmes de sécurité potentiels :

```bash
python -m bandit -r .
```

## Vérification de sécurité avec pip-audit

Pour vérifier les vulnérabilités connues des dépendances :

```bash
python -m pip_audit
```

## Intégration continue

Le workflow GitHub Actions est défini dans `.github/workflows/ci.yml`.

Il s'exécute lors d'un `push` ou d'une `pull request` vers la branche `main`. Il installe les dépendances, exécute les tests automatisés avec pytest, analyse le code avec Bandit et vérifie les vulnérabilités connues des dépendances avec pip-audit.