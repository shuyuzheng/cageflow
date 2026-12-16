# Overlay on the existing cager_leancage image: only CAGEr (and ggplot2, which CAGEr 2.19.2 requires)
# are updated; all other installed packages stay as they are.
# Build: docker build -t cbgr/cager_leancage_brcage:0.1.0 dockerfiles/cager_brcage
FROM cbgr/cager_leancage:0.4.0

LABEL maintainer="shuyuz@uio.no"

ENV R_REMOTES_NO_ERRORS_FROM_WARNINGS=true

# CAGEr 2.19.2 requires ggplot2 >= 4.0.0 (cager_leancage:0.4.0 has 3.4.4)
RUN Rscript -e 'remotes::install_version("ggplot2", version = "4.0.0", repos = "https://p3m.dev/cran/2025-10-10", upgrade = "never")'

# Commit "bump to 2.19.2" of charles-plessy/CAGEr (cager_leancage:0.4.0 has 2.15.1)
RUN Rscript -e 'remotes::install_github("charles-plessy/CAGEr", ref = "8e2ac87eee179912b6f5908e8fc93a7cee779bd5", upgrade = "never", dependencies = FALSE)'

# Fail the build if CAGEr is not the expected version
RUN Rscript -e 'library(CAGEr); stopifnot(as.character(packageVersion("CAGEr")) == "2.19.2", packageVersion("ggplot2") >= "4.0.0"); print(sessionInfo())'

CMD ["/bin/bash"]
