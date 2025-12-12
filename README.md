# WindNinja CFD on JASMIN (UK Environmental Science HPC)

This is the workflow I used to get WindNinja with the **Momentum (CFD) Solver** running on an HPC environment (without sudo permissions). 

First I tried installing openfoam with mamba but this caused some incompatibilities with the openfoam installation not being detected when compiling WindNinja. Not 100% sure why but there were also some incompatibilities and different naming syntaxes in OpenFOAM v24xx. Instead I used a **Container (Apptainer/Singularity)** as recommended in the WindNinja documentation which I missed initially: https://github.com/firelab/windninja/wiki/Building-WindNinja-with-Docker-and-Using-it-in-a-HPC-Environment

However, I couldn't follow the exact steps on their tutorial on my **windows** laptop. Below are the steps that worked for me:

## 1. Prerequisites

* **Local Machine:** Docker Desktop installed (Windows/Mac/Linux).
* **HPC:** `apptainer` (or `singularity`) installed. I used [micromamba](https://mamba.readthedocs.io/en/latest/user_guide/micromamba.html) to install as it is not available as a module on JASMIN.
* **Storage:** Approx 2GB for the container image.

---

## 2. Build the Image Locally

Because the HPC has restricted internet access and storage quotas in `/tmp`, we build the image locally and transfer it.

**On your Local Machine (Git Bash / Terminal):**

1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/firelab/windninja.git](https://github.com/firelab/windninja.git)
    cd windninja
    ```

2.  **Fix Windows Line Endings (Critical step for Windows users):**
    The Dockerfile scripts fail if they contain Windows CRLF line endings. Run this in Git Bash:
    ```bash
    sed -i 's/\r$//' scripts/build_deps_docker.sh
    ```

3.  **Build the Docker Image:**
    *Note: This takes 30-60 minutes as it compiles GDAL and OpenFOAM from source.*
    ```bash
    docker build -t windninja:latest .
    ```

4.  **Export to File:**
    Save the built image to a portable tarball.
    ```bash
    docker save windninja:latest -o windninja.tar
    ```

---

## 3. Transfer and Convert on HPC

1.  **Upload:** Transfer `windninja.tar` to your project directory on the HPC, e.g.
    ```bash
    scp windninja.tar user@xfer-vm-01.jasmin.ac.uk:/path/to/project/
    ```

2.  **Convert to SIF (The "Disk Quota" Fix):**
    We must use a local temporary directory to avoid crashing the HPC's restricted `/tmp` folder during conversion.

    ```bash
    # Create local temp dirs
    mkdir -p ./my_tmp ./my_cache
    
    # Set variables to force Apptainer to use them
    export APPTAINER_TMPDIR=$(pwd)/my_tmp
    export APPTAINER_CACHEDIR=$(pwd)/my_cache
    
    # Build the SIF file
    apptainer build windninja.sif docker-archive://windninja.tar
    ```

---

## 4. Run the Simulation

To run the CFD solver successfully, the command must:
1.  **Bind Paths:** Map the current directory (`$PWD`) to `/data` inside the container.
2.  **Clean Environment:** Use `--cleanenv` so HPC modules don't conflict with container libraries.
3.  **Source OpenFOAM:** Manually source the OpenFOAM environment inside the container before triggering WindNinja.

### Example Submission Script (`run_windninja.sh`)

```bash
#!/bin/bash
#SBATCH --job-name=windninja_cfd
#SBATCH --time=01:00:00
#SBATCH --cpus-per-task=1
#SBATCH --mem=8G

# 1. Define Image Path
IMAGE="$HOME/windninja_hpc/windninja.sif"

# 2. Create Output Directory (WindNinja won't create it for you)
mkdir -p test_output_momentum

# 3. Run Simulation
# Note: All file paths must start with /data/ because of the bind mount.

apptainer exec --cleanenv \
  --bind "$PWD":/data \
  --pwd /data \
  "$IMAGE" \
  /bin/bash -c "source /opt/openfoam8/etc/bashrc; WindNinja_cli \
    --initialization_method=griddedInitialization \
    --elevation_file='test_inputs/test_dem.tif' \
    --input_speed_grid='test_inputs/test_speed.asc' \
    --input_dir_grid='test_inputs/test_dir.asc' \
    --input_speed_units=mps \
    --input_wind_height=10 \
    --units_input_wind_height=m \
    --output_path='/data/test_output_momentum' \
    --write_ascii_output=true \
    --mesh_resolution=100 \
    --units_mesh_resolution=m \
    --output_wind_height=10 \
    --units_output_wind_height=m \
    --vegetation=grass \
    --momentum_flag=true \
    --number_of_iterations=500 \
    --diurnal_winds=true \
    --uni_cloud_cover=0.0 \
    --cloud_cover_units=fraction \
    --year=2017 --month=10 --day=16 --hour=12 --minute=00 \
    --time_zone='Europe/London' \
    --uni_air_temp=288 --air_temp_units=K"
```


## update:

added a wrapper for apptainer etc so now in new terminal you can just run

```python
~/windninja_hpc/windninja_run base_momentum.cfg
```


where base_momentum is a generic config file, e.g.

```bash
# ======================================================
# WindNinja Configuration: Momentum (CFD) Base Settings
# ======================================================

# --- Basic IO ---
# Note: output_path can be overridden on the command line
write_ascii_output = true
output_path = test_output_configfile

# --- Mesh Settings ---
mesh_resolution = 100
units_mesh_resolution = m
output_wind_height = 10
units_output_wind_height = m

# --- Physics / Momentum Solver ---
momentum_flag = true
number_of_iterations = 500
vegetation = grass

# --- Diurnal Settings ---
diurnal_winds = true
time_zone = Europe/London
year = 2017
month = 10
day = 16
hour = 12
minute = 00

# --- Environmental ---
uni_cloud_cover = 0.0
cloud_cover_units = fraction
uni_air_temp = 288
air_temp_units = K

# --- Inputs (Adjust these per project) ---
elevation_file = test_inputs/test_dem.tif
initialization_method = griddedInitialization
input_speed_grid = test_inputs/test_speed.asc
input_dir_grid = test_inputs/test_dir.asc
input_speed_units = mps
input_wind_height = 10
units_input_wind_height = m
```