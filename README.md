# Sjögren’s × Vitamin D — Power & Modeling (Public Demo)

Synthetic, sanitized R workflow showing:
- Logistic regression with PRS-like predictor and covariates
- VIF, Nagelkerke pseudo-R², 10-fold CV error
- LASSO / Ridge / Elastic Net via `glmnet`
- Stepwise (demo only)
- Power approximations using f² from pseudo-R², plus R² sensitivity sweep

> No real data. Everything is generated inside the vignette.

## Reproduce
```r
rmarkdown::render("vignettes/sjd_vitd_power_models.Rmd", params = list(seed = 42))
```

## Repository layout 
```

sjd-vitd-power-modeling/
├── vignettes/
│   └── sjd_vitd_power_models.Rmd
├── R/
├── data/
└── README.md

```

---

MIT License © 2025 Defne Yilmaz