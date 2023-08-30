## Installation of required programs

To follow the demonstration and hands-on-session, previous installation of all necessary software is required. During the workshop, there will be no time to clarify software issues. Thus, be prepared, please.

### Download required programs

- Download latest [R version](https://cran.r-project.org) for your operation system
- Download latest [R Studio Desktop](https://posit.co/download/rstudio-desktop)
- Download [Open Babel 3.1.1](https://github.com/openbabel/openbabel/releases/tag/openbabel-3-1-1)

### Download optional programs
The installation of ProteoWizard is optional. It is required, if you want to process your [own data](https://notes.desy.de/s/29zff08v4#).

- Download latest [Proteowizard](https://proteowizard.sourceforge.io/download.html)

### Installation of required programas

#### Installation without administrative rights possible
- Install R (you don't need administration rights).

#### Installation only with administrative rights (see note)
- Install R Studio (you need administration rights).
- Install Open Babel 3.1.1
- Optional: install ProteoWizard (e.g. in path `c:\pwiz`)

__Notes:__
- If you don't have an account with administration rights for your computer, ask your administrator for help.
- If you don't have experience with R, ask a person in your group to help you locally. Unfortunately, it is not possible to support absolute R beginners.

### RMassBank and package dependecies

Start your R Studio Desktop and run the following commands to install package dependencies on your R Environment.

Install the `BiocManager` package:

```
if (!require("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
```

Install the `RMassBank` dependencies:

``` 
BiocManager::install(c("Rcpp", "XML","rjson","S4Vectors", "digest",
"rcdk", "yaml", "mzR", "methods", "Biobase", "MSnbase", "httr",
"enviPat", "assertthat", "logger", "readJDX", "webchem",
"ChemmineR", "ChemmineOB", "R.utils", "data.table", "glue", "xcms",
"CAMERA", "RMassBankData"), update = FALSE)
```

After successful installation of the dependecies, install RMassBank.

```
BiocManager::install("RMassBank", update = FALSE)
```

__Note:__ During installation and loading of the package `mzR`, it will complain on a incompatability with the installed `Rcpp`version. Just ignore this warning, this does no affect `RMassBank`.


## FAQ

__Q1:__ So full RMassBank workflow with raw LCMS data and RMassBank workflow with MSPs? For the GC? Or full RMassBank workflow for both? Good to clarify it before so we come prepared.

__A1:__ No, unfortunately, the MSP import is still not available. We run the normal demonstration workflow for LC data.

__Q2:__ My colleague has not registered for the workshop. Can this person join the workshop?

__A2:__ There is no limit in number of participants. Just share the login information and the link to this document, please.

__Q3:__ My company runs a firewall. How can connect to the CRAN and the Bioconductor servers to install / update my R packages?

__A3:__ There are two options:

1. Download all required packages (and dependencies) from [Bioconductur](https://www.bioconductor.org) or [CRAN.org](https://cran.r-project.org/web/packages/available_packages_by_name.html) for your operation system and install it from a local folder.
2. Get the URLs of the preset repositories on your computer by running `getOption("repos")` in R to get the current CRAN repository. The URL to Bioconductor is always https://www.bioconductor.org. R connects with `wget`, `curl` or similar technologies and thus the protocol is `TCP` and the port `443`. These are alle information required by your administrators to make a connection available.

To use a preferred repository, you can add the repository to the install commands: `BiocManager::install("package", site_repository = "url_to_repository")` or `install.packages("packages", repos = "url_to_repository")`. [Here](https://cran.r-project.org/mirrors.html), you can find a list of CRAN mirrors to be used as repository.

__Q4:__ Can I bring my own data for processing?

__A4:__ Yes, of course. Find the instructions how to prepare your data [here](https://notes.desy.de/s/29zff08v4#).