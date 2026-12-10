## Recipes

This repo provides sample recipes to test the pipeline and cloud connections under the [recipes](../docs/recipes) folder:
* `tp-base`: contains the base recipe to provision TIBCO Platform.
* `controlplane`: contains the recipe to provision TIBCO® Control Plane.
* `k8s`: contains the recipe to provision Kubernetes clusters.

## Run the Platform Provisioner in headless mode with Docker container

The platform-provisioner can be run in headless mode with a Docker container. The Docker container contains all the necessary tools to run the pipeline scripts.
The `platform-provisioner.sh` script creates a Docker container and runs the pipeline scripts with a given recipe.

By default, `platform-provisioner.sh` pulls charts from the public Helm repository (`tibcosoftware.github.io/platform-provisioner`) and uses the public runtime image (`ghcr.io/tibcosoftware/platform-provisioner/platform-provisioner:latest`). No `GITHUB_TOKEN` is required unless a specific recipe accesses a private GitHub repository.

### Prerequisite

* Docker installed
* Bash shell

### Run the Platform Provisioner

From the project root directory, run:
```bash
unset PIPELINE_CHART_REPO
export PIPELINE_INPUT_RECIPE="tests/e2e/test-container-binaries.yaml"
./dev/platform-provisioner.sh
```

### Test local chart changes

To mount your local `charts/` directory directly into the container instead of pulling charts remotely, run `platform-provisioner-test.sh` from the `dev/` directory:
```bash
cd dev
export PIPELINE_DOCKER_IMAGE="ghcr.io/tibcosoftware/platform-provisioner/platform-provisioner:latest"
export PIPELINE_INPUT_RECIPE="../tests/e2e/test-container-binaries.yaml"
./platform-provisioner-test.sh
```
> If you have built the `platform-provisioner:latest` image locally using [docker/build.sh](../docker/build.sh), you can omit `PIPELINE_DOCKER_IMAGE`.

## Run the Platform Provisioner with Tekton pipeline and UI

The platform-provisioner can also be run on a Kubernetes cluster with Tekton installed.
In this mode, recipes and pipelines are scheduled by Tekton and executed inside the target Kubernetes cluster.

### Prerequisite

* Docker installed
* Bash shell
* A running Kubernetes cluster (e.g., Docker Desktop Kubernetes)
* `kubectl` installed
* `helm` installed
* `yq` version 4.40+ installed (optional, used by `platform-provisioner-pipelinerun.sh` to auto-detect `PIPELINE_NAME` from `.kind`)

### Install Tekton, Platform Provisioner UI, and Tekton Dashboard

By default, `platform-provisioner-install.sh` uses the public chart repositories (`https://tibcosoftware.github.io/platform-provisioner` and `https://tibcosoftware.github.io/platform-provisioner-ui`), installs **Platform Provisioner UI** (`PIPELINE_SKIP_PROVISIONER_UI=false`), and skips **Tekton Dashboard** (`PIPELINE_SKIP_TEKTON_DASHBOARD=true`).

To install both Platform Provisioner UI (exposed on `http://localhost:8080` via `LoadBalancer`) and Tekton Dashboard from the project root directory:
```bash
unset PLATFORM_PROVISIONER_PIPELINE_REPO
export PIPELINE_SKIP_TEKTON_DASHBOARD=false
export PIPELINE_GUI_SERVICE_PORT=8080
export PIPELINE_GUI_SERVICE_TYPE=LoadBalancer
./dev/platform-provisioner-install.sh
```
> If you only want Tekton Dashboard without Platform Provisioner UI, set `export PIPELINE_SKIP_PROVISIONER_UI=true`.

After the installation:
* **Platform Provisioner UI**: open http://localhost:8080 directly (no `port-forward` required when using `LoadBalancer` on Docker Desktop Kubernetes).
* **Tekton Dashboard**: port-forward it to another local port (e.g., `9097`) to avoid conflicting with port `8080`:
  ```bash
  kubectl port-forward -n tekton-pipelines service/tekton-dashboard 9097:9097
  ```
  Then open http://localhost:9097.

### Submit a PipelineRun via CLI

From the project root directory, run:
```bash
export PIPELINE_INPUT_RECIPE="tests/e2e/test-container-binaries-on-prem.yaml"
./dev/platform-provisioner-pipelinerun.sh
```

You can view the running PipelineRun in Tekton Dashboard (http://localhost:9097) by clicking **PipelineRuns** on the left, or manage recipes and runs from Platform Provisioner UI (http://localhost:8080).
