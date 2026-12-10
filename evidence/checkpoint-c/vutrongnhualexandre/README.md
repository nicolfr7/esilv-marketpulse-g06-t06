Checkpoint C

Étudiant

- Nom : Vu Trong Nhu Alexandre
- GitHub : @vutrongnhualexandre
- Groupe : G06
- Équipe : T06

Contribution individuelle (TD09–TD10)

- Pull Request personnelle : #17 — `fix: make Bloomberg stage independent of the working directory`
- Branche : `fix/bloomberg-stage-paths`
- Commit : `bf6a180`
- Relue et mergée par @Luyee74

Travail réalisé

- `src/providers/bloomberg_provider.py` : remplacement des 3 chemins relatifs essayés successivement par un chemin unique ancré sur `__file__`.
- `src/main.py` : même correction pour `DATA_DIR`.
- `docs/BLOOMBERG_FIELD_MAPPING.md` : correction d'une référence vers un fichier absent du dépôt, et ajout de la vérification du mapping contre `bloomberg_reference_expected.json`.
- Validation : `python src/main.py` donne AAPL +6.48 %, SP500 +2.15 %, +4.33 pts (valeurs inchangées) ; les lignes du provider sont identiques au fichier attendu (`True`).
- Test de reproductibilité : clone neuf de `main` dans `/tmp`, nouvel environnement virtuel, `pip install -r requirements.txt`, `python src/main.py` OK.

Difficulté principale

Les chemins vers les données dépendaient du dossier courant : `cd src && python main.py` provoquait une `FileNotFoundError`. Ancrer les chemins sur l'emplacement du fichier rend le programme indépendant du dossier de lancement.

Mode du provider

Bloomberg stage - APPROVED_SAMPLE : la connexion Bloomberg LIVE n'a pas été démontrée.

Evidence

- 01_final_market_data.png
- 02_dash_dashboard.png
- 03_final_pull_request.png (PR #17)
- 04_reproducible_run.png