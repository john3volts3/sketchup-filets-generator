# Journal de bord — Tige filetée M10×1,5 L=50 mm

Session du 2026-04-30. Utilisateur : Daniel.

## Demande initiale

> Crée une vis métrique 10, pas normal, de 5 cm de long en SketchUp version 2021. 24 segments par tour, brut.

Reformulation après échange : tige filetée seule (sans tête), pas normal P = 1,5 mm, 24 segments par tour, brut (extrémités plates, sans chanfrein).

## Itérations

### Itération 1 — Choix du format

Format `.skp` natif non réalisable depuis l'environnement (format propriétaire fermé, pas de bibliothèque Python officielle). Trois options proposées :

- A. Script Ruby pour SketchUp 2021 (recommandé)
- B. Fichier STL importable
- C. Fichier DAE (Collada)

Décision utilisateur : **STL** d'abord, puis Ruby en complément.

### Itération 2 — Génération STL

Script Python (`gen_vis_m10.py`) avec :

- Profil ISO 261/724 paramétré (H = P·√3/2, crête P/8, fond P/4, flancs 30°)
- Grille (θ × z) de 24 × 801 sommets
- Maillage : 38 400 triangles latéraux + 48 triangles couvercles = **38 448 triangles**
- Écriture STL binaire avec normales calculées par produit vectoriel

**Vérification** : maillage watertight (57 672 arêtes uniques, toutes partagées par exactement 2 triangles), boîte englobante Ø 10,0000 × L 50,0000 mm. Conforme.

→ Livré : `vis_M10x1.5_L50_brut.stl`

### Itération 3 — Génération Ruby SketchUp 2021

Script Ruby `vis_M10_sketchup2021.rb` avec même fonction `radius_at(θ, z)` que le générateur Python. Méthode : `Geom::PolygonMesh` + `entities.fill_from_mesh` pour performance.

→ Livré : version 1 (4 800 octets, 130 lignes).

### Itération 4 — Bug visuel rapporté

> La version Ruby est ratée, le creux entre les filets ressort comme si c'était un deuxième filet.

**Diagnostic** : tolérance interne SketchUp ≈ 0,0254 mm (0,001″). Les arêtes axiales du script (`dz = P/24 = 0,0625 mm ≈ 0,00246″`) sont juste au-dessus de cette limite, dans la zone où SketchUp peut fusionner ou recomposer les facettes. Source : doc Trimble + communauté SketchUp Sage.

**Solution proposée et appliquée** : *scale-trick* standard SketchUp.

- Construction de toute la géométrie à `SCALE = 100×` la taille réelle (arêtes axiales ~6 mm, largement au-dessus de la tolérance).
- Application en fin de procédure de `Geom::Transformation.scaling(ORIGIN, 1/100)` au groupe pour revenir à 1:1.

Modifications chirurgicales :

1. Ajout constante `SCALE = 100.0`
2. `Geom::Point3d.new((x*SCALE).mm, (y*SCALE).mm, (z*SCALE).mm)` pour tous les sommets
3. Centre haut couvercle à `(L*SCALE).mm`
4. `group.transform!(Geom::Transformation.scaling(ORIGIN, 1.0/SCALE))` après `fill_from_mesh`

Aucune autre modification (logique métier, profil, segments inchangés).

### Itération 5 — Problèmes périphériques

- Le fichier `.rb` a subi une troncature lors d'une écriture intermédiaire (Write tool a coupé à 4898 octets) → réécriture via bash heredoc, syntaxe revérifiée OK.
- Le fichier a été renommé localement par l'utilisateur en `vis_M10x1.5_L50_brut.rb`.
- Confusion sur l'accessibilité du dossier P:\ : finalement le `Write` tool peut écrire directement sur P:\ même si le sandbox bash ne le voit pas.

## État final

- `vis_M10x1.5_L50_brut.stl` : ✓ validé, watertight, dimensions exactes
- `vis_M10x1.5_L50_brut.rb` (alias `vis_M10_sketchup2021.rb`) : ✓ syntaxe validée, scale-trick appliqué — **à valider visuellement par l'utilisateur** dans SketchUp 2021.

---

## Session du 2026-05-01

### Objectif
Création du plugin SketchUp `vis_filets_generator` — générateur paramétrique de tiges filetées et écrous hexagonaux, ISO ou optimisé FDM, compatible SketchUp 2014+.

### Fichiers créés

| Fichier | Rôle |
|---------|------|
| `vis_filets_generator.rb` | Loader, enregistre l'extension SketchUp |
| `vis_filets_generator/main.rb` | Guard `@loaded`, menu Extensions > Vis & Filets > Générer… |
| `vis_filets_generator/presets.rb` | Tables M3–M20 ISO (DIN 934) + table pas FDM recommandés |
| `vis_filets_generator/profiles.rb` | `IsoProfile` (V 60°) et `PlasticProfile` (trapézoïdal 30°) |
| `vis_filets_generator/geometry.rb` | `generate_tige` + `generate_ecrou` via `Geom::PolygonMesh` |
| `vis_filets_generator/dialog.rb` | UI `WebDialog` (2014+) / `HtmlDialog` (2017+), HTML embarqué |

### Paramètres de l'interface

1. Profil : ISO métrique / Optimisé plastique FDM
2. D (mm) — dropdown M3–M20 (ISO) ou saisie libre, toujours éditable
3. Pas P (mm) — auto-rempli, toujours éditable
4. Hauteur (mm)
5. ☑ Tige filetée  ☑ Écrou hexagonal (checkboxes, les deux cochables simultanément)
6. Gap (mm) — toujours visible, défaut 0,3 ISO / 0,4 plastique
7. Chanfrein (case à cocher)
8. Segments/tour — contraint multiple de 6, défaut 24

### Décisions techniques

- **Scale-trick adaptatif** : `compute_scale(pitch, n_theta, uf)` → SCALE=100 si l'espacement min de l'hélice < 0,1" (mm/cm), SCALE=1 sinon (mètres). Construction à SCALE× puis `group.transform!(1/SCALE)`.
- **Unité du modèle** : `unit_factor` lit `model.options['UnitsOptions']['LengthUnit']` et retourne le facteur de conversion vers les pouces SketchUp. Coordonnées = `valeur * SCALE * uf`.
- **Écrou** : 1 seul `PolygonMesh` complet (filet interne winding inversé + faces annulaires hex + parois hex). Zéro booléen. Solide garanti.
- **Profil plastique** : trapézoïdal 30°, profondeur 0,65×P, arêtes vives, vertices placés aux 6 transitions de phase par pas.
- **Faces dégénérées** : skip `unless dup_i / dup_i2` sur les faces latérales pour éliminer les faces à hauteur nulle issues de `pad_columns!`.
- **Chanfrein** : tronc de cône haut uniquement, Lc=pitch, angle 45°. Force tous les points de la zone à `cone_r(z)` (surface lisse, pas de texture hélicoïdale). Face haute = disque plat au rayon `r_major - pitch`.
- **Compatibilité** : `WebDialog` si SU < 2017, `HtmlDialog` si SU 2017+, détection à l'exécution.

### Bugs corrigés en cours de session

| Bug | Cause | Correction |
|-----|-------|-----------|
| `can't convert Array into Float` | `[[0.0, zt]].each` au lieu de `[0.0, zt].each` | Correction syntaxe |
| Objets à mauvaise échelle | `.mm` hardcodé, unité modèle non lue | `unit_factor` + `compute_scale` |
| 48 arêtes coplanaires (haut) | `pad_columns!` duplique z=L → faces hauteur 0 | `unless dup_i / dup_i2` |
| 9 arêtes à 3 faces | Lignes centrales ajoutées comme edges mesh dans l'écrou | Suppression des lignes centrales |
| Écrou avec chanfrein = solide sans trou | Cone clip fermait l'alésage à r=0 | `apply_bore_chamfer` séparé avec `max` |
| Écrou diamètre trop grand | `r_bore_min = (D+gap)/2` au lieu de `r_minor_tige + gap` | `r_bore_min = ext_prof.r_minor + gap` |
| Gap appliqué au diamètre au lieu du rayon | Division par 2 inutile | Suppression de `gap / 2.0` |
| Chanfrein tige : creux remontaient au niveau du cône | `force cone_r` modifiait les creux | `min(r, cone_r)` → cône soustrait uniquement |
| Chanfrein tige : cylindre au bout (cône invisible) | `lc = r_major - r_minor` trop court | `lc = pitch` (1 pas, angle 45°) |

### État final validé ✅ (session 2026-05-01)

- ✅ Tige ISO sans chanfrein — géométrie parfaite, imprimée et validée
- ✅ Tige ISO avec chanfrein — imprimée, engranée et validée
- ✅ Écrou ISO sans chanfrein — diamètres corrects, jeu radial = gap
- ✅ Tige + écrou générés simultanément
- ✅ Toutes unités (mm, cm, m)
- ⚠ Profil plastique FDM — à valider à l'impression

---

## Session du 2026-05-02 — Stabilisation v1.5.0

### Corrections majeures

**Écrou cassé (régression) — cause identifiée et résolue**
- Symptôme : le filet de l'écrou ne parcourait pas toute la hauteur du trou, ou se refermait aux extrémités.
- Cause racine : le "flat-face fix" (commit `fdc9b07`) écrasait les features hélicoïdales à z=0 et z=L de l'alésage avec `r_bore_min`. Cela supprimait les crêtes naturelles du filet en début/fin de hauteur.
- Solution : restauration de `geometry.rb` et `profiles.rb` depuis le commit `592d925` (base propre) via `git checkout`. Seuls les ajouts approuvés ont été réappliqués (hauteurs séparées, min_core_ratio). Le flat-face fix a été entièrement supprimé.
- La légère non-planarité des faces annulaires (conséquence) est acceptable, conformément à la décision du 2026-05-01.

**Chanfrein — approche abandonnée, nouvelle stratégie définie**
- Les tentatives de chanfrein par calcul direct dans `build_columns` ont causé des régressions en cascade (tige OK mais écrou cassé à chaque fois).
- Nouvelle approche décidée pour la session suivante : **boolean subtract avec les outils Eneroth**.
  - Tige : soustraire un "ring frustum" (cylindre avec cône creusé) positionné au sommet de la tige
  - Écrou : soustraire un cône simple des deux faces de l'alésage
  - Hauteur du chanfrein : 1 pas (valeur par défaut), configurable via paramètre dans le dialog

### État v1.5.0 ✅

- ✅ Tige ISO sans chanfrein — parfaite (imprimée et engranée)
- ✅ Écrou ISO sans chanfrein — parfait (filet régulier de z=0 à z=L)
- ✅ Profil plastique FDM (angle d'overhang + min core)
- ✅ Hauteurs séparées tige/écrou, persistence des paramètres
- ✅ Dialog en anglais, paramètres grisés si non applicables
- ⏳ Chanfrein — à implémenter en session suivante (boolean Eneroth)

---

## Session du 2026-05-01 (suite — v1.2.0)

### Nouvelles fonctionnalités

**Persistence des paramètres** (`dialog.rb`)
- `Sketchup.write_default` / `read_default` — tous les paramètres sont sauvegardés dans le registre SketchUp à chaque génération et restaurés à l'ouverture du dialog.
- Fonction JS `initForm(SAVED)` : restaure les valeurs sans déclencher les handlers de cascade.

**Profil plastique FDM refait** (`profiles.rb`)
- Ancien : trapézoïdal 30° avec sections plates → angle du flanc ≈ 21° depuis l'horizontale (bavures à l'impression).
- Nouveau : profil en V (même forme qu'ISO) avec profondeur dérivée de l'angle d'overhang max.
- Formule : `depth = (P/2) × tan(angle_vertical)`
- Le profil plastique devient distinct de l'ISO par sa profondeur (adaptée à l'imprimante), non par sa forme.

**Paramètre "Angle / verticale (°)"** (`dialog.rb`)
- Visible uniquement pour le profil plastique FDM.
- Défaut : 60° (depuis la verticale = 30° depuis l'horizontale — imprimante standard).
- Permet d'adapter le profil au refroidissement de l'imprimante (valeur élevée = imprimante performante = filet plus profond).
- Sauvegardé avec les autres paramètres.

### Corrections

| Bug | Cause | Correction |
|-----|-------|-----------|
| Profil plastique sans overhang correct | Sections plates → angle flanc 21° | Profil en V, angle paramétrable |
| Paramètre angle sans effet | Cap 0,65P trop bas (atteint dès 52°) | Suppression du cap, seul garde-fou physique r_minor ≥ 0.1×r_major |

### État v1.2.0 ✅

- ✅ Paramètres persistants entre sessions
- ✅ Profil plastique paramétrable par angle d'overhang (validé visuellement)
- ✅ Angle 30° vs 70° depuis la verticale → profondeurs clairement différentes

---

## Session du 2026-05-01 (suite — v1.3.0)

### Correction : faces top/bottom de l'écrou

**Problème** : les faces annulaires (top et bottom) de l'écrou comportaient des lignes parasites et n'étaient pas planes. Cause : `b_idx[0]` et `b_idx[nz-1]` avaient des rayons variables (profil hélicoïdal oscillant entre r_bore_min et r_bore_max), rendant les triangles de la face annulaire non coplanaires.

**Approche rejetée** : ajout d'anneaux de transition séparés → désastreux (anneau parasite, lignes dans tous les sens).

**Correction retenue** (`build_columns`, bore=true) : forcer r=r_bore_min aux caps z=0 et z=L pour le bore. Si une feature existe déjà à z=0 avec un rayon du profil (ex. r_bore_max), ce rayon est écrasé par r_bore_min. Résultat : toutes les colonnes ont r=r_bore_min aux extrémités → faces annulaires planes.

**État** : acceptable pour opérations booléennes sur solides. Quelques lignes résiduelles visibles mais n'affectent pas la solidité.
- ⚠ Chanfrein écrou — à valider à l'impression
- Plugin livré dans `P:\develop\2026\claude\sketchup-filets\`
- Copié dans `%APPDATA%\SketchUp\SketchUp 2021\SketchUp\Plugins\`

---

## Session du 2026-05-02 — v1.6.0

### Chanfrein par boolean subtract (fonctionnalité principale)

**`geometry.rb`** — implémentation complète :

- `solid_subtract(model, target, tool)` : helper portable Pro/Eneroth. Native SU : `tool.subtract(target)` (receiver = cutter). Eneroth : `Eneroth::SolidTools.subtract(target, tool)`. Les deux outils fonctionnent en sens contraires.
- `apply_chamfer_rod` : ring frustum (A=r_major/z_bot, B=r_outer/z_bot, C=r_outer/z_top, D=r_minor/z_top) soustrait de la tige. Enveloppé dans `start_operation`/`commit_operation`. Sur échec : `tool.erase!` + `abort_operation`.
- `apply_chamfer_nut` : deux frustums solides (z=0 et z=L). Cones étendus de ±ε en z et r pour éviter faces coplanaires/tangentes avec l'écrou. Même gestion d'erreur que rod.
- `generate` : l'écrou est généré à `x_off = d×2.5+gap` (séparé du rod) pendant toute la génération et le chanfrein, puis déplacé à x=0 — élimine l'interférence booléenne intermittente quand rod+nut sont au même point.
- `make_profile_custom` : paramètre `max_overhang_deg` ajouté et transmis à `PlasticProfile` — corrige l'angle du filet de l'écrou FDM (était 60° par défaut au lieu de l'angle utilisateur).

### Profil plastique FDM — fond plat (correction)

**`profiles.rb`** — `PlasticProfile` :

- L'angle des flancs est désormais **constant** = `max_overhang_angle`, quel que soit le pitch.
- Calcul `f1 = min(z_flank / pitch, 0.5)` où `z_flank = (r_major − r_minor) / tan(angle)`.
- Si `f1 < 0.5` : profil trapézoïdal — fond plat à `r_minor_min` entre les phases `f1` et `1−f1`.
- Si `f1 = 0.5` : profil V pur (comportement précédent).
- `feature_phases` adapté pour placer les vertices aux transitions flanc/plat.

### Dialog — améliorations UI

**`dialog.rb`** :

- **Ordre des cards** : "Parts to create" déplacé avant "Dimensions".
- **Hints toujours visibles** : `angle_hint` et `core_hint` toujours rendus (texte grisé en mode ISO, plein en plastique) — plus de layout shift.
- **Debug resize** : listener `window.addEventListener('resize')` → callback Ruby `log_size` → `puts "[VFG] Dialog content size: WxH"`.
- **Mémoire par mode** : `modeStates = { iso: {...}, plastic: {...} }`. `onProfileChange()` sauvegarde l'ancien mode et restaure le nouveau — aucun paramètre perdu au switch. Persistance entre sessions via clés préfixées (`iso_d`, `plastic_pitch`…) dans le registre SketchUp.
- **Taille fenêtre** : 360×620 px.

### Fichiers modifiés
- `vis_filets_generator/geometry.rb`
- `vis_filets_generator/profiles.rb`
- `vis_filets_generator/dialog.rb`

---

## Session du 2026-05-03 — v1.7.0

### Chanfrein écrou — outil sablier unique (fix définitif)

**`geometry.rb`** — `apply_chamfer_nut` réécrite :

- Remplace les deux booleans chaînés (un par face) par un **seul outil sablier** : cone_bas + cylindre_central + cone_haut, en un seul `PolygonMesh`.
- Le cylindre central (r < r_bore_min) traverse l'alésage sans toucher le filet → la soustraction en une opération applique les deux chanfreins simultanément.
- Élimine l'échec intermittent sur M5 (et M4/M6 occasionnel) causé par le résultat du premier boolean non reconnu comme solide valide par SketchUp pour le deuxième.
- Guard ajouté : si `lc > L/2`, le chanfrein est ignoré avec message.
- Validé sur M3 à M10.

### Nettoyage visuel et repères de centre

**`geometry.rb`** — nouvelles fonctions :

- `cleanup_coplanar_edges(entities)` : masque (smooth+soft+hidden) les arêtes entre faces coplanaires. Appliqué **uniquement au nut** — le rod garde ses lignes naturelles de triangulation qui servent de repère de centre.
- Le rod conserve les rayons du cap fan (autant que segments/tour), qui passent par le centre géométrique des deux faces circulaires.

### Restructuration de `generate`

- Profil tige et écrou toujours calculés (plus uniquement si chanfrein).
- Chanfrein, cleanup et centre gérés en séquence explicite pour tige et écrou.

### Fichiers modifiés
- `vis_filets_generator/geometry.rb`

---

## Session du 2026-05-03 (suite) — v1.8.0

### Nouvelle stratégie de génération de l'écrou (geometry.rb)

- `generate_ecrou` réécrit : **prisme hex plein − bore rod** (boolean subtract)
- `generate_hex_prism` : prisme hexagonal propre (6 sommets/ring, aucun filet)
- `generate_tige` refactorisé : accepte `profile_override` et `length_override` pour réutilisation comme bore rod
- Bore rod s'étend de `ext_bot=0,01` sous z=0 et `ext_top=0,5` au-dessus → coupes nettes, déphasage minimal
- Élimine les arêtes/faces parasites présentes dans l'ancienne génération all-in-one

### Chanfrein écrou — outil sablier (geometry.rb)

- Outil sablier unique (cone + cylindre + cone) en un seul boolean
- Plus de chaînage → fiable sur M3–M12 (validé), élimine l'erreur intermittente M5
- ext = 1 pitch de chaque côté pour garantir la coupe propre

### Table ISO étendue M3–M32 (presets.rb + dialog.rb)

- Ajout M22, M24, M27, M30, M32 avec valeurs DIN 934 (s_flat, pitch, hauteur)
- Dropdown dialog mis à jour avec les nouvelles tailles
- Table JS synchronisée

### Hex FDM : taille dynamique selon D (geometry.rb)

- Mode FDM (m_size='custom') : ISO de taille ≥ D le plus proche, sinon 2×D
- Avant : toujours M6 (valeur sauvegardée figée)

### Fix dialog — champs toujours non-cliquables (dialog.rb)

- Bug : `setDim(id, false)` mettait `pointerEvents=''` → CSS class `.dim` reprenait
- Fix : `pointerEvents='auto'` (une lettre, un mot de plus)
- Affecte : Chamfer height, Max overhang angle, Min. core %D

### Fichiers modifiés
- `vis_filets_generator/geometry.rb`
- `vis_filets_generator/presets.rb`
- `vis_filets_generator/dialog.rb`
- `README.md`, `FSD.md`

---

## Session du 2026-05-03 (fin) — v1.8.1

### Dialog FDM — hints et chamfer height (dialog.rb)

- `updateNutHeightHint()` : affiche `⚠ N×P` en rouge si nut height < 3×P, `✓ N×P` en vert si OK — visible uniquement en mode FDM avec écrou coché
- `onPitchChange()` : met à jour `chamfer_height = P/2` et le hint quand le pitch est modifié manuellement
- `onDChange` FDM : met également à jour chamfer_height = P/2
- `loadModeState('plastic')` : chamfer_height par défaut = P/2 (au lieu de P)
- `modeStates.plastic.chamfer_height` : valeur initiale corrigée à 1.25 (= 2.5/2)
- Span `nut_height_hint` ajouté au champ Nut height

### Fichiers modifiés
- `vis_filets_generator/dialog.rb`

---

## Session du 2026-05-04 — v1.9.0

### Nouvelle pièce : Tap (taraud) — `geometry.rb`, `dialog.rb`

**Géométrie du tap** (3 solides unionnés) :
- **Bore rod fileté** : même profil que l'alésage de l'écrou (r_bore_max = r_major + gap, r_bore_min = r_minor + gap). Longueur allongée de `r_bore_max × 1,1` pour compenser le cone d'entrée.
- **Chanfrein d'entrée 45°** (`apply_chamfer_tap_bottom`) : cône plein apex au centre (r=0, z=0), base à z=r_bore_max avec rayon r_bore_max. Coupe jusqu'au centre pour créer la pointe conique caractéristique du taraud.
- **Cylindre de dégagement** : rayon = `r_minor × 0,95` (légèrement sous le diamètre intérieur du filet), hauteur = D.
- **Prisme carré** : côté = `r_cyl / √2 × 0,9` (inscrit dans le cylindre avec marge 10%), hauteur = `0,45 × D`. Proportions ISO 529.
- **Union booléenne** des 3 parties (Pro/Eneroth). En cas d'échec : 3 groupes nommés séparément (Thread/Shank/Square).
- **Couleur** : matériau du premier objet sélectionné dans SketchUp au moment de la génération. Aucune couleur assignée si pas de sélection ou pas de matériau.

**Dialog — card "Parts to create"** :
- Troisième case "Tap" avec champ "height" inline à droite.
- Champ Gap actif dès que Hex nut OU Tap est coché.
- Champ "Tap color" (swatch cliquable) : lit la couleur de l'objet sélectionné. Si aucun matériau, swatch hachuré = aucune couleur assignée.

**Dialog — améliorations layout** :
- Les 3 lignes "Threaded rod / Hex nut / Tap" regroupées sur une ligne chacune : checkbox + label (largeur fixe 110 px) + "height" + input. Gain ≈ 60 px de hauteur.
- Debug resize réactivé (listener `window.resize` → console Ruby).
- Taille fenêtre configurable ligne 465 de `dialog.rb`.

**Sauvegarde paramètres** :
- `create_taraud`, `length_taraud` persistés dans le registre SketchUp.
- Gap : sauvegarde immédiate à chaque modification (callback `save_gap` Ruby), indépendamment de "Générer".

### Fichiers modifiés
- `vis_filets_generator.rb` (version → 1.9.0)
- `vis_filets_generator/geometry.rb`
- `vis_filets_generator/dialog.rb`
- `FSD.md`

---

## Session du 2026-05-04 (suite) — v1.9.1

### Status bar — progression visible (`geometry.rb`)

- Ajout de `Sketchup.status_text` aux étapes clés de la génération.
- Messages affichés en bas à gauche de SketchUp pendant le traitement : bore rod, boolean subtract écrou, chanfrein tige/écrou, entry chamfer tap, shank cylinder, square drive, boolean union tap.
- Remise à zéro `Sketchup.status_text = ''` à la fin (succès ou erreur).

### Fichiers modifiés
- `vis_filets_generator.rb` (version → 1.9.1)
- `vis_filets_generator/geometry.rb`

---

## Session du 2026-05-04 (suite) — v1.9.2

### Traduction complète EN (dialog.rb, geometry.rb, main.rb, vis_filets_generator.rb)

Tous les termes français visibles par l'utilisateur traduits en anglais :
- Titre dialog : `Vis & Filets — Generateur` → `Vis & Filets — Generator`
- Bouton : `Generer` → `Generate`
- Menu : `Generer...` → `Generate…`
- Noms de groupes : `Tige …` → `Rod …`, `Ecrou …` → `Nut …`
- Noms d'opérations undo : `Deplacer ecrou` → `Move nut`, `Ecrou boolean` → `Nut boolean`, `Chanfrein tige` → `Rod chamfer`, `Chanfrein ecrou` → `Nut chamfer`, `Vis & Filets` → `Thread Generator`
- Messages d'erreur : traduits en anglais
- Description extension : traduite en anglais

### Fix : groupes renommés "Difference" après chanfrein (geometry.rb)

Le boolean subtract de SketchUp renommait le groupe résultat "Difference".
Correction : nom sauvegardé avant `apply_chamfer_rod` / `apply_chamfer_nut`, restauré sur le groupe résultat.

### Fix : Gap sauvegardé immédiatement (dialog.rb)

Ajout de `oninput` en plus de `onchange` sur le champ Gap — sauvegarde à chaque frappe, pas seulement sur perte de focus.

### Test runner v1.9.1 → v1.9.2 (test_vis_filets.rb)

- Correction affichage premier test : `advance.call` déclenché via `sketchup.ready()` depuis `window.onload`
- 47 tests couvrant rod, nut, tap, FDM, combinés, UI, status bar, noms anglais

### Fichiers modifiés
- `vis_filets_generator.rb` (version → 1.9.2)
- `vis_filets_generator/dialog.rb`
- `vis_filets_generator/geometry.rb`
- `vis_filets_generator/main.rb`
- `test_vis_filets.rb`

## Session du 2026-05-04 (fix compat) — v1.9.2 Ruby 2.2

### Fix : compatibilité SketchUp 2017 (Ruby 2.2)

Trois syntaxes Ruby 2.3+ remplacées par des équivalents Ruby 2.0+ :

- **`&.` (safe navigation operator)** dans `geometry.rb` (3 occurrences) :
  - `tige_group&.valid?` → `!tige_group.nil? && tige_group.valid?`
  - `ecrou_group&.valid?` → `!ecrou_group.nil? && ecrou_group.valid?`
- **`<<~` (squiggly heredoc)** dans `dialog.rb` et `test_vis_filets.rb` :
  - Remplacé par `<<'HTML'` (heredoc standard)
  - Délimiteur de fermeture `HTML` ramené en colonne 0 (exigence Ruby pour `<<`)

Testé et validé dans SketchUp 2017.

### Fichiers modifiés
- `vis_filets_generator/geometry.rb`
- `vis_filets_generator/dialog.rb`
- `test_vis_filets.rb`
- `build/vis_filets_generator.rbz` (reconstruit)

---

## Session du 2026-05-05 — Livraison v1.9.2

### Première publication sur Sketchucation

- Rédaction des Release notes pour la publication Sketchucation (première mise en ligne du plugin).
- Mise à jour des références de version `v1.9.0` → `v1.9.2` dans `README.md` et `MANUEL.md`.
- Reconstruction du `.rbz` : `build/vis_filets_generator_v1.9.2.rbz`.

### Fichiers modifiés
- `README.md`
- `MANUEL.md`
- `build/vis_filets_generator_v1.9.2.rbz` (reconstruit)

---

## Sources et références utilisées

- ISO 261:1998 — *ISO general purpose metric screw threads — General plan*
- ISO 724:1993 — *ISO general-purpose metric screw threads — Basic dimensions*
- Trimble SketchUp Ruby API : classe `Geom::PolygonMesh`, méthode `Sketchup::Entities#fill_from_mesh`
- Documentation SketchUp Sage et forums Trimble : « Working with small geometry » (problématique tolérance 0,001″)

---

## Session du 2026-10-09 — Placement à la souris : bouton dédié

### Dialogue : case « Place with mouse » remplacée par un bouton (dialog.rb)

- Suppression de la case à cocher `place_with_mouse` (HTML, restauration dans `initForm`, `read_defaults`, `save_defaults`).
- Barre de boutons : **Close · Place with mouse · Generate**.
  - `Generate` → `doGenerate(false)` : pièces à l'origine, sélectionnées + zoom.
  - `Place with mouse` → `doGenerate(true)` : activation de `PlaceTool` (boîte orange suivant la souris).
- Les deux boutons sont désactivés pendant la génération ; `onGenerateDone()` les restaure.
- Texte d'aide `place_with_mouse` mis à jour (rattaché au bouton via son id).
- `handle_generate` (Ruby) inchangé : lit toujours `params['place_with_mouse']`.

### Placement à la souris (session précédente interrompue, non journalisée)

- Nouveau fichier `place_tool.rb` (`PlaceTool`), chargé par `main.rb`.

### Ctrl+Z : une génération = une seule étape d'annulation (geometry.rb)

- L'approche précédente (opérations transparentes chaînées via `start_op`) ne fonctionnait pas : opérations imbriquées dans « Thread Generator » et `abort_operation` sur des opérations transparentes.
- Nouvelle approche : **une seule opération** `Thread Generator` englobe toute la génération (pièces, booléens, chanfreins, déplacement de l'écrou). Plus aucun `start_operation`/`commit_operation`/`abort_operation` dans les helpers (`generate_ecrou`, `generate_taraud`, `apply_chamfer_*`).
- Échec d'un booléen : l'outil est effacé explicitement (au lieu de `abort_operation`).
- Exceptions pendant les chanfreins désormais aussi capturées (abort de toute la génération).
- Taraud : si la 1re union réussit mais pas la 2e, le groupe fusionné sert de groupe « Thread » du repli ; `solid_union` n'efface plus le cylindre quand aucun outil booléen n'est disponible.
- Seul le clic de `PlaceTool` reste une opération transparente chaînée à la génération.

### Placement : Esc = annulation complète (place_tool.rb, dialog.rb)

- Esc (modèle ou dialogue), clic droit ou changement d'outil pendant le placement : les pièces générées sont **supprimées** (`Sketchup.undo` de l'opération unique de génération, différé via `UI.start_timer(0)`, seulement si les groupes existent encore — évite un double undo si l'utilisateur a fait Ctrl+Z pendant le placement).
- `leave_at_origin` remplacé par `cancel_generation`, appelé depuis `deactivate` (point unique pour toutes les annulations).
- Textes mis à jour : barre d'état, message orange du dialogue, aide du bouton « Place with mouse ».

### Dialogue fermé au clic sur Generate / Place with mouse (dialog.rb)

- `handle_generate` ferme le dialogue puis lance `run_generate` via `UI.start_timer(0.1, false)` (timer stoppé dès son déclenchement — contournement du bug de répétition avec messagebox).
- Échec (exception, aucune pièce, erreur JSON/décodage) : le dialogue est rouvert (`show`) avec les paramètres sauvegardés.
- Supprimé (devenu inutile) : état « Generating… » (`onGenerateDone`), message de placement dans le dialogue (`onPlacing`, `onPlaced`, `placing`), Esc dans le dialogue et callback/méthode `cancel_place`, CSS `.err.info` et `.primary[disabled]`.
- Aide : texte ajouté pour le bouton Generate, texte de Place with mouse mis à jour.

### Curseur d'attente pendant la génération (dialog.rb)

- Le dialogue étant fermé, le cercle bleu (curseur occupé) n'apparaissait plus.
- Ajout de `show_wait_cursor` (appelé au début de `run_generate`) : Windows uniquement, `SetCursor(LoadCursorW(0, IDC_WAIT))` via `Fiddle` (stdlib Ruby). SketchUp étant bloqué, le curseur reste jusqu'à la fin puis est restauré par SketchUp. Protégé par `rescue` (no-op sur Mac ou en cas d'erreur).

### Petite fenêtre « Generating… » pendant le calcul (dialog.rb)

- Nouvelle méthode `with_busy_window` + constante `BUSY_HTML` : HtmlDialog `STYLE_UTILITY` 300×100, centrée, texte statique.
- Le focus est rendu immédiatement à SketchUp (`Sketchup.focus`, SU 2017+), et de nouveau après fermeture.
- La génération démarre sur le signal JS `ready` (page dessinée) + 50 ms ; filet de sécurité : démarrage forcé après 1 s ; drapeau `started` contre un double lancement.
- Fenêtre fermée dans un `ensure` (aussi en cas d'erreur). Sans HtmlDialog (SU < 2017) : ancien comportement (timer 0,1 s).
- `handle_generate` utilise `with_busy_window` à la place du timer direct.

### Fichiers modifiés
- `vis_filets_generator/dialog.rb`
- `vis_filets_generator/geometry.rb`
- `vis_filets_generator/place_tool.rb` (nouveau)
- `vis_filets_generator/main.rb`
- `FSD.md`

---

## Session du 2026-10-09 (suite) — Placement perpendiculaire à la face survolée

### place_tool.rb
- Repère de placement calculé à chaque mouvement : Z = normale de la face survolée (`InputPoint#face`, normale transformée par `InputPoint#transformation` pour les faces dans des groupes/composants), X = axe rouge projeté sur la face (Y si normale ∥ X). Hors face : axes du modèle (comportement précédent).
- Une boîte orange par pièce (au lieu d'une boîte globale).
- Taraud (groupes dont le nom commence par « Tap ») enfoncé de sa longueur filetée sur une face ; tige et écrou posés sur la face.
- Nouveau paramètre `tap_depth` du constructeur ; clic : transformation propre à chaque pièce, toujours dans l'opération transparente (un seul Ctrl+Z).

### dialog.rb
- `run_generate` passe `length_taraud × unit_factor` à `PlaceTool` ; aide du bouton Place with mouse mise à jour.

### geometry.rb
- `unit_factor` rendu public (retiré de `private_class_method`).

### Fichiers modifiés
- `vis_filets_generator/place_tool.rb`
- `vis_filets_generator/dialog.rb`
- `vis_filets_generator/geometry.rb`
- `FSD.md`

---

## Session du 2026-10-09 — Livraison v1.10.0

- Version `1.9.2` → `1.10.0` (`vis_filets_generator.rb`, `FSD.md`).
- `README.md` (EN + FR) : section « Generate / Place with mouse », `place_tool.rb` dans la structure, nom du `.rbz`.
- `MANUEL.md` (EN + FR) : version 1.10.0, chemin `.rbz`, schéma des boutons, section Générer réécrite (placement, orientation sur face, annulation, Ctrl+Z unique), procédure taraud avec Place with mouse.
- `.rbz` reconstruit : `build/vis_filets_generator.rbz`.

### Fichiers modifiés
- `vis_filets_generator.rb`
- `FSD.md`
- `README.md`
- `MANUEL.md`
- `build/vis_filets_generator.rbz`

### Release GitHub et nettoyage des .rbz (2026-10-09)

- `build/` : conservés uniquement les `.rbz` publiés — `v1.9.2` (version publiée sur SketchUcation, identique au `.rbz` de la release du 2026-05-05) et `v1.10.0` (nouvelle copie versionnée). Supprimés : `v1.9.0` et `v1.9.1` (builds intermédiaires jamais publiés, non compatibles SketchUp 2017).
- Release GitHub **v1.10.0** créée (tag `v1.10.0`, asset `vis_filets_generator_v1.10.0.rbz`, notes EN + FR) : https://github.com/john3volts3/sketchup-filets-generator/releases/tag/v1.10.0

- `.gitignore` : ajout de `pictures-Sketchucation-github/` (vidéos de démo, dont un fichier de 113 Mo > limite GitHub de 100 Mo).
- `.gitignore` : ajout de `TEST_LOG.md` (résultats de tests locaux).
- `tools/preview_dialog.rb` : ajouté au dépôt (aperçu du dialogue dans un navigateur, sans SketchUp) ; retrait de l'appel à `onGenerateDone` supprimé du dialogue.
- `for-sketchucation/V1-10.txt` : ajouté au dépôt (texte de mise à jour SketchUcation v1.10.0, EN + FR).

## Session du 2026-10-10

- `for-sketchucation/V1-10.txt` : suppression du bloc « AMÉLIORÉ » tronqué en double (erreur de copier-coller) dans les notes FR.

---

## Session du 2026-10-29 — Aperçu de placement cylindrique

Demande : remplacer la boîte orange de « Place with mouse » par un cylindre (pièces rondes), avec l'axe en pointillés.

### place_tool.rb
- Les 8 coins de bounding box (`@corners`, `BOX_EDGES`, `boxes_points`) sont remplacés par un cylindre englobant par pièce (`@cylinders`, `bounding_cylinder`) : centres bas/haut de la boîte, rayon = plus grande demi-largeur de la boîte (écrou : cercle passant par les sommets de l'hexagone ; carré du taraud inscrit dans son corps).
- `draw` : cercles bas et haut (`GL_LINE_LOOP`, 24 segments, `SEGMENTS`), 2 lignes de contour tangentes aux rayons de vue (`silhouette_lines`, recalculées selon la caméra, perspective ou parallèle ; aucune si l'œil est dans le cylindre), axe en pointillés (`line_stipple '-'`) dépassant de r/2 à chaque bout (`axis_line`).
- `getExtents` inclut les cercles et l'axe.
- Inchangés : repère de placement, enfoncement du taraud, clic, annulation.

### dialog.rb
- Aide du bouton Place with mouse : « orange box » → « orange cylinder ».

### Documentation
- `FSD.md`, `README.md` (EN + FR), `MANUEL.md` (EN + FR) : boîte orange → cylindre orange avec axe en pointillés.

### Fichiers modifiés
- `vis_filets_generator/place_tool.rb`
- `vis_filets_generator/dialog.rb`
- `FSD.md`
- `README.md`
- `MANUEL.md`
- `JOURNAL.md`

### Livraison v1.10.1 (2026-10-29)
- Version `1.10.0` → `1.10.1` (`vis_filets_generator.rb`, `FSD.md`, `MANUEL.md` EN + FR).
- `PRD.md` créé : contexte, utilisateurs, objectifs, périmètre, exigences EF-01…EF-14 et NF-01…NF-06 avec statuts, critères d'acceptation, décisions, historique des livraisons v1.0.0 → v1.10.1.
- `.rbz` reconstruit : `build/vis_filets_generator.rbz` (sans `Thumbs.db`). Les copies versionnées de `build/` restent réservées aux versions publiées.

### Fichiers modifiés
- `vis_filets_generator.rb`
- `FSD.md`
- `MANUEL.md`
- `PRD.md` (nouveau)
- `build/vis_filets_generator.rbz`
- `JOURNAL.md`

### Publication v1.10.1 (2026-10-29)
- Release GitHub **v1.10.1** (tag sur `a607a36`, asset `vis_filets_generator_v1.10.1.rbz`, notes EN + FR avec la nouvelle vidéo) : https://github.com/john3volts3/sketchup-filets-generator/releases/tag/v1.10.1
- `build/vis_filets_generator_v1.10.1.rbz` : copie versionnée de la version publiée.
- SketchUcation (plugin `thread_generator_dro`, de la v1.9.2 à la v1.10.1) : version, lien YouTube, notes de version (v1.10.1 ajoutée au-dessus de la v1.9.2), Overview / Start / Documentation (Place with mouse, `.rbz` v1.10.1), RBZ remplacé, image d'article `Screenshot.png` remplacée par `demo-2.png` réduite à 690 px de large (limite du site). Plugin **en attente de validation par les modérateurs** (dépublié automatiquement par le remplacement du RBZ).
- Nouvelle vidéo de démonstration https://youtu.be/W_STZOZcUOQ : `README.md` (EN + FR), `MANUEL.md` (EN + FR), `for-sketchucation/V1-10.txt`.
- `for-sketchucation/V1-10.txt` : texte de mise à jour SketchUcation passé en v1.10.1 (cylindre orange avec axe en pointillés, nouvelle vidéo).
- `PRD.md` : contraintes de diffusion SketchUcation, question ouverte et historique mis à jour.

### Fichiers modifiés
- `for-sketchucation/V1-10.txt`
- `build/vis_filets_generator_v1.10.1.rbz` (nouveau)
- `README.md`
- `MANUEL.md`
- `PRD.md`
- `JOURNAL.md`

### .gitignore (2026-10-29)
- Ajout de `for-sketchucation/*.mp4`, `for-sketchucation/*.png`, `for-sketchucation/*.skp` : médias de démonstration SketchUcation (`Demo-2.mp4` de 142 Mo > limite GitHub de 100 Mo). `for-sketchucation/V1-10.txt` reste suivi.

### Fichiers modifiés
- `.gitignore`
- `JOURNAL.md`

## Session du 2026-12-18 — Licence MIT

Demande : publier le code sous licence MIT (le dépôt public n'avait aucune licence, donc « tous droits réservés » par défaut).

- `LICENSE` (nouveau) : texte MIT, `Copyright (c) 2026 john3volts3` (même texte que Circle Master).
- `README.md` : section « License » (partie anglaise) et « Licence » (partie française), avec lien vers `LICENSE`.
- `PRD.md` : contrainte « Licence : MIT » et décision du 2026-12-18.
- Code du plugin non modifié : `extension.copyright` reste `'2026'` ; le `.rbz` publié (v1.10.1) ne contient pas encore `LICENSE`, à ajouter à la prochaine version.

### Fichiers modifiés
- `LICENSE` (nouveau)
- `README.md`
- `PRD.md`
- `JOURNAL.md`
