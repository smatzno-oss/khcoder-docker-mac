FROM ubuntu:20.04
ENV DEBCONF_NOWARNINGS=yes
ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update
RUN apt-get install -y x11-apps \
      language-pack-ja-base \
      language-pack-ja \
      fonts-noto-cjk \
      fonts-noto-color-emoji \
      supervisor \
      gosu \
      default-jre default-jdk \
      libcurl4-openssl-dev libssl-dev \
      libfontconfig1-dev \
      libnode-dev libmagick++-dev libharfbuzz-dev libfribidi-dev \
      mecab mecab-ipadic-utf8 libmecab-dev \
      make \
      cpanminus \
      fonts-ipafont-gothic             \
      libmysqlclient-dev default-mysql-client \
      libalgorithm-naivebayes-perl     \
      libclass-accessor-lite-perl      \
      libcryptx-perl                   \
      libdbd-csv-perl                  \
      libdbd-mysql-perl                \
      libdbi-perl                      \
      libexcel-writer-xlsx-perl        \
      libextutils-config-perl          \
      libextutils-helpers-perl         \
      libextutils-installpaths-perl    \
      libfile-bom-perl                 \
      libfile-copy-recursive-perl      \
      libgraphics-colorutils-perl      \
      libgsl-dev                       \
      libjcode-perl                    \
      liblingua-sentence-perl          \
      libmodule-build-tiny-perl        \
      libnet-telnet-perl               \
      libproc-background-perl          \
      libspreadsheet-parseexcel-perl   \
      libstatistics-distributions-perl \
      libstatistics-lite-perl          \
      libtest-requires-perl            \
      libtext-diff-perl                \
      libunicode-escape-perl           \
      libxml-twig-perl                 \
      libxml2-dev                      \
      libyaml-perl                     \
      perl-tk                          \
      r-base-core                      \
      r-cran-ade4                      \
      r-cran-amap                      \
      r-cran-cairo                     \
      r-cran-cluster                   \
      r-cran-codetools                 \
      r-cran-colorspace                \
      r-cran-dichromat                 \
      r-cran-foreign                   \
      r-cran-ggdendro                  \
      r-cran-ggsci                     \
      r-cran-gtable                    \
      r-cran-igraph                    \
      r-cran-kernsmooth                \
      r-cran-lattice                   \
      r-cran-maptools                  \
      r-cran-mass                      \
      r-cran-matrix                    \
      r-cran-mgcv                      \
      r-cran-munsell                   \
      r-cran-nlme                      \
      r-cran-nnet                      \
      r-cran-permute                   \
      r-cran-pheatmap                  \
      r-cran-plyr                      \
      r-cran-proto                     \
      r-cran-rcolorbrewer              \
      r-cran-rcpp                      \
      r-cran-reshape2                  \
      r-cran-rgl                       \
      r-cran-rpart                     \
      r-cran-scales                    \
      r-cran-scatterplot3d             \
      r-cran-slam                      \
      r-cran-sp                        \
      r-cran-spatial                   \
      r-cran-stringr                   \
      r-cran-survival                  \
      r-cran-tm                        \
      r-cran-vegan                     \
      r-cran-wordcloud                 \
      imagemagick \
      libimage-magick-perl \
      vim-nox \
      git curl xz-utils file sudo \
    && apt-get clean \
    && rm -rf /var/cache/apt/archives/* \
    && rm -rf /var/lib/apt/lists/*
RUN update-locale LANG=ja_JP.UTF-8

COPY mecabrc /etc/mecabrc
RUN cpanm Lingua::JA::Regular::Unicode Statistics::ChisqIndep

# R 3.6.3 互換リポジトリ（Posit スナップショット）から proxy, ggnetwork 等を導入
RUN Rscript -e 'options(repos = c(CRAN = "https://packagemanager.posit.co/cran/2020-12-31")); \
    install.packages("proxy", dependencies = FALSE); \
    install.packages(c("som", "topicmodels", "ggnetwork"), dependencies = TRUE)'
    
RUN cpanm DOY/Spreadsheet-ParseXLSX-0.17.tar.gz
RUN Rscript -e 'install.packages("http://cran.r-project.org/src/contrib/Archive/ggplot2/ggplot2_2.2.1.tar.gz", repos=NULL, type="source")'

COPY entrypoint.sh /

# mecab-ipadic-neologd のクローンとインストール（-y で確認スキップ、-n で最新辞書取得）
RUN git clone --depth 1 https://github.com/neologd/mecab-ipadic-neologd.git /tmp/mecab-ipadic-neologd \
    && /tmp/mecab-ipadic-neologd/bin/install-mecab-ipadic-neologd -n -y \
    && rm -rf /tmp/mecab-ipadic-neologd

# 医療用カスタム辞書（3種）のコピーと mecabrc への登録（dicdir も NEologd に変更）
COPY medicaldics /usr/local/share/mecab/dic/medicaldics
RUN NEOLOGD_DIR=$(mecab-config --dicdir)/mecab-ipadic-neologd && \
    for f in $(find / -name "mecabrc" 2>/dev/null); do \
      sed -i "s|^dicdir[[:space:]]*=.*|dicdir = ${NEOLOGD_DIR}|" "$f" && \
      sed -i '/^userdic[[:space:]]*=/d' "$f" && \
      echo "userdic = /usr/local/share/mecab/dic/medicaldics/comejisyo_kh.dic,/usr/local/share/mecab/dic/medicaldics/hyakuyaku_kh.dic,/usr/local/share/mecab/dic/medicaldics/manbyo_kh.dic" >> "$f"; \
    done
    
CMD ["/entrypoint.sh"]
