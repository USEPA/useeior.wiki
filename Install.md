###  **Prerequisites**

1. **[R](https://www.r-project.org/) >= 3.6** 
 
2. The devtools library. Install from within R using normal package install procedure.

## **Installation of R package and dependencies**

Install a release directly from github using devtools. From the R console, run:
where you can replace 'v0.4' with the version you wish to use under [Releases](https://github.com/USEPA/useeior/releases).

> devtools::install_github("USEPA/useeior@v0.4")

This should install all the necessary dependencies for you. See [Using useeior](https://github.com/USEPA/useeior/wiki/Using-useeior) for information on how to create models.

To uninstall, use the command:
>remove.packages("useeior")



