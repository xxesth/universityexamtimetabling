Depuis la racine du dépôt :

```bash
python demo/server.py
```

La page s'ouvre dans le navigateur (sinon : http://127.0.0.1:8000). `Ctrl+C` pour arrêter.
Elle marche sans connexion internet.

Vérifier que l'interface et les algorithmes sont d'accord :

```bash
python -m unittest demo.test_demo -v
```
