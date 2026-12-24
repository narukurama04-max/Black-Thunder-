# BLACK THUNDER — UNBROKEN

**Objectif solo** — Une démo jouable de 15 à 30 minutes à Néo-Zenith. Le mode en ligne viendra plus tard.

**Prochaine tâche · P1** — Vérifier la version de Këlan déjà travaillée dans MetaHuman et son auto-rig dans le projet Unreal. Conserver le corps validé. Relever le chemin du fichier `.uproject`, la carte de test et les assets utilisés avant toute modification.

## Programme de travail

Les crédits sont des estimations de planification. La consommation réelle reste inconnue tant qu’elle n’a pas été relevée. Les animations de locomotion sont incluses dans M1.

| Lot | Objectif | Crédits prévus | Consommés | État |
| --- | --- | ---: | ---: | --- |
| P1 | Personnages et MetaHuman | 45 | — | En cours |
| P2 | Physique des locs et des vêtements | 40 | — | À faire |
| C1 | Combat | 55 | — | À faire |
| M1 | Déplacements et pouvoirs | 35 | — | À faire |
| N1 | Zone jouable de Néo-Zenith | 35 | — | À faire |
| T1 | Optimisation et corrections | 25 | — | À faire |
| R1 | Réserve pour imprévus | 15 | — | En réserve |
| **Total** | | **250** | **—** | |

## Ordre de réalisation et tests

- [ ] **P1** — Tester Këlan au repos et en expression. Comparer les gros plans de face, de profil et de trois quarts aux références, en vérifiant les yeux, la peau, la barbe et la séparation menton-cou. Viser le réalisme facial de Hellblade II. Reprendre ces contrôles pour Dakarion et Nzekiel.
- [ ] **P2** — Sur Këlan, tester une rafale latérale, une rotation rapide et un retour au repos. Chaque loc doit bouger sur toute sa longueur avec une racine stable. Vérifier les collisions avec les épaules et les vêtements.
- [ ] **M1 · locomotion** — Enchaîner marche, course, saut et réception sur la carte de test. Vérifier les appuis, la caméra et les transitions.
- [ ] **C1** — Tester attaque, combo, esquive et reprise de contrôle contre une cible. Viser la fluidité de Phantom Blade Zero avec des animations originales. Intégrer le Ngolo au style de Nzekiel.
- [ ] **M1 · pouvoirs** — Tester le décollage, le vol et l’atterrissage de Dakarion, puis la foudre, la lumière et l’ombre. Pour Këlan, tester force brute, feu, volcan et gravité. Eau, vent et glace restent proposés pour Nzekiel.
- [ ] **N1** — Relier départ, exploration, rencontre et sortie dans une première zone de Néo-Zenith. Vérifier le parcours complet et le redémarrage.
- [ ] **T1** — Chronométrer la démo, relever les temps de trame sur le PC de test, corriger les défauts reproductibles et rejouer le parcours après correction.

## Journal des sessions

Ajouter une ligne par intervention. Reporter les dépenses mesurées dans le tableau et identifier le lot bénéficiaire de tout prélèvement sur R1 sans compter deux fois la dépense.

| Date | Lot | Modification et preuve | Test et résultat | Crédits relevés | Reprise |
| --- | --- | --- | --- | ---: | --- |
| 23/12/2026 | Organisation | Programme ajouté au dépôt | Aucun test Unreal effectué | — | P1, vérifier le projet et le rig |
| 23/12/2026 | P1 · Këlan | UE 5.9.0, `outputs/BlackThunder/BlackThunder.uproject`, `/Game/KaraDuel`, `/Game/kelanMeta/MHC_Kelan`. Relevé local `P1-Kelan.md` avec empreintes des cinq fichiers. | Face au repos dans Creator, barbe non visible. Lecture désactivée car personnage sans rig. Blendshapes et textures HD absents du registre. Corps conservé. Aucun livrable Qwen identifié dans les trois commits consultés. | — | Confirmer la version et les références, vérifier les travaux locaux de Qwen, puis tester le rig, les expressions, le profil et les trois quarts. |
| 24/12/2026 | Organisation · audit | Ajout de `PROJECT_STATE.md` et `CLAUDE.md`, quatre tickets proposés. | Inspection du dépôt : aucun `.uproject` ni asset versionné. Aucun test Unreal effectué. | — | Valider la répartition, puis lancer les tickets sur le PC qui détient le projet. |

[Consignes pour les sessions Codex](AGENTS.md)
