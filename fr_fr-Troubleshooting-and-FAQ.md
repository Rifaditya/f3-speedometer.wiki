# Dépannage et FAQ

Cette page répond aux questions fréquentes et fournit des procédures de dépannage.

---

## 📊 Infobox FAQ

| Question | Réponse courte |
| :--- | :--- |
| **Speedometer est-il requis sur le serveur ?** | **Non.** 100% côté client. |
| **Fonctionne-t-il sur les serveurs vanilla ?** | **Oui.** Compatible avec Vanilla, Spigot, Paper, Fabric et Forge. |
| **Pourquoi la vitesse est-elle de 0.00 b/s à l'arrêt ?** | Résolu en v1.1.0+ grâce à `Entity.getKnownSpeed()` natif. |
| **Comment basculer le mode d'affichage ?** | Appuyez sur **`F3 + F6`** en jeu. |

---

## ❓ Foire aux questions détaillée

### Q1 : Pourquoi vois-je à la fois `blocks/tick` et `b/s` sur la même ligne ?
Il s'agit du **Mode de consolidation intelligente**. Lorsque `player_speed` vanilla et `speedometer` sont tous deux activés dans `F3 + F6`, ils sont unifiés sur une seule ligne.

### Q2 : Comment afficher UNIQUEMENT les blocs par seconde (`b/s`) ?
1. Appuyez sur **`F3 + F6`** pour ouvrir les options de débogage.
2. Définissez `player_speed` sur **`OFF`**.
3. Définissez `speedometer` sur **`In Overlay`**.

---

## 🔧 Liste de contrôle diagnostique

Si Speedometer n'apparaît pas dans votre interface F3 :
- [ ] Confirmez que `speedometer-1.2.12+26.2.jar` est dans votre dossier `.minecraft/mods/`.
- [ ] Vérifiez que Fabric Loader est mis à jour vers la version `0.15.0+`.
- [ ] Appuyez sur `F3 + F6` et vérifiez que `speedometer` n'est PAS sur `OFF`.
- [ ] Assurez-vous que l'écran de débogage `F3` est actif.

---

## 🔗 Pages associées

* [[Consolidation intelligente et dispositions|fr_fr-Smart-Consolidation-and-Layouts]]
* [[Configuration et options|fr_fr-Configuration]]
* [[Portail Wiki du Compteur de vitesse|fr_fr-Home]]
