# Règles techniques — BLACK THUNDER — UNBROKEN

@AGENTS.md

État courant : [PROJECT_STATE.md](PROJECT_STATE.md). Programme et journal : [README.md](README.md).

## Priorité

Vertical Slice solo à Néo-Zenith, 15 à 30 minutes, Action-RPG à la troisième personne sous Unreal Engine. Le mode en ligne vient plus tard.

## Nommage Unreal

| Préfixe | Type |
| --- | --- |
| `BP_` | Blueprint |
| `SK_` | Skeletal Mesh |
| `M_` | Matériau |

Proposés, à confirmer : `MI_` (instance de matériau), `T_` (texture), `SM_` (Static Mesh), `ABP_` (Animation Blueprint).

Les préfixes s'appliquent aux nouveaux assets. Ne pas renommer un asset existant ou validé sans ticket dédié (risque de références cassées).

## Assets validés

- Dakarion, Këlan et Nzekiel sont verrouillés.
- Toute modification exige un ticket qui nomme les fichiers. Travailler sur une copie, puis comparer les empreintes des originaux.
- Préserver les retouches locales.

## Tickets et fichiers

- Un fichier n'appartient qu'à un seul ticket ouvert.
- Les `.uasset` et `.umap` ne se fusionnent pas : un seul éditeur à la fois.
- Un ticket est terminé quand son critère de validation est prouvé. Distinguer les contrôles de fichiers des essais dans le moteur.

## Exigences physiques (lot P2)

70 locs en Groom et vêtements en Chaos Cloth. Essais définis au lot P2 du `README.md`.
