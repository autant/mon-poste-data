# Mon poste de Data Analyst

Dépôt de validation de mon environnement de travail, réalisé par **Prénom Nom**.

## Outils installés

| Outil | Version | Statut |
|---|---|---|
| Git / Git Bash | 2.56.1 | OK |
| VS Code | 1.149.1 | OK |
| Python | 3.14.10 | OK |
| pandas | 3.1.2 | OK |
| Notebook (Jupyter VS Code ou Colab) | 2025.9.1 | OK |
| MySQL Server | 8.4 | OK |
| MySQL Workbench | 26.10.0.1 | OK |
| Power BI Desktop | 2.160.1233.0 | OK |

## Structure du dépôt

- `donnees/` : fichier de ventes de Café Data (janvier 2026)
- `scripts/` : `hello.py` et `ventes.py`
- `notebooks/` : analyse exploratoire avec graphique
- `sql/` : requêtes MySQL
- `powerbi/` : rapport Power BI
- `captures/` : preuves de fonctionnement de chaque outil

## Lancer le projet

```bash
python -m venv .venv
source .venv/Scripts/activate
pip install -r requirements.txt
python scripts/ventes.py
```

## Résultat : chiffre d'affaires par produit

| Produit | CA (euros) |
|---|---|
| ... | ... |
| **Total** | **...** |

Le même résultat est obtenu en Python, dans le notebook, en SQL et dans Power BI.

## Captures

### Terminal CMD
![CMD](captures/01_cmd.png)

### Git Bash
![Git Bash](captures/02_gitbash.png)

### Dépôt GitHub
![GitHub](captures/03_github.png)

### Python : hello.py
![hello.py](captures/04_python_hello.png)

### Python : ventes.py
![ventes.py](captures/05_python_ventes.png)

### Notebook
![Notebook](captures/06_notebook.png)

### MySQL Workbench
![MySQL](captures/07_mysql.png)

### Power BI
![Power BI](captures/08_powerbi.png)

## Ce que j'ai appris / mes difficultés
### ce que j'ai appris
J'ai utilisé pour la première fois des librairies python
j'ai retrouvé cmd et git bash que je n'avais pas utilisé depuis un certain temps
j'ai créé mes premiers graphiques sur Power BI

### mes difficultés
la syntaxe très rigoureuse du sql et des commande CLI