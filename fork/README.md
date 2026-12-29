# 🩹 Patchs du fork Kiborde

Ce fork suit [Kiborde](https://github.com/KGriss/kiborde) : la dernière version officielle, plus les patchs de ce dossier.

| Patch | Ajout |
| --- | --- |
| `0001` | App à part (`dev.kiborde.keyboard.fork`) |
| `0002` | Suggestions Bitwarden dans la barre (PR [#11](https://github.com/KGriss/kiborde/pull/11) proposée en amont) |
| `0003` | « Dictée » bascule sur le clavier vocal (Parakeetype) |

## 📲 Installer

Dans Obtainium, ajouter `https://github.com/thomasdelorge/kiborde`. Chaque release contient un seul APK (`arm64-v8a`).

## 🚀 Publier

`fork-release.yml` tourne chaque jour : dernier tag officiel `vX.Y.Z`, patchs, tests, publication `vX.Y.Z-fork.N` (`N` = `REVISION`).

- **Nouvelle version de Kiborde** : rien à faire si les patchs s'appliquent. Sinon le workflow échoue et GitHub envoie un mail.
- **Patch modifié** : augmenter `REVISION`, pousser, lancer `gh workflow run fork-release.yml -R thomasdelorge/kiborde`.
- Patch `0002` accepté en amont : le supprimer au premier échec.
- GitHub coupe les tâches planifiées d'un dépôt sans activité depuis 60 jours : les réactiver dans « Actions ».

## 🔑 Signature

Les APK sont signés avec la clé de debug Android du T490 (`~/.android/debug.keystore`), celle des premières APK installées.
Secrets du dépôt : `SIGNING_KEYSTORE_B64`, `SIGNING_KEYSTORE_PASSWORD`. **Clé perdue : plus de mise à jour par-dessus**, et l'apprentissage des mots est perdu à la réinstallation.

## 🔧 Reprendre un patch en conflit

```sh
git worktree add .claude/worktrees/src vX.Y.Z -b claude/src   # le nouveau tag officiel
cd .claude/worktrees/src
git am -3 ../custom/fork/*.patch   # worktree de la branche custom ; corriger, git add, git am --continue
git format-patch --zero-commit -N vX.Y.Z -o /tmp/patches
```

Remplacer ensuite les fichiers de `fork/` en gardant leurs noms.

## 🌿 Branches

- `custom` (par défaut) : `fork/`, `AGENTS.md` et le workflow. Le code qu'elle contient n'est pas compilé.
- `main` : miroir de l'upstream.
- `feature/inline-autofill` : branche de la PR #11.
