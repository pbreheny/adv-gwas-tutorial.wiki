*This is intended for authors/contributors to the tutorial, not users.*

## Rendering

Uses the package [html](https://github.com/pbreheny/html) for rendering.

To turn all of the `.rmd` files into `.html` output,

``` r
html::render_all(list.files(".", "*.rmd"))'
```

The rendered files will appear in the `docs` folder.

Alternatively, you can render an individual page with

``` r
html::render_page('page.rmd')
```

This is often useful as it can take a long time to render the entire tutorial.

## Pushing

Changes to code can be pushed like usual, on the condition that the html files you want to push are in the `docs` folder.

# Note on data sets

The data sets that coincide with this tutorial are labeled as follows (this will be most helpful to the members of our lab making contributions to this tutorial):

- penncath.bed/bim/fam: raw `PLINK` data -- no quality control or imputation 

- penncath_clean.bed/bim/fam: the penncath `PLINK` data had an issue with a split chromosome, so I ran `plink --bfile penncath --make-bed --out penncath_clean` to address that issue. Again, no other quality control or imputation was done here. See `penncath_clean.log` for details. 

- penncath_clean.rds/bk: these files are created by running the `bigsnpr::snp_readBed()` command in `R`; the RDS file is a `bigSNP` object.

- qc_penncath.bed/bim/fam: files created by implementing the basic quality control steps in the first module.
