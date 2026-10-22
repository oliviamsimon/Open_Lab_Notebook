---
layout: post
title: "2026-10-22 R-Studio Code for Mo'orea Massive Porites"
date: 2026-10-22
categories: [porites, proteomics]
---

Mo'orea Massive Porites R-Studio Code

# TOBIT ANALYSIS
> library(VGAM)
> tob_model <- vglm(log2abundance ~ Treatment, tobit(Lower = lower_bound), data = tob_dat)
## extract coefficients
> tob_ctable <- coef(summary(tob_model))
## calculate p-values
> tob_pvals <- 2 * pt(abs(tob_ctable[, "z value"]),
>              df.residual(tob_model),lower.tail = FALSE) 


# MODEL FITTING
> fit_models <- function(df, response_cols, predictor = "Treatment") {
>   results <- data.frame()
>   for (col_name in names(df[, response_cols])) {
>     fit_linear    <- lm(as.formula(paste(col_name, "~ poly(", predictor, ", 1")), data = df)
>     fit_quadratic <- lm(as.formula(paste(col_name, "~ poly(", predictor, ", 2")), data = df)
>     fit_cubic     <- lm(as.formula(paste(col_name, "~ poly(", predictor, ", 3")), data = df)
>     row <- data.frame(
>       column        = col_name,
>       r2_linear     = summary(fit_linear)$r.squared,
>       r2_quadratic  = summary(fit_quadratic)$r.squared,
>       r2_cubic      = summary(fit_cubic)$r.squared,
>       AIC_linear    = AIC(fit_linear),
>       AIC_quadratic = AIC(fit_quadratic),
>       AIC_cubic     = AIC(fit_cubic),
>       best_model    = c("Linear", "Quadratic", "Cubic")[which.min(c(AIC(fit_linear), AIC(fit_quadratic), 
>                        AIC(fit_cubic)))]
>     )
>     results <- rbind(results, row)
>   }
>   
>   return(results)
> }
> 
> fit_models_results <- fit_models(model_fits_data, response_cols = 2:10)
          
   
# NMDS ANALYSIS
> library(vegan)
> nmds_protein_cols <- c("sporozoite", "mucin", "usomp8", "coadhesin", "ca13", 
>                         "saarp2", "saarp1", "egf_lamg")
> nmds_protein_data <- nmds_data[, nmds_protein_cols]
> 
> set.seed(123)
> nmds_result <- metaMDS(nmds_protein_data,
>                        distance = "bray",
>                        k = 2,
>                        trymax = 100,
>                        autotransform = FALSE,
>                        trace = 1)
> env_fit <- envfit(nmds_result, nmds_protein_data, permutations = 999)