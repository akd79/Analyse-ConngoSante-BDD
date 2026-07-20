# Report Spec — CongoSantePlus, Rapport Direction

## Report identity
- Report name: CongoSante_bdd (rapport existant, pages à construire)
- Semantic model: CongoSante_bdd.SemanticModel (local PBIP, TMDL)
- Audience: Direction générale / exécutifs de CongoSantePlus (réseau de santé privé, RDC)
- Primary purpose: Piloter la performance globale du réseau (finance, activité clinique, pharmacie, RH, impact social, objectifs) pour la prise de décision
- Delivery target: PBIP local uniquement (pas de connecteur Fabric/Power BI Service disponible dans cet environnement)

## User decisions and constraints
- Scope: 7 pages, vue 360° équilibrée (aucun domaine dominant)
- Page count: 7 (Vue d'ensemble, Finance, Clinique & Patients, Pharmacie, RH, Programmes/Campagnes/Évacuations, Objectifs & Performance)
- Interactivity: filtres globaux synchronisés (Année, Structure) + filtres spécifiques par page où utile
- Design direction: palette santé professionnelle par défaut (tonalité "Clinical Calm")
- Publishing: aucune (local uniquement)
- Tooling: édition directe des fichiers TMDL/PBIR (pas de MCP `powerbi-modeling-mcp` ni Power BI Desktop piloté disponibles dans cette session)
- Model edit permissions: complètes (modèle déjà corrigé — dates, table Calendrier, mesures DAX)
- Accessibility: WCAG AA (contraste texte/fond), rouge réservé aux alertes réelles
- Data caveats: période 2021-2025, USD, 11-12 structures sanitaires RDC; `Objectifs_Sanitaires` est polymorphe (Structure ou Personnel) résolu via colonne calculée `Nom_Cible`

## Narrative
- Core story: Le réseau CongoSantePlus est en croissance continue (recettes multipliées par ~3 entre 2021 et 2025) avec une marge nette stable autour de 33%, mais des points de vigilance existent sur les ruptures de stock, les retards de livraison fournisseurs et l'atteinte des objectifs individuels/structures.
- Audience promise: En un coup d'œil, la direction voit si le réseau est sur la bonne trajectoire financière et opérationnelle, et où concentrer l'attention (structure, fournisseur, programme).
- Key questions answered: Sommes-nous rentables et en croissance ? Où sont les risques opérationnels (stock, livraisons, absentéisme au suivi patient) ? Nos investissements sociaux (programmes, campagnes) sont-ils rentables ? Qui atteint ses objectifs ?

## Design identity (from `powerbi-report-design` Step 1)
- Tone: Clinical Calm (catalogue santé) — canvas bleu-blanc frais `#F0F9FF`, accents teal `#0D9488` + sage `#84CC16`, rouge strictement réservé aux alertes réelles
- Signature: Cartes KPI compactes (valeur + contexte) à coins arrondis 8px, bordure hairline `#E5E7EB`, typographie humaniste sans-serif (Segoe UI) ; jamais de rouge hors alertes
- Brownfield delta: n/a (page vierge → greenfield)

## Page plan (archetypes from `powerbi-report-design` Step 3)

1. **Vue d'ensemble Direction**
   - Archetype: Executive Summary
   - Layout variant: B (KPI-Strip) — 6 KPIs de poids comparable, pas de métrique hero unique
   - Purpose: Statut global du réseau en 10 secondes
   - Visuals: 6 cartes KPI, tendance mensuelle des recettes (ligne), carte géographique des structures, 3 cartes d'alerte (ruptures stock, retards livraison, objectifs non atteints)
   - Fields/measures: Consultations[Recettes Totales USD/Marge Nette %/Nombre de Consultations], Patients[Nombre de Patients], Structures_Sanitaires[Nombre de Structures Actives], Stocks_Pharmacie[Valeur Stock Totale USD/Nombre Lignes en Rupture], Achats_Médicaments[Nombre Livraisons en Retard], Objectifs_Sanitaires[Nombre Objectifs Non Atteints (nouvelle mesure)]
   - Slicers/interactions: Année (Calendrier), Structure (Structures_Sanitaires) — synchronisés sur toutes les pages

2. **Finance & Rentabilité**
   - Archetype: Analytical Canvas
   - Layout variant: B (Inline-Slicers) — 2 filtres globaux seulement, contenu plein écran
   - Purpose: Comprendre la formation de la marge et le recouvrement
   - Visuals: tendance recettes AC vs PY, recettes par structure, recettes par mode de paiement, taux de recouvrement par structure, table détail paiements
   - Fields/measures: Consultations[Recettes Totales USD/Recettes Totales USD PY/Évolution Recettes %/Marge Nette %/Excédent Total USD/Facture Moyenne USD], Paiements[Taux de Recouvrement %/Montant Total Payé-Dû USD/Nombre Paiements en Attente]
   - Slicers/interactions: Année, Structure (globaux)

3. **Activité Clinique & Patients**
   - Archetype: Analytical Canvas
   - Layout variant: B (Inline-Slicers)
   - Purpose: Comprendre les volumes d'activité et la composition de la patientèle
   - Visuals: consultations par mois et type (colonnes empilées), top diagnostics, répartition patients par segment, répartition par tranche d'âge, table KPIs patients par segment de suivi
   - Fields/measures: Consultations[Nombre de Consultations/Taux Annulation %], Patients[Nombre de Patients/Nombre Patients Chroniques/Score Observance Moyen/Valeur Vie Patient Moyenne USD]
   - Slicers/interactions: Année, Structure (globaux)

4. **Pharmacie & Approvisionnement**
   - Archetype: Analytical Canvas
   - Layout variant: B (Inline-Slicers)
   - Purpose: Surveiller stock, ruptures et performance fournisseurs
   - Visuals: valeur de stock par classe thérapeutique, top médicaments par rotation, achats par fournisseur, retours par motif, table performance fournisseurs
   - Fields/measures: Stocks_Pharmacie[Valeur Stock Totale USD/Taux de Rupture %/Nombre Lignes en Rupture], Achats_Médicaments[Montant Total Achats USD/Taux Livraison en Retard %/Retard Moyen Jours], Retours_Médicaments[Taux Retour Médicaments %/Quantité Totale Retournée]
   - Slicers/interactions: Année, Structure (globaux)

5. **RH & Personnel**
   - Archetype: Executive Summary
   - Layout variant: B (KPI-Strip, page plus légère)
   - Purpose: Vue d'ensemble des effectifs et de la masse salariale
   - Visuals: 3 cartes KPI, répartition par poste, répartition par structure, table détail personnel
   - Fields/measures: Personnel_Médical[Effectif Total/Effectif Actif/Masse Salariale Mensuelle USD]
   - Slicers/interactions: Année (embauche, optionnel), Structure (globaux)

6. **Programmes Sociaux, Campagnes & Évacuations**
   - Archetype: Analytical Canvas
   - Layout variant: B (Inline-Slicers), page dense multi-domaines
   - Purpose: Évaluer l'impact social et logistique des actions non cliniques
   - Visuals: 6 cartes KPI (2 par sous-domaine), impact campagnes par canal (barres groupées), programmes par type, évacuations par ville de destination, délai/satisfaction évacuations par mode
   - Fields/measures: Programmes_Gratuité[Nombre Programmes Actifs/Taux Subvention Moyen %], Campagnes_Sensibilisation[Budget Total/ROI Global/Personnes Touchées/Nouveaux Patients Enrôlés/Taux Adhésion Moyen %], Évacuations_Sanitaires[Nombre Évacuations/Délai Moyen Trajet Jours/Taux de Retard Évacuation %/Satisfaction Moyenne]
   - Slicers/interactions: Année, Structure (globaux)

7. **Objectifs & Performance des Structures**
   - Archetype: Comparative Benchmark
   - Layout variant: A (Side-by-Side)
   - Purpose: Qui atteint ses objectifs, et de combien ?
   - Visuals: 5 cartes KPI, écart Objectif/Réalisé par structure (barres classées), table classement personnel par taux de réalisation
   - Fields/measures: Objectifs_Sanitaires[Objectif Montant Total USD/Réalisé Montant Total USD/Taux de Réalisation %/Taux Atteinte Objectifs %/Primes Totales USD/Écart Objectif USD (nouvelle mesure)/Nom_Cible]
   - Slicers/interactions: Année, Structure (globaux)

## Design system summary
- Theme name + base palette: "CongoSantePlus Clinical Calm" — surface `#F0F9FF`, texte `#0F172A`, accent primaire teal `#0D9488`, accent secondaire sage `#84CC16`, alerte `#DC2626` (usage strictement réservé)
- Color semantics: Finance = teal, Activité clinique/Patients = sage, Pharmacie/Stock = bleu ciel `#0284C7`, RH = ardoise `#475569`, Programmes/Campagnes = violet `#7C3AED`, Évacuations = ambre `#D97706`, Alertes = rouge `#DC2626`, Comparaisons (Objectifs) = palette divergente teal/rouge centrée sur zéro
- Typography pairing: Segoe UI Semibold (titres 20-28pt) + Segoe UI Regular (corps 10-11pt), chiffres tabulaires sur toutes les cartes/tables
- Layout pattern: grille 12x12, marge 32px, gutter 24px, snap 8px, canvas 1920x1080 sur toutes les pages
- Accessibility commitments: contraste WCAG AA sur toutes les paires texte/fond, alt text sur chaque visuel, rouge jamais utilisé hors alerte réelle, chiffres tabulaires pour l'alignement

## Model requirements
- Existing measures: voir modèle sémantique (mesures Finance/Activité/Patients/Pharmacie/RH/Programmes/Campagnes/Évacuations/Objectifs déjà créées dans les tables TMDL)
- New measures:
  - `Objectifs_Sanitaires[Nombre Objectifs Non Atteints]` = `COUNTROWS(Objectifs_Sanitaires) - [Nombre Objectifs Atteints]`
  - `Objectifs_Sanitaires[Écart Objectif USD]` = `[Réalisé Montant Total USD] - [Objectif Montant Total USD]`
- New calculated columns: aucune (colonne `Nom_Cible` déjà créée)
- Relationship/sort requirements: `Calendrier[Mois]`/`NuméroMois`, `Calendrier[Trimestre]`/`NuméroTrimestre`, `Calendrier[Année_Mois]`/`AnnéeMoisNum` déjà configurés avec `sortByColumn`

## Canonical design contract

```yaml
Design Brief:
  generated_by: powerbi-report-design
  contract_version: 1
  mode: greenfield
  design_identity:
    tone: "Clinical Calm"
    signature: "Cartes KPI compactes (valeur + contexte), coins 8px, accent teal/sage, rouge réservé aux alertes réelles"
  archetype: mixed (Executive Summary / Analytical Canvas / Comparative Benchmark per page)
  color_map:
    - measure: Consultations[Recettes Totales USD]
      color: "#0D9488"
      tint: "#CCFBF1"
    - measure: Consultations[Marge Nette %]
      color: "#0F766E"
      tint: "#CCFBF1"
    - measure: Consultations[Nombre de Consultations]
      color: "#84CC16"
      tint: "#ECFCCB"
    - measure: Patients[Nombre de Patients]
      color: "#65A30D"
      tint: "#ECFCCB"
    - measure: Stocks_Pharmacie[Valeur Stock Totale USD]
      color: "#0284C7"
      tint: "#E0F2FE"
    - measure: Stocks_Pharmacie[Nombre Lignes en Rupture]
      color: "#DC2626"
      tint: "#FEE2E2"
    - measure: Achats_Médicaments[Nombre Livraisons en Retard]
      color: "#DC2626"
      tint: "#FEE2E2"
    - measure: Achats_Médicaments[Montant Total Achats USD]
      color: "#0284C7"
      tint: "#E0F2FE"
    - measure: Personnel_Médical[Masse Salariale Mensuelle USD]
      color: "#475569"
      tint: "#E2E8F0"
    - measure: Campagnes_Sensibilisation[ROI Global Campagnes %]
      color: "#7C3AED"
      tint: "#EDE9FE"
    - measure: Campagnes_Sensibilisation[Budget Total Campagnes USD]
      color: "#7C3AED"
      tint: "#EDE9FE"
    - measure: Évacuations_Sanitaires[Délai Moyen Trajet Jours]
      color: "#D97706"
      tint: "#FEF3C7"
    - measure: Objectifs_Sanitaires[Écart Objectif USD]
      color: "#0D9488"
      tint: "#CCFBF1"
  pages:
    - name: "Vue d'ensemble Direction"
      role: landing
      archetype: Executive
      layout_variant: B
      variant_rationale: "6 KPIs de poids comparable (finance, activité, patients, structures, stock, RH) sans métrique hero unique dominante."
      page_background: "#F0F9FF"
      layout_summary: "Titre + filtres, bande de 6 cartes KPI, tendance recettes + carte géo des structures, bande de 3 alertes, pied de page."
      layout_contract:
        canvas: { width: 1920, height: 1080, margin: 32, gutter: 24, snap: 8 }
        grid:
          columns: 12
          rows: 12
          regions:
            header:  [1, 1, 9, 2]
            filters: [9, 1, 13, 2]
            kpis:    [1, 2, 13, 4]
            trend:   [1, 4, 7, 8]
            map:     [7, 4, 13, 8]
            alerts:  [1, 8, 13, 10]
            footer:  [1, 10, 13, 11]
        placements:
          - id: page_title
            region: header
            kind: textbox
            text: "Croissance soutenue des recettes (+16 % en 2025), marge nette stable à ~33 %"
            purpose: "Énoncer la thèse de la page avant tout graphique."
          - id: year_slicer
            region: filters
            kind: slicer
            field_bindings: Calendrier[Année]
            slicer_type: dropdown
            slot: 1
            of: 2
          - id: structure_slicer
            region: filters
            kind: slicer
            field_bindings: Structures_Sanitaires[Nom_Structure]
            slicer_type: dropdown
            slot: 2
            of: 2
          - id: kpi_recettes
            region: kpis
            kind: cardVisual
            purpose: "Quelles sont les recettes totales réalisées ?"
            field_bindings: Consultations[Recettes Totales USD]
            color_strategy: measure_match
            slot: 1
            of: 6
          - id: kpi_marge
            region: kpis
            kind: cardVisual
            purpose: "Quelle est la marge nette réalisée ?"
            field_bindings: Consultations[Marge Nette %]
            color_strategy: measure_match
            slot: 2
            of: 6
          - id: kpi_consultations
            region: kpis
            kind: cardVisual
            purpose: "Quel est le volume total de consultations ?"
            field_bindings: Consultations[Nombre de Consultations]
            color_strategy: measure_match
            slot: 3
            of: 6
          - id: kpi_patients
            region: kpis
            kind: cardVisual
            purpose: "Combien de patients sont suivis ?"
            field_bindings: Patients[Nombre de Patients]
            color_strategy: measure_match
            slot: 4
            of: 6
          - id: kpi_structures
            region: kpis
            kind: cardVisual
            purpose: "Combien de structures sont actives ?"
            field_bindings: Structures_Sanitaires[Nombre de Structures Actives]
            color_strategy: measure_match
            slot: 5
            of: 6
          - id: kpi_stock
            region: kpis
            kind: cardVisual
            purpose: "Quelle est la valeur du stock pharmaceutique détenu ?"
            field_bindings: Stocks_Pharmacie[Valeur Stock Totale USD]
            color_strategy: measure_match
            slot: 6
            of: 6
          - id: revenue_trend
            region: trend
            kind: lineChart
            purpose: "Comment les recettes évoluent-elles mois après mois ?"
            field_bindings: { Category: Calendrier[Année_Mois], Y: Consultations[Recettes Totales USD] }
            color_strategy: measure_match
          - id: structures_map
            region: map
            kind: azureMap
            purpose: "Où sont situées les structures et quelle est leur contribution aux recettes ?"
            field_bindings: { Location: Structures_Sanitaires[Ville], Size: Consultations[Recettes Totales USD] }
            color_strategy: measure_match
          - id: alert_rupture
            region: alerts
            kind: cardVisual
            purpose: "Combien de références sont actuellement en rupture de stock ?"
            field_bindings: Stocks_Pharmacie[Nombre Lignes en Rupture]
            color_strategy: semantic
            insight_basis: "Seuil d'alerte : toute valeur > 0 signale un risque de rupture de service."
            slot: 1
            of: 3
          - id: alert_retard_livraison
            region: alerts
            kind: cardVisual
            purpose: "Combien de livraisons fournisseurs sont en retard ?"
            field_bindings: Achats_Médicaments[Nombre Livraisons en Retard]
            color_strategy: semantic
            insight_basis: "Seuil d'alerte : livraisons en retard fragilisant la continuité de stock."
            slot: 2
            of: 3
          - id: alert_objectifs
            region: alerts
            kind: cardVisual
            purpose: "Combien d'objectifs (structures/personnel) ne sont pas atteints ?"
            field_bindings: Objectifs_Sanitaires[Nombre Objectifs Non Atteints]
            color_strategy: semantic
            insight_basis: "Seuil d'alerte : objectifs non atteints nécessitant une action managériale."
            slot: 3
            of: 3
          - id: footer_source
            region: footer
            kind: textbox
            text: "Source : CongoSantePlus — Données 2021-2025 · Devise USD"
        space_audit:
          content_cell_count: 132
          placed_cell_count: 132
          empty_cell_pct: 0
          unplaced_regions: []
          largest_region: { name: trend, pct_of_content: 27 }
          balance_rationale: "KPI strip, tendance et carte de poids égal (27% chacun), bande d'alertes dédiée : aucune zone ne domine, conforme à l'archétype KPI-Strip sans hero unique."
      interaction_pattern:
        drill_targets: []
        cross_filter_rules: "Filter (par défaut) entre tous les visuels de la page"
      accessibility:
        alt_text_strategy: "headline+trend"
        contrast_notes: "Cartes d'alerte : rouge #DC2626 sur fond blanc, ratio > 4.5:1 vérifié."
      theme:
        base: "assets/base.json adapté à la tonalité Clinical Calm"
        user_overrides: "Aucun branding client fourni — palette par défaut appliquée."

    - name: "Finance & Rentabilité"
      role: detail
      archetype: Analytical
      layout_variant: B
      variant_rationale: "Seulement 2 filtres (Année, Structure) déjà globaux — le contenu doit utiliser toute la largeur plutôt qu'un rail de filtres sous-rempli."
      page_background: "#F0F9FF"
      layout_summary: "Tendance recettes AC vs PY en hero, 3 ventilations (structure/mode paiement/recouvrement), table détail paiements."
      layout_contract:
        canvas: { width: 1920, height: 1080, margin: 32, gutter: 24, snap: 8 }
        grid:
          columns: 12
          rows: 12
          regions:
            header: [1, 1, 9, 2]
            filters: [9, 1, 13, 2]
            hero:    [1, 2, 13, 6]
            supp1:   [1, 6, 5, 9]
            supp2:   [5, 6, 9, 9]
            supp3:   [9, 6, 13, 9]
            detail:  [1, 9, 13, 12]
        placements:
          - id: page_title
            region: header
            kind: textbox
            text: "La marge nette se maintient à ~33 % malgré la forte croissance des recettes"
          - id: year_slicer
            region: filters
            kind: slicer
            field_bindings: Calendrier[Année]
            slicer_type: dropdown
            slot: 1
            of: 2
          - id: structure_slicer
            region: filters
            kind: slicer
            field_bindings: Structures_Sanitaires[Nom_Structure]
            slicer_type: dropdown
            slot: 2
            of: 2
          - id: revenue_ac_vs_py
            region: hero
            kind: lineChart
            purpose: "Comment les recettes de l'année en cours se comparent-elles à l'année précédente, mois par mois ?"
            field_bindings: { Category: Calendrier[Année_Mois], Y: [Consultations[Recettes Totales USD], Consultations[Recettes Totales USD PY]] }
            color_strategy: measure_match
          - id: recettes_par_structure
            region: supp1
            kind: barChart
            purpose: "Quelles structures génèrent le plus de recettes ?"
            field_bindings: { Category: Structures_Sanitaires[Nom_Structure], Y: Consultations[Recettes Totales USD] }
            sort_policy: value_desc
            color_strategy: gradient
          - id: recettes_par_mode_paiement
            region: supp2
            kind: barChart
            purpose: "Quels modes de paiement dominent le chiffre d'affaires ?"
            field_bindings: { Category: Consultations[Mode_Paiement], Y: Consultations[Recettes Totales USD] }
            sort_policy: value_desc
            color_strategy: gradient
          - id: recouvrement_par_structure
            region: supp3
            kind: barChart
            purpose: "Quelles structures recouvrent le moins bien les paiements dus ?"
            field_bindings: { Category: Structures_Sanitaires[Nom_Structure], Y: Paiements[Taux de Recouvrement %] }
            sort_policy: value_asc
            color_strategy: semantic
          - id: paiements_detail
            region: detail
            kind: tableEx
            purpose: "Quelles structures nécessitent un suivi de recouvrement rapproché ?"
            field_bindings: [Structures_Sanitaires[Nom_Structure], Paiements[Montant Total Dû USD], Paiements[Montant Total Payé USD], Paiements[Taux de Recouvrement %], Paiements[Nombre Paiements en Attente]]
        space_audit:
          content_cell_count: 132
          placed_cell_count: 132
          empty_cell_pct: 0
          unplaced_regions: []
          largest_region: { name: hero, pct_of_content: 36 }
          balance_rationale: "Hero de tendance (36%) proportionné, 3 panneaux de ventilation égaux, table de détail en pied de page — aucune zone morte."
      interaction_pattern:
        drill_targets: []
        cross_filter_rules: "Filter par défaut"
      accessibility:
        alt_text_strategy: "chart+structure"
        contrast_notes: "Barres de recouvrement : rouge réservé aux structures sous le seuil de 80%."
      theme:
        base: "assets/base.json adapté"
        user_overrides: "Aucun"

    - name: "Activité Clinique & Patients"
      role: detail
      archetype: Analytical
      layout_variant: B
      variant_rationale: "2 filtres globaux seulement, contenu doit occuper toute la largeur pour la densité de segmentation patient."
      page_background: "#F0F9FF"
      layout_summary: "Consultations par mois/type en hero, diagnostics/segments/âge en support, table KPIs patients par segment de suivi."
      layout_contract:
        canvas: { width: 1920, height: 1080, margin: 32, gutter: 24, snap: 8 }
        grid:
          columns: 12
          rows: 12
          regions:
            header: [1, 1, 9, 2]
            filters: [9, 1, 13, 2]
            hero:    [1, 2, 13, 6]
            supp1:   [1, 6, 5, 9]
            supp2:   [5, 6, 9, 9]
            supp3:   [9, 6, 13, 9]
            detail:  [1, 9, 13, 12]
        placements:
          - id: page_title
            region: header
            kind: textbox
            text: "Les téléconsultations portent l'essentiel de la croissance d'activité"
          - id: year_slicer
            region: filters
            kind: slicer
            field_bindings: Calendrier[Année]
            slicer_type: dropdown
            slot: 1
            of: 2
          - id: structure_slicer
            region: filters
            kind: slicer
            field_bindings: Structures_Sanitaires[Nom_Structure]
            slicer_type: dropdown
            slot: 2
            of: 2
          - id: consultations_par_mois_type
            region: hero
            kind: columnChart
            purpose: "Comment le volume de consultations évolue-t-il par type au fil du temps ?"
            field_bindings: { Category: Calendrier[Année_Mois], Series: Consultations[Type_Consultation], Y: Consultations[Nombre de Consultations] }
            color_strategy: unique
          - id: top_diagnostics
            region: supp1
            kind: barChart
            purpose: "Quels sont les diagnostics les plus fréquents ?"
            field_bindings: { Category: Consultations[Diagnostic_Principal], Y: Consultations[Nombre de Consultations] }
            sort_policy: value_desc
            color_strategy: gradient
          - id: patients_par_segment
            region: supp2
            kind: barChart
            purpose: "Comment se répartit la patientèle par segment ?"
            field_bindings: { Category: Patients[Segment_Suivi], Y: Patients[Nombre de Patients] }
            sort_policy: value_desc
            color_strategy: unique
          - id: patients_par_tranche_age
            region: supp3
            kind: barChart
            purpose: "Comment se répartit la patientèle par tranche d'âge ?"
            field_bindings: { Category: Patients[Tranche_Age], Y: Patients[Nombre de Patients] }
            sort_policy: category_asc
            color_strategy: gradient
          - id: patients_kpi_table
            region: detail
            kind: tableEx
            purpose: "Quels segments de patients nécessitent le plus d'attention (observance, valeur, chronicité) ?"
            field_bindings: [Patients[Segment_Suivi], Patients[Nombre de Patients], Patients[Nombre Patients Chroniques], Patients[Score Observance Moyen], Patients[Valeur Vie Patient Moyenne USD]]
        space_audit:
          content_cell_count: 132
          placed_cell_count: 132
          empty_cell_pct: 0
          unplaced_regions: []
          largest_region: { name: hero, pct_of_content: 36 }
          balance_rationale: "Même équilibre que la page Finance : hero de tendance + 3 panneaux égaux + table de détail."
      interaction_pattern:
        drill_targets: []
        cross_filter_rules: "Filter par défaut"
      accessibility:
        alt_text_strategy: "chart+structure"
        contrast_notes: "Palette catégorielle à 3-4 teintes maximum sur le hero pour rester lisible."
      theme:
        base: "assets/base.json adapté"
        user_overrides: "Aucun"

    - name: "Pharmacie & Approvisionnement"
      role: detail
      archetype: Analytical
      layout_variant: B
      variant_rationale: "2 filtres globaux, contenu pleine largeur pour comparer classes thérapeutiques et fournisseurs."
      page_background: "#F0F9FF"
      layout_summary: "Valeur de stock par classe thérapeutique en hero, top médicaments/achats fournisseurs/retours en support, table performance fournisseurs."
      layout_contract:
        canvas: { width: 1920, height: 1080, margin: 32, gutter: 24, snap: 8 }
        grid:
          columns: 12
          rows: 12
          regions:
            header: [1, 1, 9, 2]
            filters: [9, 1, 13, 2]
            hero:    [1, 2, 13, 6]
            supp1:   [1, 6, 5, 9]
            supp2:   [5, 6, 9, 9]
            supp3:   [9, 6, 13, 9]
            detail:  [1, 9, 13, 12]
        placements:
          - id: page_title
            region: header
            kind: textbox
            text: "Le stock reste concentré sur quelques classes thérapeutiques à surveiller"
          - id: year_slicer
            region: filters
            kind: slicer
            field_bindings: Calendrier[Année]
            slicer_type: dropdown
            slot: 1
            of: 2
          - id: structure_slicer
            region: filters
            kind: slicer
            field_bindings: Structures_Sanitaires[Nom_Structure]
            slicer_type: dropdown
            slot: 2
            of: 2
          - id: stock_par_classe
            region: hero
            kind: barChart
            purpose: "Quelle est la valeur de stock détenue par classe thérapeutique ?"
            field_bindings: { Category: Médicaments[Classe_Thérapeutique], Y: Stocks_Pharmacie[Valeur Stock Totale USD] }
            sort_policy: value_desc
            color_strategy: gradient
          - id: top_medicaments_rotation
            region: supp1
            kind: tableEx
            purpose: "Quels médicaments ont la meilleure/pire rotation de stock ?"
            field_bindings: [Médicaments[Nom_Médicament], Médicaments[Rotation_Stock], Médicaments[Popularité]]
          - id: achats_par_fournisseur
            region: supp2
            kind: barChart
            purpose: "Quels fournisseurs concentrent le volume d'achats ?"
            field_bindings: { Category: Fournisseurs_Pharmaceutiques[Nom_Fournisseur], Y: Achats_Médicaments[Montant Total Achats USD] }
            sort_policy: value_desc
            color_strategy: gradient
          - id: retours_par_motif
            region: supp3
            kind: barChart
            purpose: "Quels sont les principaux motifs de retour de médicaments ?"
            field_bindings: { Category: Retours_Médicaments[Motif_Retour], Y: Retours_Médicaments[Quantité Totale Retournée] }
            sort_policy: value_desc
            color_strategy: gradient
          - id: fournisseurs_performance
            region: detail
            kind: tableEx
            purpose: "Quels fournisseurs présentent le plus de risques de retard ou de fiabilité ?"
            field_bindings: [Fournisseurs_Pharmaceutiques[Nom_Fournisseur], Achats_Médicaments[Montant Total Achats USD], Achats_Médicaments[Retard Moyen Jours], Achats_Médicaments[Taux Livraison en Retard %], Fournisseurs_Pharmaceutiques[Score_Fiabilité]]
        space_audit:
          content_cell_count: 132
          placed_cell_count: 132
          empty_cell_pct: 0
          unplaced_regions: []
          largest_region: { name: hero, pct_of_content: 36 }
          balance_rationale: "Structure identique aux pages Finance/Clinique pour cohérence de navigation ; hero proportionné, 3 panneaux égaux, détail fournisseurs en pied de page."
      interaction_pattern:
        drill_targets: []
        cross_filter_rules: "Filter par défaut"
      accessibility:
        alt_text_strategy: "chart+structure"
        contrast_notes: "Rouge réservé si un fournisseur dépasse un seuil de retard critique (non appliqué par défaut, à activer en mise en forme conditionnelle)."
      theme:
        base: "assets/base.json adapté"
        user_overrides: "Aucun"

    - name: "RH & Personnel"
      role: detail
      archetype: Executive
      layout_variant: B
      variant_rationale: "Seulement 3 KPIs de poids comparable (effectif total, actif, masse salariale) — page plus légère, pas de hero unique."
      page_background: "#F0F9FF"
      layout_summary: "3 cartes KPI, répartition par poste et par structure, table détail personnel."
      layout_contract:
        canvas: { width: 1920, height: 1080, margin: 32, gutter: 24, snap: 8 }
        grid:
          columns: 12
          rows: 12
          regions:
            header:     [1, 1, 9, 2]
            filters:    [9, 1, 13, 2]
            kpis:       [1, 2, 13, 4]
            breakdown1: [1, 4, 7, 8]
            breakdown2: [7, 4, 13, 8]
            detail:     [1, 8, 13, 12]
        placements:
          - id: page_title
            region: header
            kind: textbox
            text: "Effectif stable, personnel infirmier et gestion de stock en tête des effectifs"
          - id: year_slicer
            region: filters
            kind: slicer
            field_bindings: Calendrier[Année]
            slicer_type: dropdown
            slot: 1
            of: 2
          - id: structure_slicer
            region: filters
            kind: slicer
            field_bindings: Structures_Sanitaires[Nom_Structure]
            slicer_type: dropdown
            slot: 2
            of: 2
          - id: kpi_effectif_total
            region: kpis
            kind: cardVisual
            purpose: "Quel est l'effectif total du réseau ?"
            field_bindings: Personnel_Médical[Effectif Total]
            color_strategy: measure_match
            slot: 1
            of: 3
          - id: kpi_effectif_actif
            region: kpis
            kind: cardVisual
            purpose: "Quel est l'effectif actuellement en poste ?"
            field_bindings: Personnel_Médical[Effectif Actif]
            color_strategy: measure_match
            slot: 2
            of: 3
          - id: kpi_masse_salariale
            region: kpis
            kind: cardVisual
            purpose: "Quelle est la masse salariale mensuelle ?"
            field_bindings: Personnel_Médical[Masse Salariale Mensuelle USD]
            color_strategy: measure_match
            slot: 3
            of: 3
          - id: effectif_par_poste
            region: breakdown1
            kind: barChart
            purpose: "Comment l'effectif se répartit-il par poste ?"
            field_bindings: { Category: Personnel_Médical[Poste], Y: Personnel_Médical[Effectif Actif] }
            sort_policy: value_desc
            color_strategy: gradient
          - id: effectif_par_structure
            region: breakdown2
            kind: barChart
            purpose: "Comment l'effectif se répartit-il par structure ?"
            field_bindings: { Category: Structures_Sanitaires[Nom_Structure], Y: Personnel_Médical[Effectif Actif] }
            sort_policy: value_desc
            color_strategy: gradient
          - id: personnel_detail_table
            region: detail
            kind: tableEx
            purpose: "Quel est le détail du personnel par structure, poste et type de contrat ?"
            field_bindings: [Structures_Sanitaires[Nom_Structure], Personnel_Médical[Poste], Personnel_Médical[Type_Contrat], Personnel_Médical[Effectif Actif], Personnel_Médical[Masse Salariale Mensuelle USD]]
        space_audit:
          content_cell_count: 132
          placed_cell_count: 132
          empty_cell_pct: 0
          unplaced_regions: []
          largest_region: { name: detail, pct_of_content: 36 }
          balance_rationale: "KPI strip léger (3 cartes), deux panneaux de répartition égaux, table de détail substantielle en bas de page — cohérent avec une page RH secondaire mais complète."
      interaction_pattern:
        drill_targets: []
        cross_filter_rules: "Filter par défaut"
      accessibility:
        alt_text_strategy: "headline+trend"
        contrast_notes: "Aucune donnée sensible individuelle affichée (agrégats uniquement)."
      theme:
        base: "assets/base.json adapté"
        user_overrides: "Aucun"

    - name: "Programmes Sociaux, Campagnes & Évacuations"
      role: detail
      archetype: Analytical
      layout_variant: B
      variant_rationale: "2 filtres globaux ; page dense multi-domaines (3 sous-domaines) nécessitant toute la largeur plutôt qu'un rail de filtres."
      page_background: "#F0F9FF"
      layout_summary: "6 KPIs (2 par sous-domaine), impact des campagnes par canal en hero, programmes/évacuations en support."
      layout_contract:
        canvas: { width: 1920, height: 1080, margin: 32, gutter: 24, snap: 8 }
        grid:
          columns: 12
          rows: 12
          regions:
            header: [1, 1, 9, 2]
            filters: [9, 1, 13, 2]
            kpis:    [1, 2, 13, 4]
            hero:    [1, 4, 13, 8]
            supp1:   [1, 8, 5, 12]
            supp2:   [5, 8, 9, 12]
            supp3:   [9, 8, 13, 12]
        placements:
          - id: page_title
            region: header
            kind: textbox
            text: "Les campagnes digitales génèrent le meilleur retour sur investissement social"
          - id: year_slicer
            region: filters
            kind: slicer
            field_bindings: Calendrier[Année]
            slicer_type: dropdown
            slot: 1
            of: 2
          - id: structure_slicer
            region: filters
            kind: slicer
            field_bindings: Structures_Sanitaires[Nom_Structure]
            slicer_type: dropdown
            slot: 2
            of: 2
          - id: kpi_programmes_actifs
            region: kpis
            kind: cardVisual
            purpose: "Combien de programmes de gratuité sont actifs ?"
            field_bindings: Programmes_Gratuité[Nombre Programmes Actifs]
            color_strategy: measure_match
            slot: 1
            of: 6
          - id: kpi_taux_subvention
            region: kpis
            kind: cardVisual
            purpose: "Quel est le taux de subvention moyen accordé ?"
            field_bindings: Programmes_Gratuité[Taux Subvention Moyen %]
            color_strategy: measure_match
            slot: 2
            of: 6
          - id: kpi_budget_campagnes
            region: kpis
            kind: cardVisual
            purpose: "Quel budget est investi dans les campagnes de sensibilisation ?"
            field_bindings: Campagnes_Sensibilisation[Budget Total Campagnes USD]
            color_strategy: measure_match
            slot: 3
            of: 6
          - id: kpi_roi_campagnes
            region: kpis
            kind: cardVisual
            purpose: "Quel est le retour sur investissement des campagnes ?"
            field_bindings: Campagnes_Sensibilisation[ROI Global Campagnes %]
            color_strategy: measure_match
            slot: 4
            of: 6
          - id: kpi_evacuations
            region: kpis
            kind: cardVisual
            purpose: "Combien d'évacuations/références sanitaires ont eu lieu ?"
            field_bindings: Évacuations_Sanitaires[Nombre Évacuations]
            color_strategy: measure_match
            slot: 5
            of: 6
          - id: kpi_taux_retard_evac
            region: kpis
            kind: cardVisual
            purpose: "Quelle part des évacuations arrive en retard ?"
            field_bindings: Évacuations_Sanitaires[Taux de Retard Évacuation %]
            color_strategy: semantic
            slot: 6
            of: 6
          - id: impact_campagnes_par_canal
            region: hero
            kind: clusteredColumnChart
            purpose: "Quels canaux de sensibilisation touchent le plus de monde et convertissent le plus de nouveaux patients ?"
            field_bindings: { Category: Campagnes_Sensibilisation[Canal], Y: [Campagnes_Sensibilisation[Personnes Touchées Total], Campagnes_Sensibilisation[Nouveaux Patients Enrôlés Total]] }
            sort_policy: value_desc
            color_strategy: unique
          - id: programmes_par_type
            region: supp1
            kind: barChart
            purpose: "Quels types de programmes de gratuité sont les plus fréquents ?"
            field_bindings: { Category: Programmes_Gratuité[Type_Programme], Y: Programmes_Gratuité[Nombre de Programmes] }
            sort_policy: value_desc
            color_strategy: gradient
          - id: evacuations_par_destination
            region: supp2
            kind: barChart
            purpose: "Vers quelles villes les évacuations sont-elles le plus fréquentes ?"
            field_bindings: { Category: Évacuations_Sanitaires[Ville_Destination], Y: Évacuations_Sanitaires[Nombre Évacuations] }
            sort_policy: value_desc
            color_strategy: gradient
          - id: delai_satisfaction_evac
            region: supp3
            kind: lineAndClusteredColumnChart
            purpose: "Le délai de trajet affecte-t-il la satisfaction des patients évacués ?"
            field_bindings: { Category: Évacuations_Sanitaires[Mode_Évacuation], Column: Évacuations_Sanitaires[Délai Moyen Trajet Jours], Line: Évacuations_Sanitaires[Satisfaction Moyenne] }
            color_strategy: unique
        space_audit:
          content_cell_count: 132
          placed_cell_count: 132
          empty_cell_pct: 0
          unplaced_regions: []
          largest_region: { name: hero, pct_of_content: 36 }
          balance_rationale: "KPI strip couvre les 3 sous-domaines à parts égales (2 chacun), hero d'impact campagnes proportionné (36%), 3 panneaux de support égaux pour programmes/évacuations."
      interaction_pattern:
        drill_targets: []
        cross_filter_rules: "Filter par défaut"
      accessibility:
        alt_text_strategy: "comparison framing"
        contrast_notes: "Carte KPI taux de retard : rouge uniquement si le seuil de vigilance est dépassé."
      theme:
        base: "assets/base.json adapté"
        user_overrides: "Aucun"

    - name: "Objectifs & Performance des Structures"
      role: detail
      archetype: Comparative
      layout_variant: A
      variant_rationale: "Comparaison de l'objectif vs réalisé pour 11-12 structures (et jusqu'à ~100 membres du personnel) — ranking à many entities, IBCS partiel (Δ absolu + %) adapté à un public mixte direction/RH."
      page_background: "#F0F9FF"
      layout_summary: "5 cartes KPI, écart Objectif/Réalisé par structure classé, table de classement du personnel par taux de réalisation."
      layout_contract:
        canvas: { width: 1920, height: 1080, margin: 32, gutter: 24, snap: 8 }
        grid:
          columns: 12
          rows: 12
          regions:
            header:    [1, 1, 9, 2]
            filters:   [9, 1, 13, 2]
            kpis:      [1, 2, 13, 4]
            headline:  [1, 4, 13, 8]
            detail:    [1, 8, 13, 12]
        placements:
          - id: page_title
            region: header
            kind: textbox
            text: "La majorité des structures dépasse son objectif de recettes, quelques exceptions à corriger"
          - id: year_slicer
            region: filters
            kind: slicer
            field_bindings: Calendrier[Année]
            slicer_type: dropdown
            slot: 1
            of: 2
          - id: structure_slicer
            region: filters
            kind: slicer
            field_bindings: Structures_Sanitaires[Nom_Structure]
            slicer_type: dropdown
            slot: 2
            of: 2
          - id: kpi_objectif_total
            region: kpis
            kind: cardVisual
            purpose: "Quel est l'objectif total de recettes fixé ?"
            field_bindings: Objectifs_Sanitaires[Objectif Montant Total USD]
            color_strategy: measure_match
            slot: 1
            of: 5
          - id: kpi_realise_total
            region: kpis
            kind: cardVisual
            purpose: "Quel montant a été réellement réalisé ?"
            field_bindings: Objectifs_Sanitaires[Réalisé Montant Total USD]
            color_strategy: measure_match
            slot: 2
            of: 5
          - id: kpi_taux_realisation
            region: kpis
            kind: cardVisual
            purpose: "Quel est le taux de réalisation global ?"
            field_bindings: Objectifs_Sanitaires[Taux de Réalisation %]
            color_strategy: semantic
            slot: 3
            of: 5
          - id: kpi_taux_atteinte
            region: kpis
            kind: cardVisual
            purpose: "Quelle part des objectifs individuels est atteinte ?"
            field_bindings: Objectifs_Sanitaires[Taux Atteinte Objectifs %]
            color_strategy: semantic
            slot: 4
            of: 5
          - id: kpi_primes
            region: kpis
            kind: cardVisual
            purpose: "Quel est le montant total des primes de performance ?"
            field_bindings: Objectifs_Sanitaires[Primes Totales USD]
            color_strategy: measure_match
            slot: 5
            of: 5
          - id: ecart_par_structure
            region: headline
            kind: barChart
            purpose: "Quelles structures dépassent ou manquent leur objectif de recettes, et de combien ?"
            field_bindings: { Category: Objectifs_Sanitaires[Nom_Cible], Y: Objectifs_Sanitaires[Écart Objectif USD] }
            sort_policy: value_desc
            color_strategy: semantic
            comparison_basis: "Objectif de recettes fixé par structure (filtré Type_Cible = Structure)"
          - id: classement_personnel
            region: detail
            kind: tableEx
            purpose: "Quels membres du personnel dépassent ou manquent le plus leur objectif individuel ?"
            field_bindings: [Objectifs_Sanitaires[Nom_Cible], Objectifs_Sanitaires[Taux_Réalisation], Objectifs_Sanitaires[Prime_USD]]
            sort_policy: value_desc
            comparison_basis: "Filtré Type_Cible = Personnel, classé par Taux_Réalisation décroissant"
        space_audit:
          content_cell_count: 132
          placed_cell_count: 132
          empty_cell_pct: 0
          unplaced_regions: []
          largest_region: { name: headline, pct_of_content: 36 }
          balance_rationale: "KPI strip de contexte, graphique d'écart classé en hero proportionné (36%), table de classement personnel en pied de page pour le détail à forte cardinalité."
      interaction_pattern:
        drill_targets: []
        cross_filter_rules: "Filter par défaut"
      accessibility:
        alt_text_strategy: "comparison framing"
        contrast_notes: "Palette divergente teal (positif) / rouge (négatif) centrée sur zéro, jamais de rouge sur valeur positive."
      theme:
        base: "assets/base.json adapté"
        user_overrides: "Aucun"

  interaction_pattern:
    drill_targets: []
    cross_filter_rules: "Filter par défaut entre tous les visuels de chaque page ; slicers Année/Structure synchronisés (syncGroup) sur les 7 pages"
  accessibility:
    alt_text_strategy: "headline+trend / chart+structure selon la page"
    contrast_notes: "Palette Clinical Calm validée WCAG AA ; rouge #DC2626 réservé aux alertes réelles (ruptures, retards, objectifs non atteints)"
  theme:
    base: "assets/base.json adapté à la tonalité Clinical Calm (surface #F0F9FF, accents teal/sage)"
    user_overrides: "Aucun branding CongoSantePlus fourni — palette professionnelle par défaut"
```

## Implementation notes

- Model changes: ajouter les 2 mesures manquantes (`Nombre Objectifs Non Atteints`, `Écart Objectif USD`) sur `Objectifs_Sanitaires` avant de construire les pages.
- PBIR/report authoring: génération directe des fichiers PBIR (pas de générateur Node, pas de MCP) via le skill `powerbi-report-authoring`, en respectant strictement ce contrat de design.
- Validation: vérification JSON de chaque fichier de page/visuel généré ; pas d'ouverture Power BI Desktop pilotée possible dans cette session (à faire manuellement par l'utilisateur).
- Desktop screenshot verification: non disponible dans cet environnement — recommandation à l'utilisateur d'ouvrir le `.pbip` et de vérifier visuellement après génération.
- Publishing boundary: aucune publication Fabric prévue.
- Risks: `Objectifs_Sanitaires` reste une table faiblement reliée (clé polymorphe) — le graphique d'écart par structure doit filtrer `Type_Cible = "Structure"` et la table personnel `Type_Cible = "Personnel"` pour éviter de mélanger les deux échelles. Pas de validation visuelle automatisée possible ; une relecture manuelle par l'utilisateur dans Power BI Desktop reste nécessaire avant diffusion à la direction.
