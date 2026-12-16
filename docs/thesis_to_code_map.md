# Thesis -> code traceability map

| Thesis item | What it shows | Produced by (notebook section) | Output file |
|---|---|---|---|
| Table 4.1 | Dataset and partition profile | §3, §5, §6 | - (printed) |
| Fig 4.1 | Class distribution | §4.1 | results/figures/fig_4_1_class_distribution.png |
| Fig 4.2 | Protocol type by class | §4.2 | fig_4_2_protocol_by_class.png |
| Fig 4.3 | Connection flag frequency | §4.3 | fig_4_3_flag_distribution.png |
| Fig 4.4 | Source bytes by class (clipped at 95th pct, plot only) | §4.4 | fig_4_4_src_bytes_by_class.png |
| §3.7 preprocessing | constant-feature removal, one-hot, scaling (SVM only) | §6, §7, §8 | - |
| §3.10 tuning | search spaces, n_iter=3, best parameters | §9 | tables/best_hyperparameters.csv |
| Table 4.2 | 5-fold CV results | §9 | tables/table_4_2_cv_results.csv |
| Table 4.3 | Independent test performance | §10, §14 | tables/table_4_3_test_results.csv |
| Fig 4.5 | Confusion matrices | §12 | fig_4_5_confusion_matrices.png |
| Fig 4.6 | Test performance comparison | §11 | fig_4_6_test_performance_comparison.png |
| Fig 4.7 | ROC curves | §13 | fig_4_7_roc_curves.png |
| §3.11 selection rule | F1 -> recall -> ROC-AUC | §14 | - |
| Fig 4.8 | Global SHAP importance | §15.2 | fig_4_8_shap_global_importance.png |
| Fig 4.9 | SHAP beeswarm | §15.3 | fig_4_9_shap_beeswarm.png |
| Fig 4.10 | Local SHAP waterfall (true positive, p = 0.999187) | §15.4 | fig_4_10_shap_waterfall.png |
| §4.4 mean |SHAP| values | src_bytes 3.1587, dst_bytes 0.6445, ... | §15.2 table | - |
