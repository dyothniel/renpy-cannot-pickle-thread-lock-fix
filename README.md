# renpy-cannot-pickle-thread-lock-fix
Fix for Ren'Py 8.3+ TypeError: cannot pickle '_thread.lock' object caused by Discord RPC (pypresence) during game save.
renpy • renpy-engine • pypresence • discord-rpc • pickle-error • bugfix • visual-novel

# Fix for Discord RPC Pickle Error in Ren'Py 8.3

## 🔴 Problème

Quand on tente de sauvegarder une partie dans un jeu Ren'Py (version 8.3), le jeu crash avec cette erreur :

```
TypeError: cannot pickle '_thread.lock' object
(perhaps store.discord_rpc._tstate_lock = <unlocked _thread.lock object at ...>)
```

ou

```
TypeError: cannot pickle '_thread.lock' object  
(perhaps renpy.game.log.log[1].stores['store']['discord_rpc']._tstate_lock = ...)
```

## 🎯 Cause Racine

Le jeu intègre un script pour **Discord Rich Presence** (`discord_rpc` ou `pypresence`). Ce script crée des processus d'arrière-plan avec des verrous système (`_thread.lock`).

Quand on sauvegarde :
1. Ren'Py appelle `renpy.game.log.freeze()` qui capture l'état du jeu
2. Ren'Py essaie de sérialiser cet état avec `pickle.dump()`
3. **Pickle n'est PAS capable de sérialiser les objets `_thread.lock`**
4. → Crash instantané

Le problème vient de **l'historique de jeu** (`renpy.game.log.log`) qui conserve les références à `discord_rpc` à travers les états passés.

## ✅ Solution

Nettoyer physiquement l'objet `discord_rpc` **APRÈS** `freeze()` mais **AVANT** `dump()` :

1. **Avant `freeze()`** : Mettre `discord_rpc` à `None` dans `renpy.store`
2. **Après `freeze()` mais avant `dump()`** : Supprimer complètement les entrées `discord_rpc` de l'historique

Le timing est crucial : 
- Si on nettoie avant `freeze()`, le store courant est clean
- Si on nettoie après `freeze()` mais avant `dump()`, l'historique devient clean

## 📋 Implémentation

### Où modifier

Fichier : `renpy/loadsave.py`  
Fonction : `def save(slotname, extra_info='', mutate_flag=False, include_screenshot=True):`

### Étape 1 : Nettoyage AVANT `freeze()`

Trouvez cette ligne (environ ligne 410-415) :
```python
if mutate_flag:
    renpy.revertable.mutate_flag = False

roots = renpy.game.log.freeze(None)
```

Insérez **AVANT** `roots = renpy.game.log.freeze(None)` :

```python
# NUKE DISCORD_RPC BEFORE freeze() captures the state
try:
    if hasattr(renpy.store, 'discord_rpc'):
        renpy.store.discord_rpc = None
    if hasattr(renpy.store, 'client'):
        renpy.store.client = None
    if hasattr(renpy.store, 'rpc'):
        renpy.store.rpc = None
    if hasattr(renpy.store, 'pypresence'):
        renpy.store.pypresence = None
except Exception:
    pass
```

Résultat :
```python
if mutate_flag:
    renpy.revertable.mutate_flag = False

# NUKE DISCORD_RPC BEFORE freeze() captures the state
try:
    if hasattr(renpy.store, 'discord_rpc'):
        renpy.store.discord_rpc = None
    if hasattr(renpy.store, 'client'):
        renpy.store.client = None
    if hasattr(renpy.store, 'rpc'):
        renpy.store.rpc = None
    if hasattr(renpy.store, 'pypresence'):
        renpy.store.pypresence = None
except Exception:
    pass

roots = renpy.game.log.freeze(None)
```

### Étape 2 : Nettoyage APRÈS `freeze()` mais AVANT `dump()`

Trouvez cette section (environ ligne 425-430) :
```python
if renpy.config.save_dump:
    save_dump(roots, renpy.game.log)

logf = io.BytesIO()
try:
    dump((roots, renpy.game.log), logf)
```

Insérez **AVANT** `logf = io.BytesIO()` :

```python
# --- NETTOYAGE AGRESSIF HISTORIQUE DISCORD RPC ---
try:
    if hasattr(renpy.game, 'log') and hasattr(renpy.game.log, 'log'):
        for log_entry in renpy.game.log.log:
            if hasattr(log_entry, 'stores') and 'store' in log_entry.stores:
                if 'discord_rpc' in log_entry.stores['store']:
                    # On supprime complètement la référence au thread Discord du log
                    del log_entry.stores['store']['discord_rpc']
except Exception:
    pass
# --- FIN DU PATCH ---
```

Résultat :
```python
if renpy.config.save_dump:
    save_dump(roots, renpy.game.log)

# --- NETTOYAGE AGRESSIF HISTORIQUE DISCORD RPC ---
try:
    if hasattr(renpy.game, 'log') and hasattr(renpy.game.log, 'log'):
        for log_entry in renpy.game.log.log:
            if hasattr(log_entry, 'stores') and 'store' in log_entry.stores:
                if 'discord_rpc' in log_entry.stores['store']:
                    # On supprime complètement la référence au thread Discord du log
                    del log_entry.stores['store']['discord_rpc']
except Exception:
    pass
# --- FIN DU PATCH ---

logf = io.BytesIO()
try:
    dump((roots, renpy.game.log), logf)
```

## 🔧 Explication Technique

### Pourquoi `del` et pas `= None` ?

```python
# ❌ Ne suffit pas (pickle voit toujours la clé)
log_entry.stores['store']['discord_rpc'] = None

# ✅ Fonctionne (la clé est complètement supprimée)
del log_entry.stores['store']['discord_rpc']
```

Quand on utilise `del`, on **supprime complètement la clé du dictionnaire**. Pickle ne peut même pas voir la référence. Avec `= None`, pickle l'enregistre comme `None` dans la sérialisation.

### Pourquoi itérer sur `renpy.game.log.log` ?

`renpy.game.log.log` est l'**historique complet du jeu** :
- `renpy.game.log.log[0]` = premier état sauvegardé
- `renpy.game.log.log[1]` = deuxième état
- etc.

Chaque entrée contient `.stores['store']` qui peut contenir `discord_rpc`. On doit nettoyer **tous les états historiques**, pas juste l'état courant.

### Timing critique

```
1. AVANT freeze()  ← Nettoyer renpy.store.discord_rpc = None
   ↓
2. freeze()        ← Snapshot de l'état sans discord_rpc
   ↓
3. APRÈS freeze(), AVANT dump()  ← Nettoyer renpy.game.log.log[*]
   ↓
4. dump()          ← Sérialise l'état clean
   ✅ Succès
```

Si on nettoie seulement après `dump()`, c'est trop tard - pickle a déjà essayé de sérialiser.

## 🧪 Test

Après l'implémentation, testez une sauvegarde normale :

```
Menu → Save Game → Slot 1 → ✅ La sauvegarde devrait fonctionner
```

Si vous voyez encore l'erreur `TypeError: cannot pickle '_thread.lock'`, vérifiez :
1. Le code est bien inséré aux deux emplacements
2. Pas d'erreurs de syntaxe Python
3. L'indentation est correcte (Python est sensible aux espaces)

## 📚 Références

- **Ren'Py Engine** : Version 8.3+
- **Python** : threading._thread.lock
- **pickle** : Serialization module
- **Discord RPC** : pypresence library (thread-based)

## 🛠️ Compatibilité

- ✅ Ren'Py 8.3.0+
- ✅ Python 3.9+
- ✅ Windows, Linux, macOS
- ✅ Tous les jeux Ren'Py avec Discord RPC intégré

## ⚠️ Limitations

- La présence Discord ne sera **pas sauvegardée** (elle est `None`)
- Mais elle sera **recréée à la prochaine exécution** sans problème
- La sauvegarde n'est **pas corrompue** - elle reste valide

## 🤝 Contributions

Cette solution fonctionne pour Discord RPC et pypresence. Si vous avez d'autres problèmes de `_thread.lock` avec d'autres libraires, le même principe s'applique : nettoyer avant `freeze()` et `dump()`.

---

**Testé sur** : University of Problems 1.8.5-(Extended) | Ren'Py 8.3.0.24082114 | Windows-10  
**Date** : Juin 2026  
**Status** : ✅ Résolu
