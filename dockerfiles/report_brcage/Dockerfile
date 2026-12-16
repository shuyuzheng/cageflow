# Overlay on the existing rmarkdowner image: only CAGEr (and ggplot2, which CAGEr 2.19.2 requires)
# are updated; all other installed packages stay as they are.
# Build: docker build -t cbgr/rmarkdowner_brcage:0.1.0 dockerfiles/report_brcage
FROM cbgr/rmarkdowner:1.5.2

LABEL maintainer="shuyuz@uio.no"

ENV R_REMOTES_NO_ERRORS_FROM_WARNINGS=true

# CAGEr 2.19.2 requires ggplot2 >= 4.0.0 (rmarkdowner:1.5.2 has 3.4.4)
RUN Rscript -e 'remotes::install_version("ggplot2", version = "4.0.0", repos = "https://p3m.dev/cran/2025-10-27", upgrade = "never")'

# Commit "bump to 2.19.2" of charles-plessy/CAGEr (rmarkdowner:1.5.2 has 2.15.2)
RUN Rscript -e 'remotes::install_github("charles-plessy/CAGEr", ref = "8e2ac87eee179912b6f5908e8fc93a7cee779bd5", upgrade = "never", dependencies = FALSE)'

# Fail the build if CAGEr is not the expected version
RUN Rscript -e 'library(CAGEr); stopifnot(as.character(packageVersion("CAGEr")) == "2.19.2", packageVersion("ggplot2") >= "4.0.0")'

CMD ["/bin/bash"]
