# Setup guide: Python, Jupyter, and OpenMC

Nuclear Engineering and Monte Carlo Simulation  

## 1. Install Python and Jupyter

Download **Miniforge** from the [official installer page](https://conda-forge.org/download/). Choose your operating system and processor architecture.

- **Windows:** run the Windows installer and keep the Start-menu shortcuts. Open **Miniforge Prompt** afterward.
- **macOS/Linux:** follow the installer instructions. When the shell installer asks whether to initialize Conda, answer **yes**, then close and reopen the terminal. If initialization was skipped, see the troubleshooting table.
- **Apple Silicon Macs:** choose the ARM64 Miniforge installer for ordinary Python work. Part 2 creates a separate Intel-compatible OpenMC environment.

In Miniforge Prompt on Windows, or Terminal on macOS/Linux, run these commands one at a time:

```text
conda create -n nuclear -c conda-forge python=3.12 numpy matplotlib jupyterlab ipykernel
conda activate nuclear
jupyter lab
```

Confirm the package installation when asked. A browser tab should open. If it does not, copy the full local URL printed in the terminal into your browser, including its token.

Upload your `.ipynb` files using JupyterLab's upload button, then open them and run cells from top to bottom with **Shift + Enter**. Leave the terminal running while using Jupyter.

To return another day:

```text
conda activate nuclear
jupyter lab
```

If an exercise contains `____`, fill the blanks before running it; those are intentional student tasks.

## 2. Install OpenMC: choose your operating system

We use a separate environment named **nuclear-openmc** for these lessons. It includes the Python tools too, so it can run the earlier notebooks. Create it once; afterward, only activate it.

### Windows: install inside Ubuntu/WSL

OpenMC's supported course route on Windows is Linux through **WSL 2**, not installation into the native Windows Python environment.

1. Open **PowerShell as Administrator** and run:

   ```powershell
   wsl --install
   ```

2. Restart if requested. Open **Ubuntu** from the Start menu and finish creating your Linux username and password. Password characters do not appear while typing.

3. In PowerShell, check the installation:

   ```powershell
   wsl --list --verbose
   ```

   Ubuntu should show version **2**. If it shows version 1, follow [Microsoft's WSL installation instructions](https://learn.microsoft.com/en-us/windows/wsl/install) to convert that distribution to WSL 2.

4. Open **Ubuntu**. Install the download utilities, then download and run the Linux Miniforge installer:

   ```bash
   sudo apt update
   sudo apt install -y curl ca-certificates bzip2 xz-utils
   curl -fL -o Miniforge3.sh "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-$(uname -m).sh"
   bash Miniforge3.sh
   ```

   Accept the license, use the proposed installation location, and answer **yes** to Conda initialization. Close and reopen Ubuntu.

5. Inside Ubuntu, create the environment:

   ```bash
   conda create -n nuclear-openmc -c conda-forge --strict-channel-priority python=3.12 openmc numpy matplotlib jupyterlab ipykernel
   conda activate nuclear-openmc
   ```

Your native Windows and Ubuntu Conda installations are separate. OpenMC commands, data downloads, and Jupyter for OpenMC must run **inside Ubuntu**.

The installer command detects x86-64 versus ARM64 Linux. If Conda cannot find an OpenMC package for your architecture, send the error to your instructor; do not install a different architecture's Linux binary manually.

### Linux and Intel Macs

With Miniforge installed and initialized, open Terminal and run:

```bash
conda create -n nuclear-openmc -c conda-forge --strict-channel-priority python=3.12 openmc numpy matplotlib jupyterlab ipykernel
conda activate nuclear-openmc
```

### Apple Silicon Macs: M-series chips

The OpenMC quick-install guide currently specifies an **osx-64** environment for Apple Silicon. Use a new environment rather than mixing Intel and ARM packages in the earlier `nuclear` environment.

Intel executables require **Rosetta 2**. If it is not installed, follow [Apple's Rosetta instructions](https://support.apple.com/en-us/102527); you can also run this command in Terminal and review the license prompt:

```bash
softwareupdate --install-rosetta
```

Then create the environment:

```bash
conda create -n nuclear-openmc --platform osx-64 -c conda-forge --strict-channel-priority python=3.12 openmc numpy matplotlib jupyterlab ipykernel
conda activate nuclear-openmc
```

If Conda reports that this environment already exists, do not delete it blindly. Check `conda env list` and ask your instructor whether it was created for the correct platform.

### If you cannot use WSL

Ask your instructor about a university Linux machine or another supported setup. **Docker is optional, not a guaranteed workaround:** Docker Desktop on Windows commonly uses WSL 2 itself, and alternative backends have their own requirements.

The [official OpenMC installation guide](https://docs.openmc.org/en/stable/quickinstall.html) also describes Docker. An instructor preparing a Docker route should select and test a specific image tag, install JupyterLab explicitly if missing, mount a persistent working folder, and verify the chosen data library and its path. Do not assume an image includes JupyterLab or the same ENDF/B-VIII.0 library used below. This guide's remaining commands use the Conda/WSL route.

## 3. Download the official nuclear-data library

Use the regular **ENDF/B-VIII.0 HDF5 library** from OpenMC. There is no separate course-library download.

- [Official OpenMC data page](https://openmc.org/data/): choose **Official Data Libraries → ENDF/B-VIII.0**.
- [Direct ENDF/B-VIII.0 archive download](https://anl.box.com/shared/static/uhbxlrx7hvxqw27psymfbhi7bx7s6u6a.xz).

The compressed archive was approximately **3.38 GB** when checked on 23 November 2026. Extraction requires substantially more space, and the archive also remains on disk. Check free space first and allow time for both download and extraction. The library contains neutron, photon, and thermal-scattering data; later depletion exercises may additionally require a separate depletion-chain file.

Run the following inside **Ubuntu on Windows**, or Terminal on **macOS/Linux**:

```bash
conda activate nuclear-openmc
mkdir -p "$HOME/openmc-data"
cd "$HOME/openmc-data"
curl -fL --retry 3 -o endfb80.tar.xz "https://anl.box.com/shared/static/uhbxlrx7hvxqw27psymfbhi7bx7s6u6a.xz"
```

Wait for the download to finish successfully before continuing. If interrupted, you can try resuming it:

```bash
curl -fL --retry 3 -C - -o endfb80.tar.xz "https://anl.box.com/shared/static/uhbxlrx7hvxqw27psymfbhi7bx7s6u6a.xz"
```

If the server refuses a resume request, rerun the original command without `-C -` to download from the beginning.

Extract it:

```bash
tar -xf endfb80.tar.xz
```

Confirm that the expected index file exists:

```bash
ls "$HOME/openmc-data/endfb-viii.0-hdf5/cross_sections.xml"
```

If the direct URL ever changes, use the official data page to obtain the current **ENDF/B-VIII.0 HDF5** archive. Do not substitute raw ENDF evaluation files: they require processing before OpenMC can use them.

### Save the data path permanently for this environment

Use Conda's environment-variable settings. This works with Bash and Zsh and avoids editing `.bashrc` or `.zshrc`:

```bash
conda env config vars set OPENMC_CROSS_SECTIONS="$HOME/openmc-data/endfb-viii.0-hdf5/cross_sections.xml"
conda deactivate
conda activate nuclear-openmc
```

Verify it:

```bash
python -c "import os; from pathlib import Path; p = Path(os.environ['OPENMC_CROSS_SECTIONS']); print(p); print('Index exists:', p.is_file())"
```

You should see the full file path and `Index exists: True`. Conda restores this path whenever you activate `nuclear-openmc`. If you later move the data folder, repeat the variable-setting command with its new location.

The XML file is an index; keep the extracted HDF5 data files with it. Copying only `cross_sections.xml` is insufficient.

## 4. Start Jupyter in the OpenMC environment

Run these commands in Ubuntu on Windows, or Terminal on macOS/Linux:

```bash
conda activate nuclear-openmc
mkdir -p "$HOME/nuclear-course"
cd "$HOME/nuclear-course"
python -m ipykernel install --user --name nuclear-openmc --display-name "Python (OpenMC)"
jupyter lab --no-browser
```

Copy the actual `http://localhost:...` or `http://127.0.0.1:...` URL printed in the terminal into your browser. Include the token. The port is commonly 8888, but may differ if another server is running.

Upload the course notebooks into JupyterLab. On Windows, the browser's upload dialog can select files from Windows folders, even though Jupyter runs in Ubuntu. Windows files are also accessible from Ubuntu under `/mnt/c/Users/`.

Select the **Python (OpenMC)** kernel. If Jupyter was already open before you set the data path, stop that server and restart it from the reactivated environment.

For later sessions, you only need:

```bash
conda activate nuclear-openmc
cd "$HOME/nuclear-course"
jupyter lab --no-browser
```

## 5. Check that the installation works

### Check Python, the executable, and the data index

Run this in a new notebook using the **Python (OpenMC)** kernel:

```python
import os
import sys
import shutil
from pathlib import Path
import openmc

print("Python:", sys.executable)
print("OpenMC version:", openmc.__version__)
print("OpenMC executable:", shutil.which("openmc"))

data_path = os.environ.get("OPENMC_CROSS_SECTIONS")
print("Data index:", data_path)

assert shutil.which("openmc") is not None, "OpenMC executable not found"
assert data_path, "OPENMC_CROSS_SECTIONS is not set"
assert Path(data_path).is_file(), "The data index does not exist at this path"

print("Initial checks passed.")
```

## 6. Troubleshooting

| What you see | What to check or do |
|---|---|
| `conda: command not found` | On native Windows, use Miniforge Prompt. On Linux/WSL/macOS, initialize the installed Conda for your shell and reopen the terminal. With the default location: `~/miniforge3/bin/conda init bash` for Bash, or `~/miniforge3/bin/conda init zsh` for Zsh. |
| `No module named openmc` | Activate `nuclear-openmc`, start Jupyter from it, and select Python (OpenMC). If the import also fails in that environment's terminal, check whether installation completed. |
| OpenMC executable is missing | The Python package alone is insufficient. Use the Conda OpenMC installation in Part 2. On Windows, check that you are in Ubuntu. |
| Conda cannot solve the environment or find a package | Check the operating system and architecture. Apple Silicon uses the separate osx-64 route above. Send the full solver error to your instructor. |
| `Bad CPU type in executable` on an Apple Silicon Mac | Check that Rosetta is installed and that the OpenMC environment was created for osx-64. |
| `OPENMC_CROSS_SECTIONS` is missing or wrong | Repeat Part 3's environment-variable step, reactivate the environment, then restart Jupyter. |
| The XML exists, but an HDF5 file cannot be opened | Check that extraction finished and the data files have not been moved away from their indexed locations. |
| A nuclide or thermal-scattering table is missing | Verify that you selected the intended full library. A full evaluated library still does not contain every possible isotope or material. Send the missing name to your instructor. |
| No cross-section data at the requested temperature | Check the requested material temperature and the temperatures available in the library. Ask your instructor about interpolation or additional data. |
| `curl: command not found` on Ubuntu | Run `sudo apt install curl`. macOS normally includes curl. |
| Download/extraction fails | Check available disk space, internet access, and whether the archive finished downloading. Re-download if it is incomplete. |
| Browser cannot connect | Leave the terminal running and use the exact local URL it prints. If the port changed, use the new one. |
| Jupyter opens but the wrong Python is used | Select Python (OpenMC); print `sys.executable` to check the interpreter. |
| Runs are slow | Check particle count, thread count, first-run data loading, and available memory. Use a small setup test first; do not assume every slowdown is normal. |
| `NameError` involving `____` in a teaching notebook | Complete the exercise blanks before running that cell. |

When asking for help, include your operating system, the command or cell you ran, and the **full error message**. For notebook problems, also include the printed Python path and OpenMC version. Do not send Jupyter access tokens.

## Official references

- [Miniforge downloads](https://conda-forge.org/download/)
- [Miniforge installation instructions](https://github.com/conda-forge/miniforge)
- [Microsoft WSL installation](https://learn.microsoft.com/en-us/windows/wsl/install)
- [Apple Rosetta guidance](https://support.apple.com/en-us/102527)
- [OpenMC quick installation](https://docs.openmc.org/en/stable/quickinstall.html)
- [Official OpenMC nuclear-data libraries](https://openmc.org/data/)
- [OpenMC data configuration](https://docs.openmc.org/en/stable/usersguide/data.html)
- [OpenMC material and thermal-scattering setup](https://docs.openmc.org/en/stable/usersguide/materials.html)
- [Conda environment variables](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#setting-environment-variables)

Download links were checked on 23 November 2026. Installation details can change; consult the official references if a package or platform requirement changes.
