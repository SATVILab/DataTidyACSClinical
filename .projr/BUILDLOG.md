# BUILDLOG

#### v1.1.1: Miguel J Rodo (2026-12-04 10:12:10)

**Description**

Improve reproducibility, in particular adding a huggingface remote and improving the devcontainer reference

**Metadata**

- Total time: 
46s
- `projr` profile: default

**Pipeline**

```yaml
name: []
```

**System Resources**

- OS: Linux 5.14.0-687.61.1.el9_8.x86_64
- OS Version: #1 SMP PREEMPT_DYNAMIC Tue Oct 27 13:48:26 UTC 2026
- Architecture: x86_64
- Platform: x86_64-pc-linux-gnu
- CPU Cores: 48
- Total RAM: 375Gi
- Disk Space: 90T total, 14T available

**`projr` config**

```yaml
directories:
  raw-data:
    path: _data_raw
    ignore-git: no
    license: CC-BY
  cache:
    path: _tmp
  output:
    path: _output
    include: docs
    license: CC-BY
  docs:
    path: docs
remotes:
  github:
    archive:
      content:
      - raw-data
      - output
      - docs
      - package
  hf:
    hf:
      repo: MiguelRodo/CompACSCyTOFTCells
      prefix: DataTidyACSClinical
      content:
      - raw-data
      - output
      - docs
      - package
build:
  clear-output: pre
  cite: yes
  github:
    archive:
      content:
      - raw-data
      - output
      - docs
      - package
  hf:
    hf:
      content:
      - raw-data
      - output
      - docs
      - package

```

**Session info**

```
R version 4.2.3 (2023-03-15)
Platform: x86_64-pc-linux-gnu (64-bit)
Running under: Ubuntu 22.04.2 LTS

Matrix products: default
BLAS:   /usr/lib/x86_64-linux-gnu/openblas-pthread/libblas.so.3
LAPACK: /usr/lib/x86_64-linux-gnu/openblas-pthread/libopenblasp-r0.3.20.so

locale:
 [1] LC_CTYPE=en_US.UTF-8       LC_NUMERIC=C               LC_TIME=en_US.UTF-8        LC_COLLATE=en_US.UTF-8     LC_MONETARY=en_US.UTF-8   
 [6] LC_MESSAGES=en_US.UTF-8    LC_PAPER=en_US.UTF-8       LC_NAME=C                  LC_ADDRESS=C               LC_TELEPHONE=C            
[11] LC_MEASUREMENT=en_US.UTF-8 LC_IDENTIFICATION=C       

attached base packages:
[1] stats     graphics  grDevices datasets  utils     methods   base     

other attached packages:
[1] DataTidyACSClinical_1.1.1

loaded via a namespace (and not attached):
 [1] tidyselect_1.2.1    xfun_0.63           bslib_0.12.0        vctrs_0.7.3         generics_0.1.4      htmltools_0.5.9     yaml_2.3.12        
 [8] rlang_1.3.0         pkgbuild_1.4.8      jquerylib_0.1.4     pillar_1.11.1       glue_1.8.1          withr_3.0.3         bit64_4.8.6        
[15] uuid_1.2-2          ini_0.3.1           lifecycle_1.0.5     rdtools_0.1.0       commonmark_2.0.0    evaluate_1.0.5      knitr_1.52         
[22] callr_3.8.0         tzdb_0.5.0          fastmap_1.2.0       ps_1.9.3            curl_8.2.0          parallel_4.2.3      readr_2.2.0        
[29] filelock_1.0.3      renv_1.3.1          BiocManager_1.30.27 cachem_1.1.0        desc_1.4.3          pkgload_1.5.3       vroom_1.7.1        
[36] jsonlite_2.0.0      otel_0.3.0          fs_2.1.0            bit_4.6.0           hms_1.1.4           digest_0.6.39       processx_3.10.0    
[43] gh_1.6.1            dplyr_1.2.1         rprojroot_2.1.1     projr_0.16.2        cli_3.6.6           tools_4.2.3         magrittr_2.0.5     
[50] sass_0.5.0.9000     tibble_3.3.1        cffr_1.4.3          crayon_1.5.3        pkgconfig_2.0.3     codemeta_0.1.1      xml2_1.6.0         
[57] rmarkdown_2.32      roxygen2_8.1.2      R6_2.6.1            compiler_4.2.3     
```

----

