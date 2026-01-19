FROM registry.cn-shanghai.aliyuncs.com/insi-tech/flagperf-runtime:3.3.0.4-torch2.4-py310-ubuntu22.04-amd64
ENV PATH=$PATH:/opt/conda/bin
RUN /bin/bash -c alias python3=python
RUN /bin/bash -c alias pip3=pip
RUN /bin/bash -c "pip3 config set global.index-url  https://pypi.tuna.tsinghua.edu.cn/simple"
RUN /bin/bash -c "uname -a"
RUN apt-get update
RUN pip3 install loguru
RUN pip3 install schedule
RUN pip3 install argparse
RUN pip3 install pyyaml
ENV HCCL_FAST_WRITE_BACK=1
ENV HCCL_EARLY_WRITE_BACK=15
ENV HCCL_P2P_LEVEL=SYS
ENV HCCL_NET_GDR_LEVEL=SYS
ENV HCCL_CROSS_NIC=1
