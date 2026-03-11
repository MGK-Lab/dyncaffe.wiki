This page explains how to install and run the serial version of **Dynamic CA-ffé** on your system.  
Two installation methods are provided depending on your operating system.

- [Windows Installation](#windows-installation)
- [Linux Installation](#linux-installation)

---

# Windows Installation

Follow the steps below on Windows.

## 1. Download the Repository

1. Go to the main GitHub repository.
2. Click **Code → Download ZIP**.
3. Extract the ZIP file to a directory on your computer.

For example:

```bash
C:\dyncaffe\
```

## 2. Install Miniconda

Dynamic CA-ffé uses a Python environment managed by **Conda**.

1. Download **[Miniconda](https://www.anaconda.com/docs/getting-started/miniconda/install#windows-installation)**.

2. Run the installer and follow the default installation steps.

3. After installation, open **Anaconda Prompt**.


## 3. Create the Python Environment

Navigate to the folder containing the repository and create the environment using the provided YML file.

```bash
cd C:\dyncaffe
conda env create -f dyncaffe_conda_env.yml
```

## 4. Activate the Environment

Activate the environment before running the code.

```bash
conda activate dyncaffe
```

Once activated, the environment is ready to run the model.

## 5. Run a test

To verify that the installation was successful, run the following test example:

```bash
python run_caffe_serial.py
```

Each time you want to use Dynamic CA-ffé, simply activate the environment. Then you can go ahead and run your created model.

---

# Linux Installation

Follow the steps below on a Linux/Debian-based system.

## 1. Download the Repository

1. Go to the main GitHub repository.  
2. Click **Code → Download ZIP** or clone the repository using Git:

```bash
git clone https://github.com/MGK-Lab/dyncaffe.git
```
3. Navigate to the repository folder:

```bash
cd ~/dyncaffe
```

## 2. Install Miniconda

Dynamic CA-ffé uses a Python environment managed by Conda.

1. Download the Linux Miniconda installer:

```bash
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
```

2. Run the installer:

```bash
bash Miniconda3-latest-Linux-x86_64.sh
```

Follow the prompts and accept the default options. After installation, restart your terminal.

## 3. Create the Python Environment

In the repository folder, create the environment from the provided YML file:

```bash
conda env create -f dyncaffe_conda_env.yml
```

## 4. Install C++ Dependencies

You need to have administrative access to install the package below

```bash
sudo apt update
sudo apt install build-essential
bash build_linux.sh
```

## 5. Activate the Environment

Activate the environment before running any scripts:

```bash
conda activate dyncaffe
```

Once activated, your environment is ready to run Dynamic CA-ffé.

## 6. Run a Test

Verify the installation by running a test example:

```bash
python run_caffe_parallel.py
```

Each time you want to use Dynamic CA-ffé, activate the environment first, then run your Python scripts as required.
