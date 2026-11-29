# Hi!ckathon #7 — AI & Democracy, équipe 23

> The present code is developed during a contest called « HI!CKATHON » organized at the request of HEC Paris and Institut Polytechnique de Paris, in the context of the Hi ! PARIS Center. Licence : GNU LGPL v3.

Prédiction sans label de la valence et de l'arousal de discours parlementaires (Assemblée nationale, Sénat, Chambre des communes, Congrès américain). Métrique : CCC de Lin. Aucun modèle pré-entraîné, aucune donnée d'émotion externe : tokenizers, transformers, Word2Vec, TF-IDF et XGBoost sont appris de zéro sur les discours fournis.

## Résultats (leaderboard intermédiaire)

| Cible | Fichier soumis | CCC |
|---|---|---|
| Valence | `sub_valence_domain_blend.csv` | **0,54** |
| Arousal | `sub_mil_v2_blend.csv` | **0,41** |

## Deux façons de lire le code

1. **Notebook final résumé : `notebooks/valence/07_FINAL_melange_054.ipynb`.** Reproduit la soumission de valence à partir des sorties des étapes précédentes, en quelques minutes sur CPU.
2. **Pipeline complet en un seul notebook : `notebooks/valence_pipeline_complet.ipynb`.** Tout le code (y compris le package de l'équipe, recopié), de zéro jusqu'au fichier final. Environ 2 h 30 sur H100. Mode `eval` pour prédire 10 000 lignes avec les artefacts sauvegardés.

## Chaîne des notebooks (valence)

Chaque étape lit les sorties des étapes précédentes (dans `/kaggle/working` ou en dataset Kaggle).

| Étape | Notebook | Entrées | Sorties | CCC |
|---|---|---|---|---|
| 1 | `valence/01_tokenizer_mlm.ipynb` | données du challenge | `bpe_24k.json`, `enc_mlm.pt` | — |
| 2 | `valence/02_mil_v1.ipynb` | étape 1 | `sub_mil.csv` (+ `sub_mil_persource.csv`, `sub_arousal_cues.csv`) | 0,29 |
| 3 | `valence/03_negations_retrecissement.ipynb` | `sub_mil.csv` | `sub_valence_neg.csv`, `sub_valence_shrink.csv` | 0,30 / 0,28 |
| 4 | `valence/04_teacher_student.ipynb` | données du challenge | `sub_valence_ts.csv` | 0,45 (calibré) |
| 5 | `valence/05_ensemble.ipynb` | `sub_valence_ts.csv`, `sub_valence_shrink.csv` | `sub_valence_final_v2.csv`, `sub_valence_ensemble.csv` | 0,51 |
| 6 | `valence/06_lexique_word2vec.ipynb` | données, dictionnaire thématique, `sub_valence_ensemble.csv` | `lexicon.json`, `calibration.json`, `sub_valence_domain_only.csv` | — |
| 7 | `valence/07_FINAL_melange_054.ipynb` | `sub_valence_ensemble.csv`, `lexicon.json`, `calibration.json`, test | `sub_valence_domain_blend.csv` | **0,54** |

`artifacts/` contient `lexicon.json` et `calibration.json` du run qui a produit la soumission (entrées de l'étape 7).

**Notebooks exécutés (sorties conservées)** : étapes 4, 5, 6 et 7 en valence, et `arousal/03_mil_v2_blend.ipynb` (versions lancées sur Kaggle et HFactory). Les étapes 1, 2 et 3 contiennent le code exact lancé, mais leurs sorties n'ont pas été conservées (sessions Kaggle fermées) ; leurs résultats sont reportés dans les tableaux.

## Arousal

| Étape | Notebook | Sortie | CCC |
|---|---|---|---|
| 1 | `valence/01_tokenizer_mlm.ipynb` (commun) | `bpe_24k.json`, `enc_mlm.pt` | — |
| 2 | `valence/02_mil_v1.ipynb`, sections 7 et 8 | `sub_mil_persource.csv`, `sub_arousal_cues.csv` | 0,12 / 0,39 |
| 3 | `arousal/03_mil_v2_blend.ipynb` | `sub_mil_v2_blend.csv` | **0,41** |

## Méthode en bref

- **Calibration** : la moyenne (0,486) et l'écart type (0,082) de la cible de valence sont estimés par trois soumissions sondes ; toutes les prédictions sont ramenées à cette échelle avec des constantes figées.
- **MIL** : encodeur transformer appris de zéro (MLM), score par phrase, moyenne pondérée par les mots qui reproduit les mesures NRC fournies ; correction des négations ; rétrécissement selon la couverture lexicale.
- **Teacher-student** : professeur lexical (NRC fourni), élève aveugle au lexique (TF-IDF Ridge, transformer, XGBoost), combinaison empirical Bayes.
- **Lexique induit** : Word2Vec appris de zéro par langue, pôles définis par une soixantaine de mots-graines, mots de sujet du dictionnaire thématique neutralisés.
- **Arousal** : indice d'intensité construit sur les features fournies (exclamations, interruptions, ponctuation répétée, brièveté) et appris phrase par phrase par le MIL v2.

## Données

Les données appartiennent aux organisateurs et ne sont pas dans ce dépôt. Ajouter sur Kaggle les fichiers `x_train_final.csv`, `x_test_final.csv`, `y_test_zero.csv` et `dictionnaire_thematiques_parlement.xlsx`.
