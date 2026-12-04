FROM nfcore/base@sha256:ec9af8615a0030e43c8c26027dc4348e6d339c78cc368477338c84eceb136fc6
LABEL authors="phil@lifebit.ai" \
      description="Docker image containing base requirements for differential expression analysis with deseq2"

COPY environment.yml /
RUN conda env create -f /environment.yml && conda clean -a
ENV PATH /opt/conda/envs/dean/bin:$PATH