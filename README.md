Last updated: 2026-12-05

# مكتبة econml للغة APL

مكتبة econml للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `econml`.

## التثبيت

```
عمار مكتبة تحميل econml
```

أو من داخل مشروعك:

```apl
استورد econml
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `econml`، فلازم تكون متسطبة:

```
pip install econml
```

## الكلمات اللي بتضيفها

**267 عنصراً عربياً** (الدوال: 263، الثوابت: 4).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `يكونمل_بانيل_وتيليتيس_لونج` | `econml.panel.utilities.long` | دالة |
| `يكونمل_بانيل_وتيليتيس_ويد` | `econml.panel.utilities.wide` | دالة |
| `يكونمل_بيانات_دجبس_يهدب_سورفاك_A` | `econml.data.dgps.ihdp_surface_A` | دالة |
| `يكونمل_بيانات_دجبس_يهدب_سورفاك_B` | `econml.data.dgps.ihdp_surface_B` | دالة |
| `يكونمل_بيانات_ديناميك_بانيل_دجب_ابستراك_ديناميك_بانيل_DGP` | `econml.data.dynamic_panel_dgp.AbstracDynamicPanelDGP` | دالة |
| `يكونمل_بيانات_ديناميك_بانيل_دجب_ابستراك_ديناميك_بانيل_DGP_إنشاء_ينستانك` | `econml.data.dynamic_panel_dgp.AbstracDynamicPanelDGP.create_instance` | دالة |
| `يكونمل_بيانات_ديناميك_بانيل_دجب_ابستراك_ديناميك_بانيل_DGP_ادابتيف_بوليسي_بيانات` | `econml.data.dynamic_panel_dgp.AbstracDynamicPanelDGP.adaptive_policy_data` | دالة |
| `يكونمل_بيانات_ديناميك_بانيل_دجب_ابستراك_ديناميك_بانيل_DGP_ادابتيف_بوليسي_يفيكت` | `econml.data.dynamic_panel_dgp.AbstracDynamicPanelDGP.adaptive_policy_effect` | دالة |
| `يكونمل_بيانات_ديناميك_بانيل_دجب_ابستراك_ديناميك_بانيل_DGP_ستاتيك_بوليسي_بيانات` | `econml.data.dynamic_panel_dgp.AbstracDynamicPanelDGP.static_policy_data` | دالة |
| `يكونمل_بيانات_ديناميك_بانيل_دجب_ابستراك_ديناميك_بانيل_DGP_ستاتيك_بوليسي_يفيكت` | `econml.data.dynamic_panel_dgp.AbstracDynamicPanelDGP.static_policy_effect` | دالة |
| `يكونمل_بيانات_ديناميك_بانيل_دجب_جديد_كوف_ماتريكس` | `econml.data.dynamic_panel_dgp.new_cov_matrix` | دالة |
| `يكونمل_بيانات_ديناميك_بانيل_دجب_جلب_بريديكتيون` | `econml.data.dynamic_panel_dgp.get_prediction` | دالة |
| `يكونمل_بيانات_ديناميك_بانيل_دجب_جينيرات_دجب` | `econml.data.dynamic_panel_dgp.generate_dgp` | دالة |
| `يكونمل_بيانات_ديناميك_بانيل_دجب_جينيرات_كويفس` | `econml.data.dynamic_panel_dgp.generate_coefs` | دالة |
| `يكونمل_بيانات_ديناميك_بانيل_دجب_ديناميك_بانيل_DGP` | `econml.data.dynamic_panel_dgp.DynamicPanelDGP` | دالة |
| `يكونمل_بيانات_ديناميك_بانيل_دجب_ديناميك_بانيل_DGP_إنشاء_ينستانك` | `econml.data.dynamic_panel_dgp.DynamicPanelDGP.create_instance` | دالة |
| `يكونمل_بيانات_ديناميك_بانيل_دجب_ديناميك_بانيل_DGP_هيتيرو_يفيكت_فن` | `econml.data.dynamic_panel_dgp.DynamicPanelDGP.hetero_effect_fn` | دالة |
| `يكونمل_بيانات_ديناميك_بانيل_دجب_ديناميك_بانيل_DGP_وبسيرفاتيونال_بيانات` | `econml.data.dynamic_panel_dgp.DynamicPanelDGP.observational_data` | دالة |
| `يكونمل_بيانات_ديناميك_بانيل_دجب_سيمولات_ريسيدوالس` | `econml.data.dynamic_panel_dgp.simulate_residuals` | دالة |
| `يكونمل_بيانات_ديناميك_بانيل_دجب_سيمولات_ريسيدوالس_كل` | `econml.data.dynamic_panel_dgp.simulate_residuals_all` | دالة |
| `يكونمل_بيانات_ديناميك_بانيل_دجب_سيمي_سينثيتيك` | `econml.data.dynamic_panel_dgp.SemiSynthetic` | دالة |
| `يكونمل_بيانات_ديناميك_بانيل_دجب_سيمي_سينثيتيك_إنشاء_ينستانك` | `econml.data.dynamic_panel_dgp.SemiSynthetic.create_instance` | دالة |
| `يكونمل_بيانات_ديناميك_بانيل_دجب_سيمي_سينثيتيك_بلوت_كوف` | `econml.data.dynamic_panel_dgp.SemiSynthetic.plot_cov` | دالة |
| `يكونمل_بيانات_ديناميك_بانيل_دجب_سيمي_سينثيتيك_بلوت_كويفس` | `econml.data.dynamic_panel_dgp.SemiSynthetic.plot_coefs` | دالة |
| `يكونمل_بيانات_ديناميك_بانيل_دجب_سيمي_سينثيتيك_جين_بيانات` | `econml.data.dynamic_panel_dgp.SemiSynthetic.gen_data` | دالة |
| `يكونمل_بيانات_ديناميك_بانيل_دجب_لينير_ابروكسيماتيون` | `econml.data.dynamic_panel_dgp.linear_approximation` | دالة |
| `يكونمل_جرف_كلاسيس_ريجريسيون_فوريست` | `econml.grf.classes.RegressionForest` | دالة |
| `يكونمل_جرف_كلاسيس_ريجريسيون_فوريست_ضبط_بريديكت_ريكويست` | `econml.grf.classes.RegressionForest.set_predict_request` | دالة |
| `يكونمل_جرف_كلاسيس_ريجريسيون_فوريست_ضبط_فيت_ريكويست` | `econml.grf.classes.RegressionForest.set_fit_request` | دالة |
| `يكونمل_جرف_كلاسيس_ريجريسيون_فوريست_فيت` | `econml.grf.classes.RegressionForest.fit` | دالة |
| `يكونمل_جرف_كلاسيس_كاوسال_IV_فوريست` | `econml.grf.classes.CausalIVForest` | دالة |
| `يكونمل_جرف_كلاسيس_كاوسال_IV_فوريست_ضبط_بريديكت_ريكويست` | `econml.grf.classes.CausalIVForest.set_predict_request` | دالة |
| `يكونمل_جرف_كلاسيس_كاوسال_IV_فوريست_ضبط_فيت_ريكويست` | `econml.grf.classes.CausalIVForest.set_fit_request` | دالة |
| `يكونمل_جرف_كلاسيس_كاوسال_IV_فوريست_فيت` | `econml.grf.classes.CausalIVForest.fit` | دالة |
| `يكونمل_جرف_كلاسيس_كاوسال_فوريست` | `econml.grf.classes.CausalForest` | دالة |
| `يكونمل_جرف_كلاسيس_كاوسال_فوريست_ضبط_بريديكت_ريكويست` | `econml.grf.classes.CausalForest.set_predict_request` | دالة |
| `يكونمل_جرف_كلاسيس_كاوسال_فوريست_ضبط_فيت_ريكويست` | `econml.grf.classes.CausalForest.set_fit_request` | دالة |
| `يكونمل_جرف_كلاسيس_كاوسال_فوريست_فيت` | `econml.grf.classes.CausalForest.fit` | دالة |
| `يكونمل_جرف_كلاسيس_مولتي_اوتبوت_GRF` | `econml.grf.classes.MultiOutputGRF` | دالة |
| `يكونمل_جرف_كلاسيس_مولتي_اوتبوت_GRF_بريديكت` | `econml.grf.classes.MultiOutputGRF.predict` | دالة |
| `يكونمل_جرف_كلاسيس_مولتي_اوتبوت_GRF_بريديكت_اند_فار` | `econml.grf.classes.MultiOutputGRF.predict_and_var` | دالة |
| `يكونمل_جرف_كلاسيس_مولتي_اوتبوت_GRF_بريديكت_بروجيكتيون_اند_فار` | `econml.grf.classes.MultiOutputGRF.predict_projection_and_var` | دالة |
| `يكونمل_جرف_كلاسيس_مولتي_اوتبوت_GRF_ضبط_بريديكت_ريكويست` | `econml.grf.classes.MultiOutputGRF.set_predict_request` | دالة |
| `يكونمل_جرف_كلاسيس_مولتي_اوتبوت_GRF_ضبط_فيت_ريكويست` | `econml.grf.classes.MultiOutputGRF.set_fit_request` | دالة |
| `يكونمل_جرف_كلاسيس_مولتي_اوتبوت_GRF_فيت` | `econml.grf.classes.MultiOutputGRF.fit` | دالة |
| `يكونمل_جرف_كلاسيس_مولتي_اوتبوت_GRF_فيتور_يمبورتانسيس` | `econml.grf.classes.MultiOutputGRF.feature_importances` | دالة |
| `يكونمل_جرف_كلاسيس_مولتي_اوتبوت_GRF_وب_بريديكت` | `econml.grf.classes.MultiOutputGRF.oob_predict` | دالة |
| `يكونمل_دمل_دمل_DML` | `econml.dml.dml.DML` | دالة |
| `يكونمل_دمل_دمل_DML_روبوستنيس_قيمة` | `econml.dml.dml.DML.robustness_value` | دالة |
| `يكونمل_دمل_دمل_DML_ريفيت_فينال` | `econml.dml.dml.DML.refit_final` | دالة |
| `يكونمل_دمل_دمل_DML_سينسيتيفيتي_سوماري` | `econml.dml.dml.DML.sensitivity_summary` | دالة |
| `يكونمل_دمل_دمل_DML_سينسيتيفيتي_ينتيرفال` | `econml.dml.dml.DML.sensitivity_interval` | دالة |
| `يكونمل_دمل_دمل_DML_فيت` | `econml.dml.dml.DML.fit` | دالة |
| `يكونمل_دمل_دمل_سبارس_لينير_DML` | `econml.dml.dml.SparseLinearDML` | دالة |
| `يكونمل_دمل_دمل_سبارس_لينير_DML_فيت` | `econml.dml.dml.SparseLinearDML.fit` | دالة |
| `يكونمل_دمل_دمل_كيرنيل_DML` | `econml.dml.dml.KernelDML` | دالة |
| `يكونمل_دمل_دمل_كيرنيل_DML_فيت` | `econml.dml.dml.KernelDML.fit` | دالة |
| `يكونمل_دمل_دمل_لينير_DML` | `econml.dml.dml.LinearDML` | دالة |
| `يكونمل_دمل_دمل_لينير_DML_فيت` | `econml.dml.dml.LinearDML.fit` | دالة |
| `يكونمل_دمل_دمل_نون_بارام_DML` | `econml.dml.dml.NonParamDML` | دالة |
| `يكونمل_دمل_دمل_نون_بارام_DML_ريفيت_فينال` | `econml.dml.dml.NonParamDML.refit_final` | دالة |
| `يكونمل_دمل_دمل_نون_بارام_DML_شاب_قيم` | `econml.dml.dml.NonParamDML.shap_values` | دالة |
| `يكونمل_دمل_دمل_نون_بارام_DML_فيت` | `econml.dml.dml.NonParamDML.fit` | دالة |
| `يكونمل_دمل_كاوسال_فوريست_كاوسال_فوريست_DML` | `econml.dml.causal_forest.CausalForestDML` | دالة |
| `يكونمل_دمل_كاوسال_فوريست_كاوسال_فوريست_DML_ات` | `econml.dml.causal_forest.CausalForestDML.att_` | دالة |
| `يكونمل_دمل_كاوسال_فوريست_كاوسال_فوريست_DML_ات_ستدير` | `econml.dml.causal_forest.CausalForestDML.att_stderr_` | دالة |
| `يكونمل_دمل_كاوسال_فوريست_كاوسال_فوريست_DML_ات_ينفيرينك` | `econml.dml.causal_forest.CausalForestDML.ate__inference` | دالة |
| `يكونمل_دمل_كاوسال_فوريست_كاوسال_فوريست_DML_ات_ينفيرينك_2` | `econml.dml.causal_forest.CausalForestDML.att__inference` | دالة |
| `يكونمل_دمل_كاوسال_فوريست_كاوسال_فوريست_DML_تون` | `econml.dml.causal_forest.CausalForestDML.tune` | دالة |
| `يكونمل_دمل_كاوسال_فوريست_كاوسال_فوريست_DML_روبوستنيس_قيمة` | `econml.dml.causal_forest.CausalForestDML.robustness_value` | دالة |
| `يكونمل_دمل_كاوسال_فوريست_كاوسال_فوريست_DML_ريفيت_فينال` | `econml.dml.causal_forest.CausalForestDML.refit_final` | دالة |
| `يكونمل_دمل_كاوسال_فوريست_كاوسال_فوريست_DML_سوماري` | `econml.dml.causal_forest.CausalForestDML.summary` | دالة |
| `يكونمل_دمل_كاوسال_فوريست_كاوسال_فوريست_DML_سينسيتيفيتي_سوماري` | `econml.dml.causal_forest.CausalForestDML.sensitivity_summary` | دالة |
| `يكونمل_دمل_كاوسال_فوريست_كاوسال_فوريست_DML_سينسيتيفيتي_ينتيرفال` | `econml.dml.causal_forest.CausalForestDML.sensitivity_interval` | دالة |
| `يكونمل_دمل_كاوسال_فوريست_كاوسال_فوريست_DML_شاب_قيم` | `econml.dml.causal_forest.CausalForestDML.shap_values` | دالة |
| `يكونمل_دمل_كاوسال_فوريست_كاوسال_فوريست_DML_فيت` | `econml.dml.causal_forest.CausalForestDML.fit` | دالة |
| `يكونمل_دمل_كاوسال_فوريست_كاوسال_فوريست_DML_فيتور_يمبورتانسيس` | `econml.dml.causal_forest.CausalForestDML.feature_importances` | دالة |
| `يكونمل_دوهي_دو_وهي_غلاف` | `econml.dowhy.DoWhyWrapper` | دالة |
| `يكونمل_دوهي_دو_وهي_غلاف_ريفوت_يستيمات` | `econml.dowhy.DoWhyWrapper.refute_estimate` | دالة |
| `يكونمل_دوهي_دو_وهي_غلاف_ريفيت_فينال` | `econml.dowhy.DoWhyWrapper.refit_final` | دالة |
| `يكونمل_دوهي_دو_وهي_غلاف_فيت` | `econml.dowhy.DoWhyWrapper.fit` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_إحصاءات_موديلس_2_SLS` | `econml.sklearn_extensions.linear_model.StatsModels2SLS` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_إحصاءات_موديلس_2_SLS_ضبط_فيت_ريكويست` | `econml.sklearn_extensions.linear_model.StatsModels2SLS.set_fit_request` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_إحصاءات_موديلس_2_SLS_فيت` | `econml.sklearn_extensions.linear_model.StatsModels2SLS.fit` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_إحصاءات_موديلس_RLM` | `econml.sklearn_extensions.linear_model.StatsModelsRLM` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_إحصاءات_موديلس_RLM_فيت` | `econml.sklearn_extensions.linear_model.StatsModelsRLM.fit` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_إحصاءات_موديلس_لينير_ريجريسيون` | `econml.sklearn_extensions.linear_model.StatsModelsLinearRegression` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_إحصاءات_موديلس_لينير_ريجريسيون_اجريجات` | `econml.sklearn_extensions.linear_model.StatsModelsLinearRegression.aggregate` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_إحصاءات_موديلس_لينير_ريجريسيون_ضبط_فيت_ريكويست` | `econml.sklearn_extensions.linear_model.StatsModelsLinearRegression.set_fit_request` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_إحصاءات_موديلس_لينير_ريجريسيون_فيت` | `econml.sklearn_extensions.linear_model.StatsModelsLinearRegression.fit` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_ديبياسيد_لاسو` | `econml.sklearn_extensions.linear_model.DebiasedLasso` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_ديبياسيد_لاسو_بريديكت_ينتيرفال` | `econml.sklearn_extensions.linear_model.DebiasedLasso.predict_interval` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_ديبياسيد_لاسو_بريديكتيون_ستدير` | `econml.sklearn_extensions.linear_model.DebiasedLasso.prediction_stderr` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_ديبياسيد_لاسو_ضبط_سكور_ريكويست` | `econml.sklearn_extensions.linear_model.DebiasedLasso.set_score_request` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_ديبياسيد_لاسو_ضبط_فيت_ريكويست` | `econml.sklearn_extensions.linear_model.DebiasedLasso.set_fit_request` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_ديبياسيد_لاسو_فيت` | `econml.sklearn_extensions.linear_model.DebiasedLasso.fit` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_ديبياسيد_لاسو_كويف_ينتيرفال` | `econml.sklearn_extensions.linear_model.DebiasedLasso.coef__interval` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_ديبياسيد_لاسو_ينتيرسيبت_ينتيرفال` | `econml.sklearn_extensions.linear_model.DebiasedLasso.intercept__interval` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_سيليكتيف_ريجولاريزاتيون` | `econml.sklearn_extensions.linear_model.SelectiveRegularization` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_سيليكتيف_ريجولاريزاتيون_بريديكت` | `econml.sklearn_extensions.linear_model.SelectiveRegularization.predict` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_سيليكتيف_ريجولاريزاتيون_سكور` | `econml.sklearn_extensions.linear_model.SelectiveRegularization.score` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_سيليكتيف_ريجولاريزاتيون_فيت` | `econml.sklearn_extensions.linear_model.SelectiveRegularization.fit` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_مولتي_اوتبوت_ديبياسيد_لاسو` | `econml.sklearn_extensions.linear_model.MultiOutputDebiasedLasso` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_مولتي_اوتبوت_ديبياسيد_لاسو_بريديكت` | `econml.sklearn_extensions.linear_model.MultiOutputDebiasedLasso.predict` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_مولتي_اوتبوت_ديبياسيد_لاسو_بريديكت_ينتيرفال` | `econml.sklearn_extensions.linear_model.MultiOutputDebiasedLasso.predict_interval` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_مولتي_اوتبوت_ديبياسيد_لاسو_بريديكتيون_ستدير` | `econml.sklearn_extensions.linear_model.MultiOutputDebiasedLasso.prediction_stderr` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_مولتي_اوتبوت_ديبياسيد_لاسو_جلب_بارامس` | `econml.sklearn_extensions.linear_model.MultiOutputDebiasedLasso.get_params` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_مولتي_اوتبوت_ديبياسيد_لاسو_ضبط_بارامس` | `econml.sklearn_extensions.linear_model.MultiOutputDebiasedLasso.set_params` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_مولتي_اوتبوت_ديبياسيد_لاسو_ضبط_بارتيال_فيت_ريكويست` | `econml.sklearn_extensions.linear_model.MultiOutputDebiasedLasso.set_partial_fit_request` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_مولتي_اوتبوت_ديبياسيد_لاسو_ضبط_سكور_ريكويست` | `econml.sklearn_extensions.linear_model.MultiOutputDebiasedLasso.set_score_request` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_مولتي_اوتبوت_ديبياسيد_لاسو_ضبط_فيت_ريكويست` | `econml.sklearn_extensions.linear_model.MultiOutputDebiasedLasso.set_fit_request` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_مولتي_اوتبوت_ديبياسيد_لاسو_فيت` | `econml.sklearn_extensions.linear_model.MultiOutputDebiasedLasso.fit` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_مولتي_اوتبوت_ديبياسيد_لاسو_كويف_ينتيرفال` | `econml.sklearn_extensions.linear_model.MultiOutputDebiasedLasso.coef__interval` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_مولتي_اوتبوت_ديبياسيد_لاسو_ينتيرسيبت_ينتيرفال` | `econml.sklearn_extensions.linear_model.MultiOutputDebiasedLasso.intercept__interval` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_ويغتيد_لاسو` | `econml.sklearn_extensions.linear_model.WeightedLasso` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_ويغتيد_لاسو_CV` | `econml.sklearn_extensions.linear_model.WeightedLassoCV` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_ويغتيد_لاسو_CV_جلب_بارامس` | `econml.sklearn_extensions.linear_model.WeightedLassoCV.get_params` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_ويغتيد_لاسو_CV_ضبط_بارامس` | `econml.sklearn_extensions.linear_model.WeightedLassoCV.set_params` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_ويغتيد_لاسو_CV_ضبط_سكور_ريكويست` | `econml.sklearn_extensions.linear_model.WeightedLassoCV.set_score_request` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_ويغتيد_لاسو_CV_ضبط_فيت_ريكويست` | `econml.sklearn_extensions.linear_model.WeightedLassoCV.set_fit_request` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_ويغتيد_لاسو_CV_غلاف` | `econml.sklearn_extensions.linear_model.WeightedLassoCVWrapper` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_ويغتيد_لاسو_CV_فيت` | `econml.sklearn_extensions.linear_model.WeightedLassoCV.fit` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_ويغتيد_لاسو_ضبط_سكور_ريكويست` | `econml.sklearn_extensions.linear_model.WeightedLasso.set_score_request` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_ويغتيد_لاسو_ضبط_فيت_ريكويست` | `econml.sklearn_extensions.linear_model.WeightedLasso.set_fit_request` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_ويغتيد_لاسو_غلاف` | `econml.sklearn_extensions.linear_model.WeightedLassoWrapper` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_ويغتيد_لاسو_فيت` | `econml.sklearn_extensions.linear_model.WeightedLasso.fit` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_ويغتيد_موديل_ميكسين` | `econml.sklearn_extensions.linear_model.WeightedModelMixin` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_ويغتيد_مولتي_تاسك_لاسو` | `econml.sklearn_extensions.linear_model.WeightedMultiTaskLasso` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_ويغتيد_مولتي_تاسك_لاسو_CV` | `econml.sklearn_extensions.linear_model.WeightedMultiTaskLassoCV` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_ويغتيد_مولتي_تاسك_لاسو_CV_جلب_بارامس` | `econml.sklearn_extensions.linear_model.WeightedMultiTaskLassoCV.get_params` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_ويغتيد_مولتي_تاسك_لاسو_CV_ضبط_بارامس` | `econml.sklearn_extensions.linear_model.WeightedMultiTaskLassoCV.set_params` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_ويغتيد_مولتي_تاسك_لاسو_CV_ضبط_سكور_ريكويست` | `econml.sklearn_extensions.linear_model.WeightedMultiTaskLassoCV.set_score_request` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_ويغتيد_مولتي_تاسك_لاسو_CV_ضبط_فيت_ريكويست` | `econml.sklearn_extensions.linear_model.WeightedMultiTaskLassoCV.set_fit_request` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_ويغتيد_مولتي_تاسك_لاسو_CV_فيت` | `econml.sklearn_extensions.linear_model.WeightedMultiTaskLassoCV.fit` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_ويغتيد_مولتي_تاسك_لاسو_فيت` | `econml.sklearn_extensions.linear_model.WeightedMultiTaskLasso.fit` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_موديل_سيليكتيون_ثابت_موديل_سيليكتور` | `econml.sklearn_extensions.model_selection.FixedModelSelector` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_موديل_سيليكتيون_ثابت_موديل_سيليكتور_ترين` | `econml.sklearn_extensions.model_selection.FixedModelSelector.train` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_موديل_سيليكتيون_جريد_سيرتش_CV_قائمة` | `econml.sklearn_extensions.model_selection.GridSearchCVList` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_موديل_سيليكتيون_جريد_سيرتش_CV_قائمة_بريديكت` | `econml.sklearn_extensions.model_selection.GridSearchCVList.predict` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_موديل_سيليكتيون_جريد_سيرتش_CV_قائمة_بريديكت_بروبا` | `econml.sklearn_extensions.model_selection.GridSearchCVList.predict_proba` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_موديل_سيليكتيون_جريد_سيرتش_CV_قائمة_فيت` | `econml.sklearn_extensions.model_selection.GridSearchCVList.fit` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_موديل_سيليكتيون_جلب_سيليكتور` | `econml.sklearn_extensions.model_selection.get_selector` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_موديل_سيليكتيون_سكليرن_CV_سيليكتور` | `econml.sklearn_extensions.model_selection.SklearnCVSelector` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_موديل_سيليكتيون_سكليرن_CV_سيليكتور_ترين` | `econml.sklearn_extensions.model_selection.SklearnCVSelector.train` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_موديل_سيليكتيون_سكليرن_CV_سيليكتور_كان_وراب` | `econml.sklearn_extensions.model_selection.SklearnCVSelector.can_wrap` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_موديل_سيليكتيون_سكليرن_CV_سيليكتور_كونفيرتيبل_أنواع` | `econml.sklearn_extensions.model_selection.SklearnCVSelector.convertible_types` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_موديل_سيليكتيون_سينجل_موديل_سيليكتور` | `econml.sklearn_extensions.model_selection.SingleModelSelector` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_موديل_سيليكتيون_سينجل_موديل_سيليكتور_بريديكت` | `econml.sklearn_extensions.model_selection.SingleModelSelector.predict` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_موديل_سيليكتيون_سينجل_موديل_سيليكتور_سكور` | `econml.sklearn_extensions.model_selection.SingleModelSelector.score` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_موديل_سيليكتيون_قائمة_سيليكتور` | `econml.sklearn_extensions.model_selection.ListSelector` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_موديل_سيليكتيون_قائمة_سيليكتور_ترين` | `econml.sklearn_extensions.model_selection.ListSelector.train` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_موديل_سيليكتيون_موديل_سيليكتور` | `econml.sklearn_extensions.model_selection.ModelSelector` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_موديل_سيليكتيون_موديل_سيليكتور_بريديكت` | `econml.sklearn_extensions.model_selection.ModelSelector.predict` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_موديل_سيليكتيون_موديل_سيليكتور_ترين` | `econml.sklearn_extensions.model_selection.ModelSelector.train` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_موديل_سيليكتيون_موديل_سيليكتور_سكور` | `econml.sklearn_extensions.model_selection.ModelSelector.score` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_موديل_سيليكتيون_ويغتيد_K_فولد` | `econml.sklearn_extensions.model_selection.WeightedKFold` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_موديل_سيليكتيون_ويغتيد_K_فولد_جلب_ن_سبليتس` | `econml.sklearn_extensions.model_selection.WeightedKFold.get_n_splits` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_موديل_سيليكتيون_ويغتيد_K_فولد_قسّم` | `econml.sklearn_extensions.model_selection.WeightedKFold.split` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_موديل_سيليكتيون_ويغتيد_ستراتيفيد_K_فولد` | `econml.sklearn_extensions.model_selection.WeightedStratifiedKFold` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_موديل_سيليكتيون_ويغتيد_ستراتيفيد_K_فولد_جلب_ن_سبليتس` | `econml.sklearn_extensions.model_selection.WeightedStratifiedKFold.get_n_splits` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_موديل_سيليكتيون_ويغتيد_ستراتيفيد_K_فولد_قسّم` | `econml.sklearn_extensions.model_selection.WeightedStratifiedKFold.split` | دالة |
| `يكونمل_سكور_رسكورير_R_سكورير` | `econml.score.rscorer.RScorer` | دالة |
| `يكونمل_سكور_رسكورير_R_سكورير_بيست_موديل` | `econml.score.rscorer.RScorer.best_model` | دالة |
| `يكونمل_سكور_رسكورير_R_سكورير_سكور` | `econml.score.rscorer.RScorer.score` | دالة |
| `يكونمل_سكور_رسكورير_R_سكورير_فيت` | `econml.score.rscorer.RScorer.fit` | دالة |
| `يكونمل_سكور_رسكورير_R_سكورير_ينسيمبل` | `econml.score.rscorer.RScorer.ensemble` | دالة |
| `يكونمل_سكور_ينسيمبل_كات_ينسيمبل_كات_يستيماتور` | `econml.score.ensemble_cate.EnsembleCateEstimator` | دالة |
| `يكونمل_سكور_ينسيمبل_كات_ينسيمبل_كات_يستيماتور_كونست_مارجينال_يفيكت` | `econml.score.ensemble_cate.EnsembleCateEstimator.const_marginal_effect` | دالة |
| `يكونمل_سكور_ينسيمبل_كات_ينسيمبل_كات_يستيماتور_مارجينال_يفيكت` | `econml.score.ensemble_cate.EnsembleCateEstimator.marginal_effect` | دالة |
| `يكونمل_سكور_ينسيمبل_كات_ينسيمبل_كات_يستيماتور_يفيكت` | `econml.score.ensemble_cate.EnsembleCateEstimator.effect` | دالة |
| `يكونمل_فاليدات_درتيستير_DR_تيستير` | `econml.validate.drtester.DRTester` | دالة |
| `يكونمل_فاليدات_درتيستير_DR_تيستير_جلب_كات_بريدس` | `econml.validate.drtester.DRTester.get_cate_preds` | دالة |
| `يكونمل_فاليدات_درتيستير_DR_تيستير_جلب_كف_سبليتس` | `econml.validate.drtester.DRTester.get_cv_splits` | دالة |
| `يكونمل_فاليدات_درتيستير_DR_تيستير_جلب_كف_سبليتير` | `econml.validate.drtester.DRTester.get_cv_splitter` | دالة |
| `يكونمل_فاليدات_درتيستير_DR_تيستير_فيت_نويسانك` | `econml.validate.drtester.DRTester.fit_nuisance` | دالة |
| `يكونمل_فاليدات_درتيستير_DR_تيستير_فيت_نويسانك_ترين` | `econml.validate.drtester.DRTester.fit_nuisance_train` | دالة |
| `يكونمل_فاليدات_درتيستير_DR_تيستير_فيت_نويسانك_كف` | `econml.validate.drtester.DRTester.fit_nuisance_cv` | دالة |
| `يكونمل_فاليدات_درتيستير_DR_تيستير_يفالوات_بلب` | `econml.validate.drtester.DRTester.evaluate_blp` | دالة |
| `يكونمل_فاليدات_درتيستير_DR_تيستير_يفالوات_كال` | `econml.validate.drtester.DRTester.evaluate_cal` | دالة |
| `يكونمل_فاليدات_درتيستير_DR_تيستير_يفالوات_كل` | `econml.validate.drtester.DRTester.evaluate_all` | دالة |
| `يكونمل_فاليدات_درتيستير_DR_تيستير_يفالوات_وبليفت` | `econml.validate.drtester.DRTester.evaluate_uplift` | دالة |
| `يكونمل_فاليدات_درتيستير_D_رتيستير` | `econml.validate.drtester.DRtester` | دالة |
| `يكونمل_فاليدات_ريسولتس_BLP_يفالواتيون_ريسولتس` | `econml.validate.results.BLPEvaluationResults` | دالة |
| `يكونمل_فاليدات_ريسولتس_BLP_يفالواتيون_ريسولتس_سوماري` | `econml.validate.results.BLPEvaluationResults.summary` | دالة |
| `يكونمل_فاليدات_ريسولتس_كاليبراتيون_يفالواتيون_ريسولتس` | `econml.validate.results.CalibrationEvaluationResults` | دالة |
| `يكونمل_فاليدات_ريسولتس_كاليبراتيون_يفالواتيون_ريسولتس_بلوت_كال` | `econml.validate.results.CalibrationEvaluationResults.plot_cal` | دالة |
| `يكونمل_فاليدات_ريسولتس_كاليبراتيون_يفالواتيون_ريسولتس_سوماري` | `econml.validate.results.CalibrationEvaluationResults.summary` | دالة |
| `يكونمل_فاليدات_ريسولتس_وبليفت_يفالواتيون_ريسولتس` | `econml.validate.results.UpliftEvaluationResults` | دالة |
| `يكونمل_فاليدات_ريسولتس_وبليفت_يفالواتيون_ريسولتس_بلوت_وبليفت` | `econml.validate.results.UpliftEvaluationResults.plot_uplift` | دالة |
| `يكونمل_فاليدات_ريسولتس_وبليفت_يفالواتيون_ريسولتس_سوماري` | `econml.validate.results.UpliftEvaluationResults.summary` | دالة |
| `يكونمل_فاليدات_ريسولتس_يفالواتيون_ريسولتس` | `econml.validate.results.EvaluationResults` | دالة |
| `يكونمل_فاليدات_ريسولتس_يفالواتيون_ريسولتس_بلوت_توك` | `econml.validate.results.EvaluationResults.plot_toc` | دالة |
| `يكونمل_فاليدات_ريسولتس_يفالواتيون_ريسولتس_بلوت_قيني` | `econml.validate.results.EvaluationResults.plot_qini` | دالة |
| `يكونمل_فاليدات_ريسولتس_يفالواتيون_ريسولتس_بلوت_كال` | `econml.validate.results.EvaluationResults.plot_cal` | دالة |
| `يكونمل_فاليدات_ريسولتس_يفالواتيون_ريسولتس_سوماري` | `econml.validate.results.EvaluationResults.summary` | دالة |
| `يكونمل_فاليدات_سينسيتيفيتي_اناليسيس_RV` | `econml.validate.sensitivity_analysis.RV` | دالة |
| `يكونمل_فاليدات_سينسيتيفيتي_اناليسيس_در_سينسيتيفيتي_قيم` | `econml.validate.sensitivity_analysis.dr_sensitivity_values` | دالة |
| `يكونمل_فاليدات_سينسيتيفيتي_اناليسيس_دمل_سينسيتيفيتي_قيم` | `econml.validate.sensitivity_analysis.dml_sensitivity_values` | دالة |
| `يكونمل_فاليدات_سينسيتيفيتي_اناليسيس_سينسيتيفيتي_بارامس` | `econml.validate.sensitivity_analysis.SensitivityParams` | دالة |
| `يكونمل_فاليدات_سينسيتيفيتي_اناليسيس_سينسيتيفيتي_سوماري` | `econml.validate.sensitivity_analysis.sensitivity_summary` | دالة |
| `يكونمل_فاليدات_سينسيتيفيتي_اناليسيس_سينسيتيفيتي_ينتيرفال` | `econml.validate.sensitivity_analysis.sensitivity_interval` | دالة |
| `يكونمل_فاليدات_وتيلس_كالك_وبليفت` | `econml.validate.utils.calc_uplift` | دالة |
| `يكونمل_فاليدات_وتيلس_كالكولات_در_اوتكوميس` | `econml.validate.utils.calculate_dr_outcomes` | دالة |
| `يكونمل_فيديراتيد_ليرنينج_فيديراتيد_يستيماتور` | `econml.federated_learning.FederatedEstimator` | دالة |
| `يكونمل_فيديراتيد_ليرنينج_فيديراتيد_يستيماتور_انحياز_جزء_من_كويف` | `econml.federated_learning.FederatedEstimator.bias_part_of_coef` | دالة |
| `يكونمل_فيديراتيد_ليرنينج_فيديراتيد_يستيماتور_فيت` | `econml.federated_learning.FederatedEstimator.fit` | دالة |
| `يكونمل_فيديراتيد_ليرنينج_فيديراتيد_يستيماتور_كونست_مارجينال_يفيكت` | `econml.federated_learning.FederatedEstimator.const_marginal_effect` | دالة |
| `يكونمل_وتيليتيس_أضف_كونستانت` | `econml.utilities.add_constant` | دالة |
| `يكونمل_وتيليتيس_أضف_ينتيرسيبت` | `econml.utilities.add_intercept` | دالة |
| `يكونمل_وتيليتيس_بارس_فينال_موديل_بارامس` | `econml.utilities.parse_final_model_params` | دالة |
| `يكونمل_وتيليتيس_بدّل` | `econml.utilities.transpose` | دالة |
| `يكونمل_وتيليتيس_بدّل_ديكتيوناري` | `econml.utilities.transpose_dictionary` | دالة |
| `يكونمل_وتيليتيس_برودكاست_ونيت_تريتمينتس` | `econml.utilities.broadcast_unit_treatments` | دالة |
| `يكونمل_وتيليتيس_تشيك_موديلس` | `econml.utilities.check_models` | دالة |
| `يكونمل_وتيليتيس_تشيك_هيغ_ديمينسيونال` | `econml.utilities.check_high_dimensional` | دالة |
| `يكونمل_وتيليتيس_تشيك_ينبوت_اريس` | `econml.utilities.check_input_arrays` | دالة |
| `يكونمل_وتيليتيس_تشيك_ينبوتس` | `econml.utilities.check_inputs` | دالة |
| `يكونمل_وتيليتيس_تودينس` | `econml.utilities.todense` | دالة |
| `يكونمل_وتيليتيس_توكو` | `econml.utilities.tocoo` | دالة |
| `يكونمل_وتيليتيس_تينسوردوت` | `econml.utilities.tensordot` | دالة |
| `يكونمل_وتيليتيس_جاسيفي_فيتوريزير` | `econml.utilities.jacify_featurizer` | دالة |
| `يكونمل_وتيليتيس_جلب_فيتور_ناميس_ور_افتراضي` | `econml.utilities.get_feature_names_or_default` | دالة |
| `يكونمل_وتيليتيس_جلب_ينبوت_كولومنس` | `econml.utilities.get_input_columns` | دالة |
| `يكونمل_وتيليتيس_حجم` | `econml.utilities.size` | دالة |
| `يكونمل_وتيليتيس_ديبريكاتيد` | `econml.utilities.deprecated` | دالة |
| `يكونمل_وتيليتيس_ريشاب` | `econml.utilities.reshape` | دالة |
| `يكونمل_وتيليتيس_ريشاب_Y_T` | `econml.utilities.reshape_Y_T` | دالة |
| `يكونمل_وتيليتيس_ريشاب_اريس_2_ديم` | `econml.utilities.reshape_arrays_2dim` | دالة |
| `يكونمل_وتيليتيس_ريشاب_اوتكوميويس_يفيكتس` | `econml.utilities.reshape_outcomewise_effects` | دالة |
| `يكونمل_وتيليتيس_ريشاب_تريتمينتويس_يفيكتس` | `econml.utilities.reshape_treatmentwise_effects` | دالة |
| `يكونمل_وتيليتيس_ستاك` | `econml.utilities.stack` | دالة |
| `يكونمل_وتيليتيس_ستراتا_فروم_ديسكريت_اريس` | `econml.utilities.strata_from_discrete_arrays` | دالة |
| `يكونمل_وتيليتيس_سوماري` | `econml.utilities.Summary` | دالة |
| `يكونمل_وتيليتيس_سوماري_أضف_تابل` | `econml.utilities.Summary.add_table` | دالة |
| `يكونمل_وتيليتيس_سوماري_أضف_يكسترا_تكست` | `econml.utilities.Summary.add_extra_txt` | دالة |
| `يكونمل_وتيليتيس_سوماري_اس_كسف` | `econml.utilities.Summary.as_csv` | دالة |
| `يكونمل_وتيليتيس_سوماري_اس_لاتيكس` | `econml.utilities.Summary.as_latex` | دالة |
| `يكونمل_وتيليتيس_سوماري_اس_نص` | `econml.utilities.Summary.as_text` | دالة |
| `يكونمل_وتيليتيس_سوماري_اس_هتمل` | `econml.utilities.Summary.as_html` | دالة |
| `يكونمل_وتيليتيس_سيبارات_موديل` | `econml.utilities.SeparateModel` | دالة |
| `يكونمل_وتيليتيس_سيبارات_موديل_بريديكت` | `econml.utilities.SeparateModel.predict` | دالة |
| `يكونمل_وتيليتيس_سيبارات_موديل_فيت` | `econml.utilities.SeparateModel.fit` | دالة |
| `يكونمل_وتيليتيس_شاب` | `econml.utilities.shape` | دالة |
| `يكونمل_وتيليتيس_صفّي_لاشيء_كوارجس` | `econml.utilities.filter_none_kwargs` | دالة |
| `يكونمل_وتيليتيس_فستاك` | `econml.utilities.vstack` | دالة |
| `يكونمل_وتيليتيس_كروس_ضرب` | `econml.utilities.cross_product` | دالة |
| `يكونمل_وتيليتيس_كونكاتينات` | `econml.utilities.concatenate` | دالة |
| `يكونمل_وتيليتيس_مولتي_موديل_غلاف` | `econml.utilities.MultiModelWrapper` | دالة |
| `يكونمل_وتيليتيس_مولتي_موديل_غلاف_بريديكت` | `econml.utilities.MultiModelWrapper.predict` | دالة |
| `يكونمل_وتيليتيس_مولتي_موديل_غلاف_فيت` | `econml.utilities.MultiModelWrapper.fit` | دالة |
| `يكونمل_وتيليتيس_ميسينج_مودول` | `econml.utilities.MissingModule` | دالة |
| `يكونمل_وتيليتيس_نديم` | `econml.utilities.ndim` | دالة |
| `يكونمل_وتيليتيس_هستاك` | `econml.utilities.hstack` | دالة |
| `يكونمل_وتيليتيس_ويغتيد_موديل_غلاف` | `econml.utilities.WeightedModelWrapper` | دالة |
| `يكونمل_وتيليتيس_ويغتيد_موديل_غلاف_بريديكت` | `econml.utilities.WeightedModelWrapper.predict` | دالة |
| `يكونمل_وتيليتيس_ويغتيد_موديل_غلاف_فيت` | `econml.utilities.WeightedModelWrapper.fit` | دالة |
| `يكونمل_وتيليتيس_يدينتيتي_فيتوريس` | `econml.utilities.IdentityFeatures` | دالة |
| `يكونمل_وتيليتيس_يدينتيتي_فيتوريس_ترانسفورم` | `econml.utilities.IdentityFeatures.transform` | دالة |
| `يكونمل_وتيليتيس_يدينتيتي_فيتوريس_فيت` | `econml.utilities.IdentityFeatures.fit` | دالة |
| `يكونمل_وتيليتيس_يسبارس` | `econml.utilities.issparse` | دالة |
| `يكونمل_وتيليتيس_يسكو` | `econml.utilities.iscoo` | دالة |
| `يكونمل_وتيليتيس_ينسوم_سبارس` | `econml.utilities.einsum_sparse` | دالة |
| `يكونمل_وتيليتيس_ينفيرس_ونيهوت` | `econml.utilities.inverse_onehot` | دالة |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_سكليرن_GE_17` | `econml.sklearn_extensions.linear_model.SKLEARN_GE_17` | ثابت |
| `يكونمل_سكليرن_يكستينسيونس_لينير_موديل_سكليرن_GE_18` | `econml.sklearn_extensions.linear_model.SKLEARN_GE_18` | ثابت |
| `يكونمل_سكليرن_يكستينسيونس_موديل_سيليكتيون_سكليرن_GE_18` | `econml.sklearn_extensions.model_selection.SKLEARN_GE_18` | ثابت |
| `يكونمل_وتيليتيس_MAX_RAND_SEED` | `econml.utilities.MAX_RAND_SEED` | ثابت |
