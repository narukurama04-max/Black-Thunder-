# État du projet — 24/12/2026

## Dépôt

- Fichiers avant cet audit : `AGENTS.md`, `README.md`. Aucun sous-dossier.
- Aucun `.uproject`, `.uplugin`, `.uasset` ou `.umap` versionné.
- D'après le journal (23/12, non revérifié ici) : UE 5.9.0, projet local `outputs/BlackThunder/BlackThunder.uproject`.

## Personnages

Les trois sont à traiter comme verrouillés (consigne du 24/12). Aucun fichier d'asset n'est dans le dépôt.

| Personnage | Preuve dans le dépôt | Reste à vérifier |
| --- | --- | --- |
| Këlan | Corps validé et conservé ; `/Game/kelanMeta/MHC_Kelan` | Auto-rig absent au dernier contrôle, barbe non visible, blendshapes et textures HD absents du registre, expressions, profil, trois quarts |
| Dakarion | Déclaré validé par la consigne du 24/12 | Chemins des assets et contrôles P1 |
| Nzekiel | Déclaré validé par la consigne du 24/12 | Chemins des assets et contrôles P1 |

Carte citée au journal : `/Game/KaraDuel`.

## Plugins Unreal actifs

Inconnus : le `.uproject` n'est pas disponible. À relever par le ticket T1.

## Priorités

1. P1 — Këlan : version, auto-rig et contrôle facial.
2. Rendre le projet Unreal auditable (inventaire, puis versionnement avec Git LFS).
3. Ensuite : P2 (locs et vêtements), C1, M1, N1, T1 du programme (voir `README.md`).

## Tickets proposés — en attente de validation

« T1 à T4 » désigne ces tickets, pas les lots du programme.

| Ticket | Objet | Fichiers verrouillés pour ce ticket |
| --- | --- | --- |
| T1 | Inventaire Unreal en lecture seule | `docs/audit/inventaire-unreal.md` |
| T2 | Auto-rig et contrôle facial de Këlan | `outputs/BlackThunder/Content/kelanMeta/**`, `docs/tests/P1-Kelan.md` |
| T3 | Règles Git et Git LFS pour Unreal | `.gitignore`, `.gitattributes` |
| T4 | Déroulé narratif de la zone de Néo-Zenith | `docs/design/neo-zenith-vertical-slice.md` |

`README.md`, `PROJECT_STATE.md`, `CLAUDE.md` et `AGENTS.md` sont réservés au chef de production, qui consolide les résultats.
