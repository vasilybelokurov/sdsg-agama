# Installing AGAMA for SDSG (Linux)

This installs a ready-made AGAMA package ("wheel"), so you do **not** need to compile anything.
It takes about 5 minutes, most of it downloading. Windows and macOS: follow [GUIDE.md](GUIDE.md).

**You need:** a 64-bit Intel/AMD PC (`x86_64`) running a Linux distribution with **glibc 2.38
or newer** (Ubuntu 24.04+, Debian 13+, Fedora 39+, openSUSE Leap 15.6+ or Tumbleweed, Arch;
**not** Ubuntu 22.04, Debian 12 or RHEL/Rocky/Alma 9), `curl`, about 3 GB of free disk space
and an internet connection. Tested distributions are listed at the end. ARM Linux (`aarch64`,
e.g. Raspberry Pi) is not supported.

If anything below does not give the expected result, stop and contact the lecturer or a
demonstrator, with a copy of the terminal output.

Check your machine first:

```
uname -m
ldd --version | head -1
```

The first must print `x86_64`; the second must end with a version of `2.38` or higher
(e.g. `ldd (Ubuntu GLIBC 2.39-0ubuntu8) 2.39`).

There are two ways to get the right Python. **Route A (conda)** works on every distribution and
is the one to use if unsure. **Route B (system Python)** skips conda, but works only if your
distribution's Python is 3.12 or 3.13.

---

<!-- begin:conda -->
## Route A: conda (recommended)

### A1. Install Miniforge (a Python distribution)

Skip this step if you already have Miniforge, Miniconda or Anaconda.

```bash
cd ~
curl -L -O https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh
bash Miniforge3-Linux-x86_64.sh -b -p ~/miniforge3
~/miniforge3/bin/conda init bash
eval "$(~/miniforge3/bin/conda shell.bash hook)"
```

`conda init bash` makes `conda` available in every new terminal; if your shell is zsh, also run
`~/miniforge3/bin/conda init zsh`. The last line makes it available in the current terminal.

### A2. Create the course environment

```bash
conda create -y -n sdsg -c conda-forge python=3.12 numpy=2.3 scipy matplotlib pandas requests astropy jupyterlab
conda activate sdsg
```

Your prompt now starts with `(sdsg)`. You need `conda activate sdsg` **every time** you open a
new terminal for this course.

### A3. Install AGAMA

```bash
pip install "https://github.com/vasilybelokurov/galactic-dynamics-tutorial/releases/download/agama-wheels/agama-1.0-cp312-cp312-linux_x86_64.whl"
```

### A4. Test AGAMA

```bash
python -c "import sys, agama; ok = abs(agama.Potential(type='Plummer').potential([1,0,0]) + 0.5**0.5) < 1e-10; print('AGAMA', agama.__version__, '|', sys.executable); print('PASS' if ok else 'FAIL')"
```

The last line must be **PASS**, and the path printed before it must contain `sdsg`.
Now go to [Use it in Jupyter](#use-it-in-jupyter).
<!-- end:conda -->

---

<!-- begin:venv -->
## Route B: system Python and a virtual environment

### B1. Check your Python

```bash
python3 --version
```

It must print `Python 3.12.x` or `Python 3.13.x`. Anything else: use Route A.
You also need the venv module and the OpenMP runtime used by AGAMA (Route A gets both from conda):

| Distribution | Command |
|---|---|
| Debian, Ubuntu | `sudo apt install python3-venv libgomp1` |
| Fedora | `sudo dnf install libgomp` |
| openSUSE | `sudo zypper install libgomp1` |
| Arch | `sudo pacman -S gcc-libs` (usually already installed) |

### B2. Create the environment and install AGAMA

```bash
python3 -m venv ~/sdsg
source ~/sdsg/bin/activate
pip install --upgrade pip
pip install "numpy==2.3.*" scipy matplotlib pandas requests astropy jupyterlab
v=cp$(python -c "import sys; print(f'{sys.version_info.major}{sys.version_info.minor}')")
pip install "https://github.com/vasilybelokurov/galactic-dynamics-tutorial/releases/download/agama-wheels/agama-1.0-$v-$v-linux_x86_64.whl"
```

The `v=...` line picks the wheel that matches your Python (`cp312` or `cp313`).
You need `source ~/sdsg/bin/activate` **every time** you open a new terminal for this course.

### B3. Test AGAMA

```bash
python -c "import sys, agama; ok = abs(agama.Potential(type='Plummer').potential([1,0,0]) + 0.5**0.5) < 1e-10; print('AGAMA', agama.__version__, '|', sys.executable); print('PASS' if ok else 'FAIL')"
```

The last line must be **PASS**, and the path printed before it must contain `sdsg`.
<!-- end:venv -->

---

## Use it in Jupyter

Activate the environment (`conda activate sdsg` for Route A, `source ~/sdsg/bin/activate` for
Route B), then

```
jupyter lab
```

Jupyter opens in your browser. In a new notebook, run `import agama`. If it fails, you started
Jupyter from a different environment: close it, activate `sdsg`, and start it again.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `uname -m` prints `aarch64` | No wheel exists for ARM Linux: contact the lecturer. |
| pip: `... is not a supported wheel on this platform` | Your Python is not 3.12/3.13 or not x86_64: check with `python --version`, or use Route A. |
| `ImportError: ... GLIBC_2.38 not found` | Your glibc is older than 2.38 (e.g. Ubuntu 22.04, Debian 12, Rocky 9): contact the lecturer. |
| `ImportError: libgomp.so.1: cannot open shared object file` | Route B only: install the OpenMP runtime (table in step B1), or use Route A. |
| `conda: command not found` in a new terminal | Run `~/miniforge3/bin/conda init bash` (or `zsh`), then open a new terminal. |
| Anything else | Contact the lecturer or a demonstrator, with a copy of the terminal output. |

**To remove everything later:** Route A: `conda env remove -n sdsg` (and `rm -rf ~/miniforge3`
to remove Miniforge); Route B: `rm -rf ~/sdsg`.

## Tested on

The code blocks of this page are extracted and run word for word by
[`.github/workflows/guide-linux-test.yml`](.github/workflows/guide-linux-test.yml) in fresh
containers, followed by `tests/test_course.py` and `tests/smoke.ipynb`.

<!-- tested-table -->
Run of 2026-12-03 (AGAMA 1.0.161, run 47098017287). PASS means the AGAMA check printed `PASS`,
all 19 checks of `tests/test_course.py` passed and `tests/smoke.ipynb` ran.

| Distribution | glibc | Route A (conda, Python 3.12) | Route B (system Python) |
|---|---|---|---|
| Ubuntu 24.04 | 2.39 | PASS | PASS (3.12) |
| Debian 13 | 2.41 | PASS | PASS (3.13) |
| Fedora 45 | 2.44 | PASS | not applicable (system Python 3.15) |
| Arch Linux | 2.44 | PASS | not tested |
| openSUSE Leap 15.6 | 2.38 | PASS | not tested |
| Ubuntu 22.04, Debian 12, Rocky Linux 9 | 2.34–2.36 | FAIL (`GLIBC_2.38 not found`; earlier run) | — |

---

*About these files:* unlike the Windows and macOS wheels of [GUIDE.md](GUIDE.md), the Linux wheels
are not built in this repository. They are the wheels made for Google Colab by the
[galactic-dynamics-tutorial](https://github.com/vasilybelokurov/galactic-dynamics-tutorial)
repository (`.github/workflows/agama-wheels.yml`): AGAMA commit `f302756` (not `60d8d8b` as on
Windows/macOS), built on Ubuntu 24.04 with GSL linked statically, for any x86-64-v2 CPU. AGAMA is
developed by Eugene Vasiliev ([GitHub](https://github.com/GalacticDynamics-Oxford/Agama);
[Vasiliev 2019, MNRAS 482, 1525](https://doi.org/10.1093/mnras/sty2672)).
