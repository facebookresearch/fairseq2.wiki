## Prerequisite

<details>
<summary>1. GitHub SSH Key</summary>

> Since we do git clone via ssh, please follow [this instruction](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) to have your github ssh key configured.
> In the `~/.ssh/config`, you should have some thing as shown below.

```
Host *
  IgnoreUnknown UseKeychain
  AddKeysToAgent yes
  UseKeychain yes
  IdentityFile ~/.ssh/<YOUR_PRIVATE_KEY>
```

</details>

<details>
<summary>2. Conda</summary>


Verify that you have conda on your server:

```bash
conda --version
```

Otherwise, please install [miniconda](https://docs.anaconda.com/miniconda/).

```bash
# install miniconda
mkdir -p ~/miniconda3
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O ~/miniconda3/miniconda.sh
bash ~/miniconda3/miniconda.sh -b -u -p ~/miniconda3
rm ~/miniconda3/miniconda.sh

# initialize conda
source ~/miniconda3/bin/activate
conda init --all

# verify conda installation
conda --version

# update solver
# https://www.anaconda.com/blog/a-faster-conda-for-a-growing-community
conda update -n base conda
conda install -n base conda-libmamba-solver
conda config --set solver libmamba
```

</details>

## Installation

```bash
git clone git@github.com:facebookresearch/fairseq2.git
# install fairseq2 and fairseq2-ext without apex
fairseq2/tools/install_basic.sh <ENV_NAME> --skip-apex
# install fairseq2 and fairseq2-ext with apex (default, this can take a while)
fairseq2/tools/install_basic.sh <ENV_NAME>
```

<details>
<summary>The universal installation script <a href="tools/install_basic.sh">install_basic.sh</a> is a one-step installation script</summary>

- It creates a new `$env_path` directory
- It puts a Conda environment under it, e.g. `$env_path/conda`
  - a symlink `$default_conda_dir/envs/<ENV_NAME>` will point to `$env_path/conda`
- It installs fairseq2 and fairseq2-ext in editable mode
- It installs apex (optionally if you don't do `--skip-apex`)
  - Note that installing APEX requires compilation of CUDA kernels which can take a while.

</details>

### Verify your installation

If everything goes well, you should be able to see a new conda env (by default, it's named `fairseq2`), import fairseq2, and use fairseq2 CLI:

```bash
$ conda run -n fairseq2 --live-stream fairseq2 assets show gsm8k_sft
gsm8k_sft
  source          : 'package:fairseq2.assets.cards'
  dataset_family  : 'generic_instruction'
  data            : '../../../../../data/gsm8k/sft'
```