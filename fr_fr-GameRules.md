# Règles de jeu (GameRules)

Cette page documente les règles de jeu (GameRules) – fonctionne à 100% côté client sans modifier le serveur.

---

## 📊 Infobox du système GameRule

| Property | Details |
| :--- | :--- |
| **GameRules avec espace de noms** | Aucune (intentionnellement omise) |
| **Modification de l'état du serveur** | Zéro (mod purement côté client) |
| **Compatibilité multijoueur** | Serveurs vanilla, Fabric, Forge, Paper, Spigot |
| **Interface de configuration** | Écran d'options de débogage `F3 + F6` en jeu |

---

## 💡 Conception du système et portée côté client

* Speedometer **n'enregistre aucune GameRule** et ne modifie pas les registres du serveur.
* Fonctionne sur **n'importe quel serveur Minecraft** sans installation côté serveur ni permissions d'OP.
* La configuration est gérée côté client via `F3 + F6`.

---

## 🔗 Pages associées

* [[Configuration et options|fr_fr-Configuration]]
* [[Commandes|fr_fr-Commands]]
* [[Conception sans dépendance externe|fr_fr-Zero-Dependency-Design]]
