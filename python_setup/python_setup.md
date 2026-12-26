# Setting Up Python Virtual Environment

Run the following commands one by one.

```shell
sudo apt install -y python3
sudo apt install -y python3-dev
sudo apt install -y python3-venv
sudo apt install -y python3-pip
sudo apt install -y python3-setuptools
```

Install manim requirements.

```shell
sudo apt install -y build-essential
sudo apt install -y pkg-config
sudo apt install -y libcairo2-dev
sudo apt install -y libpango1.0-dev
sudo apt install -y ffmpeg
```

Check pip3 version to verify pip3 installation.

```shell
pip3 --version
```

Verify Python Virtual Environment installation with the following command.

```shell
python3 -m venv --help
```

Navigate to the folder where you want to setup virtual environment e.g., `~/aamir/clouds`.

```shell
cd ~/aamir/clouds
python3 -m venv .venv
source .venv/bin/activate
```

Upgrade pip, setuptools, and wheel.

```shell
pip install --upgrade pip setuptools wheel
```

Install packages as given below.

```shell
pip install numpy
```

Common packages are

1. numpy
2. scipy
3. sympy
4. matplotlib
5. pandas
6. notebook
7. plotly
8. seaborn
9. manim
10. packmol
11. moltemplate

Keep updating the requirements.

```shell
pip freeze > ~/aamir/clouds/.requirements.txt
```

