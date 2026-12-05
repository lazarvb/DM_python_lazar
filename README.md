# Structure pour la phase agentique

### L'idée est d'avoir une structure agentique avec trois sous-agents et un agent coordinateur à la racine du projet, `AGENTS.md`

- Le premier est l'agent `scrapeur.toml`. Celui-ci a pour tâche de produire un script python permettant d'accéder au site [pokemondb.net/pokedex](https://pokemondb.net/pokedex) et de scraper tous les Pokémons, d'une manière comparable à ce que l'on a fait au cours de ce DM. Pour cela, cet agent `scrapeur.toml` pourra s'appuyer sur une skill `scraping.md` qui listera les fonctions `bs4` à utiliser. Il produira donc un script python `script_scraping.py`, en respectant certaines consignes (par exemple, le fait d'attendre toujours deux secondes avant une nouvelle requête). Ce script python permettra ainsi de récupérer un `pokedex.csv` des Pokémons, comme nous l'avons fait dans ce DM.
- Le second est l'agent `data.toml` qui sera chargé de la manipulation de données pour ajouter aux données la question des couleurs notamment, avec une skill `data_manipulation.md`. Ici aussi cet agent devra écrire un script python, `script_data.py`, pour faire ce travail. Celui-ci permettra d'obtenir un nouveau `pokedex_full.csv`, plus complet.
- Le troisième et dernier sous-agent est l'agent `streamlit.toml` qui devra lui aussi écrire un code python à partir de la librairie `streamlit` pour créer une interface utilisateur avec des graphiques. Le but est que l'utilisateur puisse choisir ses variables et que l'interface streamlit produise la visualisation. Cet agent pourra s'appuyer d'une skill `streamlit.md` et d'une skill `dataviz.md` pour construire cette interface. Le but est ici aussi de produire un code python, `script_viz.py`.
- Un agent principal, `AGENTS.md` sera chargé de coordonner les trois sous-agents. Il devra organiser leur intervention dans un ordre logique, l'agent `scrapeur.toml`, l'agent `data.toml` et enfin l'agent `streamlit.toml`. L'agent principal devra également vérifier que les fichiers attendus existent avant de déclencher l'étape suivante et gérer les éventuelles erreurs.

### La structure sera donc la suivante :

```
projet/
├── AGENTS.md
├── pyproject.toml
├── uv.lock
├── .python-version
│
├── .vibe/
│ ├── config.toml
│ └── agents/
│   └── scrapeur.toml
│   └── data.toml
│   └── streamlit.toml
│
├── .agents/
│ └── skills/
│   ├── scraping/
│   │ └── SKILL.md
│   ├── data_manipulation/
│   │ └── SKILL.md
│   ├── streamlit/
│   │ └── SKILL.md
│   └── dataviz/
│     └── SKILL.md
│
├── data/
│ ├── pokedex.csv
│ └── pokedex_full.csv
│
├── scripts/
│ ├── script_scraping.py
│ ├── script_data.py
│ └── script_viz.py
│
├── app.py
└── README.md
```

La structure a été créée mais rien n'a été rédigé ; les fichiers sont vides.
