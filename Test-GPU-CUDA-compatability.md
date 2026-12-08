```
# 1. For DIND-enabled instances - run appropriate cuda version to test
docker run -it --rm --runtime=nvidia --privileged -e NVIDIA_VISIBLE_DEVICES=all -e NVIDIA_DRIVER_CAPABILITIES="compute,utility" nvidia/cuda:12.4.1-runtime-rockylinux8 bash
docker run -it --rm --runtime=nvidia --privileged -e NVIDIA_VISIBLE_DEVICES=all -e NVIDIA_DRIVER_CAPABILITIES="compute,utility" nvidia/cuda:11.3.1-runtime-rockylinux8 bash
# And others from https://hub.docker.com/r/nvidia/cuda/tags
# Main requirement - host drivers shall support selected cuda version (can be checked via nvidia-smi)

# 2. Install python
## 2.1 Install micromamba
yum install -y bzip2 && \
mkdir -p /opt/local/mamba && \
cd /opt/local/mamba && \
curl -Ls https://micro.mamba.pm/api/micromamba/linux-64/latest | tar -xvj bin/micromamba && \
export PATH=$PATH:/opt/local/mamba/bin && \
export MAMBA_ROOT_PREFIX=/opt/local/mamba && \
eval "$(micromamba shell hook --shell bash)"

## 2.2 Create micromamba environments with python installation, each one for a specific CUDA version
micromamba create -n torch-test118 python=3.11 -y && \
micromamba create -n torch-test129 python=3.11 -y && \
micromamba create -n torch-test134 python=3.11 -y

# 3. Install pytorch which matches CUDA version. Available options are: https://pytorch.org/get-started/previous-versions/ (choose pip approach)
# For CUDA 11.8:
micromamba run -n torch-test118 pip install torch==2.7.1 torchvision==0.22.1 torchaudio==2.7.1 --index-url https://download.pytorch.org/whl/cu118
# For CUDA 12.9:
micromamba run -n torch-test129 pip install torch==2.8.0 torchvision==0.23.0 torchaudio==2.8.0 --index-url https://download.pytorch.org/whl/cu129
# For CUDA 13.4:
micromamba run -n torch-test134 pip install torch torchvision --index-url https://download.pytorch.org/whl/cu134

# 4. Create a test script which checks if pytorch can use GPUs
cat > t.py <<'EOF'
import torch
print("CUDA available:", torch.cuda.is_available())
print("GPUs count:", torch.cuda.device_count())
print("First GPU model:", torch.cuda.get_device_name(0))
print("PyTorch CUDA Version:", torch.version.cuda)
EOF

# 5. Execute tests
# - shall report drivers and max CUDA version
nvidia-smi
# - shall report 4 lines for each environment: True/False - if cuda is available, Number of GPUs, First GPU model, Version of PyTorch CUDA
micromamba activate torch-test118 && python t.py
micromamba activate torch-test129 && python t.py
micromamba activate torch-test134 && python t.py
```