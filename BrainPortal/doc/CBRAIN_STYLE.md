# CBrain — directives de style (refonte UI)

Source visuelle : toile Design « CBrain — refonte UI » (Files, Tasks, Users, Add data provider, Login).
Ce fichier est la référence pour Claude Code. En cas de doute, ce fichier prime sur l'ancien CSS.

## Règles de travail

- Garder l'en-tête de licence GPLv3 (McGill) en haut de chaque fichier CSS existant.
- Ne pas renommer les classes et ids existants (`#header`, `#main-menu`, `.resource_list`, `.dt-*`, `.ui-*`, `.tsk-*`, etc.). Le JS (jQuery UI, dynamic tables) et les vues en dépendent. Changer les règles, pas les sélecteurs.
- Les CSS utilisent `<%= asset_path ... %>`. Les garder en `.css.erb` / `.scss.erb`, ne pas les convertir.
- Pas de `!important` nouveau, pas de styles inline nouveaux, pas de `min-width: 90em` sur `body`.
- Aucune information portée par la couleur seule : tout statut a une pastille ET un texte.
- Livrer par phases, un commit par phase :
  1. variables + typographie + tables (CSS seulement)
  2. layout : barre haute + sidebar (touche `app/views/layouts/*`)
  3. formulaires, dialogues, login

## Tokens (à mettre dans `:root`)

```css
:root {
  /* texte et surfaces */
  --cb-ink: #0F1B26;
  --cb-muted: #556575;          /* texte secondaire, 6:1 sur blanc */
  --cb-ground: #F5F7FA;         /* fond de page */
  --cb-surface: #FFFFFF;        /* cartes, tables */
  --cb-line: #E2E8EF;           /* bordures de cartes */
  --cb-row-line: #EDF1F5;       /* séparateurs de lignes */
  --cb-row-hover: #F7FAFC;
  --cb-th-bg: #F0F4F8;
  --cb-th-ink: #3B4A59;
  --cb-input-border: #C3CED9;

  /* marque */
  --cb-brand: #0471B4;          /* boutons primaires, liens actifs (texte blanc dessus : 5.2:1) */
  --cb-brand-ink: #035A8F;      /* liens et texte de marque sur blanc ou teinte */
  --cb-brand-tint: #E8F3FA;     /* élément actif de la sidebar, chip Admin */
  --cb-navy: #0B2F47;           /* barre haute */
  --cb-accent: #05A3D6;         /* pastille du logo, avatar */

  /* statuts : fond / texte / pastille */
  --cb-ok-bg: #E7F6EE;   --cb-ok-ink: #146C3E;   --cb-ok-dot: #1E9E5A;
  --cb-bad-bg: #FDECEA;  --cb-bad-ink: #B42318;  --cb-bad-dot: #D92D20;
  --cb-warn-bg: #FFF4E0; --cb-warn-ink: #8A5300;
  --cb-arch-bg: #F1ECFA; --cb-arch-ink: #5B3A99;
  --cb-chip-bg: #EEF2F6; --cb-chip-ink: #3B4A59;

  /* forme */
  --cb-radius-ctl: 8px;         /* boutons, champs */
  --cb-radius-card: 12px;       /* cartes, tables */
  --cb-radius-pill: 999px;

  /* typo */
  --cb-font: Inter, system-ui, -apple-system, "Segoe UI", sans-serif;
  --cb-mono: "JetBrains Mono", ui-monospace, SFMono-Regular, Menlo, monospace;
}
```

Ancien bleu `#05A3D6` (bannière) devient accent seulement. Ancien `#0471B4` (en-têtes de tables) devient la couleur des boutons primaires, plus des en-têtes.

## Typographie

| Usage | Taille / interligne | Graisse |
|---|---|---|
| Texte de base (`body`) | 14px / 20px | 400 |
| Cellules de tables | 13px / 18px | 400 |
| Texte d'aide, métadonnées, chips | 12px / 16px | 400 ou 500 |
| h1 de page | 28px / 34px, letter-spacing -0.015em | 600 |
| h2 de section, titre de carte | 17px / 24px | 600 |
| Libellé de champ | 13px | 500 |

- Police : Inter. JetBrains Mono pour noms de fichiers, logins, versions, ids.
- Minimum absolu 12px. Plus de Verdana 11px.
- Chiffres de tables : `font-variant-numeric: tabular-nums`.
- Liens : couleur `--cb-brand-ink`, sans soulignement dans les tables et la navigation, soulignés dans le texte courant. Fini le `blue` et le `red` bruts.

## Layout

- Barre haute : 60px, fond `--cb-navy`, texte blanc. Contenu : logo, liens principaux (Dashboard, Projects, Messages, Help, Email support), recherche globale (320px), EN / FR, menu utilisateur, Sign out. Elle remplace la bannière bleue de 6.5em et la barre `.account`.
- Sidebar : 248px, remplace les onglets `#main-menu`. Deux groupes :
  - Data and compute : Files, Tasks, Data providers, Servers, Tools, Tool configurations
  - Administration : Users, Quotas, Access profiles, Resource usage, Sites, Exception logs, Signups, Ongoing
  - Item actif : fond `--cb-brand-tint`, texte `--cb-brand-ink`, graisse 600, `aria-current="page"`.
- Contenu : padding 24px 32px, fond `--cb-ground`. Titre de page + sélecteur de projet (« Project: All ») au-dessus, actions à droite.
- Responsive : rangée `flex-wrap`, sidebar `flex: 0 0 248px`, contenu `flex: 999 1 560px; min-width: 0`. En dessous de ~800px la sidebar passe au-dessus.
- Espacement : échelle 4 / 8 / 12 / 16 / 24 / 32.

## Composants

**Boutons** : hauteur 40px (44px pour le CTA de login), radius 8px, 14px/500.
- Primaire : fond `--cb-brand`, texte blanc (Launch, Create user, Create provider).
- Secondaire : fond blanc, bordure `--cb-input-border`, texte `--cb-ink`.
- Focus visible : `outline: 2px solid var(--cb-brand); outline-offset: 2px`.

**Champs** : hauteur 40px, radius 8px, bordure `--cb-input-border`, libellé au-dessus (jamais à gauche). Texte d'aide sous le champ en 12px muted. Select : apparence native retirée, chevron en SVG. Remplace les widgets Chosen dans les formulaires quand c'est possible, sinon les restyler avec les mêmes tokens.

**Cartes** : fond blanc, bordure `--cb-line`, radius 12px, padding 24px. Les `fieldset` des formulaires deviennent des cartes avec h2 et note à droite (« Shown for SSH-based provider types »).

**Tables** (`.dt-*`, `.resource_list`, `#tasks_table`, `#userfiles_table`) :
- Conteneur : carte (bordure, radius 12, `overflow: hidden`) avec un enfant `overflow-x: auto`. La table garde sa largeur naturelle (`min-width` par table), elle ne s'étire plus.
- En-tête : fond `--cb-th-bg`, texte `--cb-th-ink`, 12px/600, aligné à gauche, icône de tri discrète. Plus de bandeau bleu avec texte blanc.
- Lignes : fond blanc, séparateur `--cb-row-line`, plus de zébrage, survol `--cb-row-hover`. Padding vertical 11px (confortable) ou 5px (compact), horizontal 12px.
- Colonnes : texte à gauche (sauf nombres), `white-space: nowrap` seulement pour dates, tailles, statuts.
- Noms de fichiers longs : une ligne, `text-overflow: ellipsis`, `max-width: 340px`, attribut `title`.
- Cellules à deux lignes : valeur principale + métadonnée 12px muted (ex. `was 257.1 MB · 236 files`, `updated 2025-10-11 12:05`).
- Colonnes secondaires (Tags, Description) derrière un bouton « Columns ».
- Pagination sous la table : « Page 1 of N », « Rows per page », Previous / numéros / Next, cibles de 40px, page courante en `--cb-brand`.

**Chips de statut** : pastille 7px + texte, radius pill, 12px/500, padding 2px 9px.

| Statut | Fond / texte | Pastille |
|---|---|---|
| In sync, Completed, Active | `--cb-ok-*` | `--cb-ok-dot` |
| Failed on cluster, Locked | `--cb-bad-*` | `--cb-bad-dot` |
| Unavailable | `--cb-warn-*` | aucune |
| Archived | `--cb-arch-*` | aucune |
| Type de fichier, rôle normal | `--cb-chip-*` | aucune |
| Admin User | `--cb-brand-tint` / `--cb-brand-ink` | aucune |
| Core Admin | `--cb-arch-*` | aucune |

Ligne de tâche « unavailable » : fond `#FFF7F8` plus chip Unavailable (remplace le rose `#fcd1de`).

**Messages flash** (`.flash_*`, `.message_display_table`) : fond pâle du statut, texte foncé du statut, bordure 1px, radius 8px. Pas de bordure de 2px ni de `cornsilk`.

## Correspondance ancien → nouveau

| Ancien | Nouveau |
|---|---|
| `body` Verdana 12px, `min-width: 90em` | Inter 14/20, fond `--cb-ground`, pas de min-width |
| `#header` (6.5em, `#05A3D6`) + `.account` (`#0471B4`) | barre haute navy 60px |
| `#main-menu` onglets arrondis | sidebar 248px |
| `.resource_list th` fond `#0471B4`, texte blanc | en-tête `--cb-th-bg`, texte `--cb-th-ink` |
| `.dt-head > tr` fond `#0471b4` | idem |
| `.dt-body > tr:nth-child(odd)` `#f9f9f9` | pas de zébrage |
| `table td` 11px, `table { border: 2px solid black }` | 13px, pas de bordure externe noire |
| `.action_link` / `a` bleu ou noir brut | `--cb-brand-ink`, sans soulignement dans les tables |
| `.project_button:hover { transform: scale(1.3) }` | carte avec ombre légère, pas de zoom |
| `h2`, `h3` avec `border-bottom: 2px solid #bbb` | titres sans filet, 17/24 |
| `.launch_bar` bordure 2px bleue | barre d'actions sans bordure, boutons alignés à gauche |
| Dialogues jQuery UI (`.toolsDialogClass` titre `#05a3d6`) | titre blanc, bordure `--cb-line`, radius 12px |

## Pages de référence

- **Files** : stats en bandeau (entries, total size, hidden, archived, locked), recherche + sélection, table 10 colonnes (case, nom, type, owner, created, size, project, access, provider, status).
- **Tasks** : barre d'actions (Update attributes, For failed tasks, For completed tasks, Terminating and cleaning up, Archiving), table avec tâche + version + run, description, owner, project, server, status, workdir, results on, submitted / updated.
- **Users** : recherche, compteurs (users, active, locked), colonne Account (Active / Locked), actions Switch et Access en liens.
- **Add data provider** : cartes General, SSH parameters, Physical data location, Containerized storage, Cloud storage, plus table des matières à droite.
- **Login** : carte centrée 420px, champs empilés, séparateur « OU », boutons Globus et CILogon avec note en dessous.

## Points à confirmer avant de coder

- Le rouge actuel sur les logins et owners signifie-t-il « compte verrouillé » ? La maquette le traduit par un chip Locked.
- Le regroupement de la sidebar est une proposition, pas une structure existante.
- Le wordmark « cbrain » de la maquette est un placeholder : garder le vrai logo.
- Les données de la maquette sont fictives.

## Accessibilité

- Contraste 4.5:1 minimum pour le texte, 3:1 pour les composants graphiques.
- Vrais `<button>`, `<a href>`, `<label for>` ; pas de `div` cliquable.
- `aria-label` sur les boutons à icône seule, `aria-current="page"` sur la navigation, `scope="col"` sur les `th`.
- Cibles tactiles et boutons à 40px minimum.
