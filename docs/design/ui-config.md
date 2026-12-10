# Platform Provisioner UI Configuration Format

The Platform Provisioner UI menu and pipeline form configurations are defined in the [provisioner-config-local](../../charts/provisioner-config-local) Helm chart under `charts/provisioner-config-local/config/`.
During installation, [templates/config.yaml](../../charts/provisioner-config-local/templates/config.yaml) packages all files in `config/*` into a Kubernetes ConfigMap (`provisioner-config-local-config`) consumed by `platform-provisioner-ui`.

> Version notes below (e.g., `platform-provisioner-ui v3.1.x+`) refer to the minimum `platform-provisioner-ui` release that supports each feature.

## Top Menu Configuration: `menuContent.yaml`

* Real configuration: [charts/provisioner-config-local/config/menuContent.yaml](../../charts/provisioner-config-local/config/menuContent.yaml)

### 1. Define the menu items in the top navigation bar

- [x] Unlimited nested submenu levels via `items:`
- [x] Menu label via `label: "Prepare"`
- [x] Internal route link via `url: "/status"`
- [x] External link via `url: "https://www.cloud.com"`
- [x] Open link in a new tab via `target: "_blank"`
- [x] Bind a pipeline form config file via `config: pp-prepare.yaml`
- [x] Menu icons from PrimeVue Icons and Bootstrap Icons:
  - `icon: 'pi pi-cog'` — see [PrimeVue Icons](https://primevue.org/icons/#list)
  - `icon: 'bi bi-airplane'` — see [Bootstrap Icons](https://icons.getbootstrap.com/) (`platform-provisioner-ui v3.1.0+`)
- [x] Disabled menu item via `disabled: true`
- [x] Separator item via `separator: true`
- [x] Reuse the same pipeline route with different config files via query parameter `/pipelines/helm-install?title=customTitle` (`title` is used as a fallback page title if `pipelineName` is not set in the config file)

Example:

```yaml
menuConfig:
  - label: "Prepare"  # menu label
    url: "/prepare"   # menu link
    config: pp-prepare.yaml  # page config file
  - label: "Level 1"
    items:  # add items for nested submenus
      - label: "Level 2 link"       # level 2 label
        url: "/pipelines/generic-runner?title=level2-link"
        config: pp-example-task.yaml
      - label: "Level 2 sub menu"   # level 2 sub menu label
        items:
          - label: "Status"         # level 3 sub menu label
            url: "/status"
            icon: 'pi pi-cog'       # PrimeVue icon: https://primevue.org/icons/#list
            disabled: true          # disable the menu item
          - label: "Scale Up"
            url: "/pipelines/generic-runner?title=scale-up"
            icon: 'bi bi-airplane'  # Bootstrap icon: https://icons.getbootstrap.com/
            config: pp-scaleup.yaml
          - label: "Standard EKS"
            url: "/pipelines/helm-install?title=customTitle1"  # fallback page title (low priority)
            config: pp-deploy-dp-eks.yaml  # pipelineName inside the config overrides title (high priority)
          - label: "Standard AKS"
            url: "/pipelines/helm-install?title=customTitle2"  # fallback page title (low priority)
            config: pp-deploy-dp-aks.yaml  # pipelineName inside the config overrides title (high priority)
          - separator: true         # renders a divider line
          - label: "www.cloud.com"
            url: "https://www.cloud.com"  # external link
            target: "_blank"        # open in a new tab
```

### 2. Define Helm chart repository URLs

- [x] Configure Helm chart repository index URLs via `chartConfig:` (used by chart version lookup / autocomplete APIs).
  - Supports GitHub blob URLs and GitHub raw content URLs pointing to `index.yaml`.

```yaml
chartConfig:
  chartUrls:
    # Helm repo index.yaml URL format supports GitHub URL or GitHub raw content URL.
    - url: "https://github.com/TIBCOSoftware/tp-helm-charts/blob/gh-pages/index.yaml"
      description: "TIBCO Helm Charts"
```

![Top navigation menus](images/ui-config/top-menus.png)

## Pipeline Input Options Configuration: `pp-*.yaml`

Each `pp-*.yaml` file defines the UI title, description, grouped form options, and embedded default recipe for a pipeline menu entry.

* Real configuration: [charts/provisioner-config-local/config/](../../charts/provisioner-config-local/config) (e.g., [pp-deploy-cp-core-on-prem.yaml](../../charts/provisioner-config-local/config/pp-deploy-cp-core-on-prem.yaml))
* Embedded recipes: [charts/provisioner-config-local/recipes/](../../charts/provisioner-config-local/recipes) (embedded via Helm templating: `recipe: |` followed by `{{ .Files.Get "recipes/<file>.yaml" | indent 2 }}`)
* Local UI mock data (in `platform-provisioner-ui` repo): `provisioner-webui/server/data/pp-*.yaml`

### Supported Features

- [x] **`autocomplete` input** (`platform-provisioner-ui v3.1.6+`):
  ```yaml
  - name: "AutoComplete platform-base version"
    dataSourceUrl: "/cic2-ws/v1/helm-chart-version?chartName=platform-base"
    type: string
    guiType: autocomplete
    required: true
    reference: "meta.autoComplete.platformBase"
    description: "The AutoComplete platform-base version dropdown list"
    enableOtherFieldsWhenSet: ["meta.autoComplete.platform-bootstrap"]
  ```
  ![Autocomplete option](images/ui-config/option-autocomplete.png)
  * `dataSourceUrl` is required for `guiType: autocomplete`.
  * The API endpoint must return a JSON array of strings, for example:
    ```json
    [
      "1.0.0",
      "1.1.0",
      "1.2.0",
      "2.0.0"
    ]
    ```

- [x] **Conditional field enabling (`enableOtherFieldsWhenSet`)** (`platform-provisioner-ui v3.1.5+`):
  * Supported on any field type; when the current field is set, enables the referenced fields.
  * Value is an array of target field `reference` paths, e.g., `["meta.guiEnv.GUI_CP_PLATFORM_TIBCO_CP_BASE_VERSION"]`.

- [x] **Conditional field disabling (`disableOtherFieldsWhenSet`)** (`platform-provisioner-ui v3.1.2+`):
  * Supported on any field type; when the current field is set, disables the referenced fields.
  * Value is an array of target field `reference` paths, e.g., `["meta.fileContent", "networking.vpcs[1].cidrs"]`.

- [x] **File upload with Base64 encoding** (`platform-provisioner-ui v3.1.1+`):
  * Default `accept` is empty (allows any file). See [HTML attribute: accept](https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/accept).
  * Default `fileSize` is `100` (unit: KB).
  * ![File upload option](images/ui-config/option-file.png)

- [x] **Grouped option steps (`groups` + `groupIndex`)** (`platform-provisioner-ui v3.1.0+`):
  ```yaml
  groups:
    - title: "Step 1: Deploy Control Plane"
      index: 1
      description: |
        Step 1 description
    - title: "Step 2: Deploy Data Plane"
      index: 2
      description: "Step 2 description"
    - title: "Step 3: Deploy Data Plane"
      index: 3
      description: "Step 3 description"
  options:
    - name: "pipeline field 1"
      groupIndex: 1
    - name: "pipeline field 2"
      groupIndex: 2
    - name: "pipeline field 3"
      groupIndex: 3
    - name: "pipeline field others"
      # Items without a groupIndex appear in a fallback group named "Others".
  ```
  ![Grouped options](images/ui-config/group-options.png)

- [x] Field label: `name: "Field name"`
- [x] Input widget types: `guiType: input | checkbox | multiselect | radio | dropdown | textarea | autocomplete | file`
- [x] Value types: `type: string | number | boolean | array | password`
- [x] Password input: `guiType: input`, `type: password`
- [x] Default values: read from the corresponding path in the embedded `recipe`
- [x] Recipe JSON/YAML path binding: `reference: "meta.guiEnv.GUI_CP_NAMESPACE"` (also supports indexed paths like `networking.vpcs[1].identifier`). Use the **Test reference path** button on the pipeline page to verify paths.
- [x] Inline or Helm-included recipe override:
  ```yaml
  recipe: |
  {{ .Files.Get "recipes/pp-deploy-cp-core-on-prem.yaml" | indent 2 }}
  ```
- [x] Required validation: `required: true`
- [x] Syntax-highlighted editor for `textarea`: `lang: "yaml"`
  * Default `lang` is `yaml`. See the [Ace mode list](https://github.com/ajaxorg/ace/blob/v1.32.6/src/ext/modelist.js#L55).
  * Use the lowercase key from `supportedModes` (for example, `sh` for shell scripts).
- [x] Field `description`: supports standard HTML sanitized with [DOMPurify](https://www.npmjs.com/package/dompurify):
  ```yaml
  description: "This is a description of the field. <a href='https://www.cloud.com' target='_blank'>Cloud</a>"
  ```
- [x] Pipeline-level `description`: supports Markdown via [vue3-markdown](https://vue-md.netlify.app/) — see [example](images/ui-config/description-markdown.png):
  ```yaml
  description: |
    ### Markdown

    * Markdown is a lightweight markup language with plain-text-formatting syntax.
    * Use it to document prerequisites, links, and deployment notes for the pipeline.
  ```

### `guiType` Reference Table

| `guiType`                           | YAML Snippet                                                                                                                                                                                                                                                                                                                                                                | Rendered UI                                                                 |
|:------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------|
| `input` (required)                  | <pre>- name: "Installation Owner"<br/>  type: string<br/>  guiType: input<br/>  required: true<br/>  reference: "meta.installationOwner"</pre>                                                                                                                                                                                                                              | ![input-string-required](images/ui-config/option-input-string-required.png) |
| `input` (password)                  | <pre>- name: "Installation Owner"<br/>  type: password<br/>  guiType: input<br/>  required: false<br/>  reference: "meta.installationOwner"</pre>                                                                                                                                                                                                                           | ![input-string-password](images/ui-config/option-input-string-password.png) |
| `input` (description)               | <pre style="width: 400px; white-space: pre-wrap; word-wrap: break-word; overflow-wrap: break-word;">- name: "Installation Owner"<br/>  type: string<br/>  guiType: input<br/>  description: "This is a description. &lt;a href='#'&gt;Cloud&lt;/a&gt;"<br/>  reference: "meta.installationOwner"</pre>                                                                      | ![input-string](images/ui-config/option-input-string.png)                   |
| `checkbox`                          | <pre>- name: "Is connect cic1"<br/>  type: boolean<br/>  guiType: checkbox<br/>  reference: "installation.tibco.connectCic1"</pre>                                                                                                                                                                                                                                          | ![checkbox](images/ui-config/option-checkbox.png)                           |
| `checkbox`<br/>(disable other fields) | <pre>- name: "Is connect cic1"<br/>  type: boolean<br/>  guiType: checkbox<br/>  reference: "installation.tibco.connectCic1"<br/>  disableOtherFieldsWhenSet: ["meta.fileContent", "networking.vpcs[1].cidrs"]</pre>                                                                                                                                                       | ![disable-other-fields](images/ui-config/option-disable-other-fields-when-set.png) |
| `checkbox`<br/>(enable other fields)  | <pre>- name: "Deploy and Provision BWCE"<br/>  type: boolean<br/>  guiType: checkbox<br/>  reference: "installation.tibco.bwce"<br/>  enableOtherFieldsWhenSet: ["installation.tibco.bw5ce", "installation.tibco.others"]</pre>                                                                                                                                           | ![enable-other-fields](images/ui-config/option-enable-other-fields-when-set.png)   |
| `textarea`                          | <pre>- name: "Values content"<br/>  type: string<br/>  guiType: textarea<br/>  lang: yaml<br/>  reference: "helmCharts[0].values.content"</pre>                                                                                                                                                                                                                             | ![textarea](images/ui-config/option-textarea.png)                           |
| `multiselect`                       | <pre>- name: "Multiselect"<br/>  labels:<br/>    - "10.195.0.0/16"<br/>    - "10.195.0.0/17"<br/>  values:<br/>    - "10.195.0.0/16"<br/>    - "10.195.0.0/17"<br/>  type: array<br/>  guiType: multiselect<br/>  reference: "networking.vpcs[1].cidrs"</pre>                                                                                                              | ![multiselect](images/ui-config/option-multiselect.png)                     |
| `radio`                             | <pre>- name: "Radio"<br/>  labels:<br/>    - "Install"<br/>    - "Upgrade"<br/>  values:<br/>    - "install"<br/>    - "upgrade"<br/>  type: string<br/>  guiType: radio<br/>  reference: "meta.deploymentAction"</pre>                                                                                                                                                      | ![radio](images/ui-config/option-radio.png)                                 |
| `dropdown`                          | <pre>- name: "Flag timeout"<br/>  type: string<br/>  guiType: dropdown<br/>  required: true<br/>  labels:<br/>    - "30 minutes"<br/>    - "1 hours"<br/>    - "2 hours"<br/>    - "4 hours"<br/>  values:<br/>    - "30m"<br/>    - "1h"<br/>    - "2h"<br/>    - "4h"<br/>  reference: "helmCharts[0].flags.timeout"<br/>  description: "flags timeout description"</pre> | ![dropdown](images/ui-config/option-dropdown.png)                           |
| `autocomplete`                      | <pre>- name: "AutoComplete"<br/>  dataSourceUrl: "/cic2-ws/v1/helm-chart-version?chartName=platform-base"<br/>  type: string<br/>  guiType: autocomplete<br/>  reference: "meta.autoComplete.platformBase"<br/>  description: "autocomplete description"</pre>                                                                                                             | ![autocomplete](images/ui-config/option-autocomplete.png)                   |
| `file`                              | <pre>- name: "File upload"<br/>  type: string<br/>  guiType: file<br/>  required: true<br/>  description: "Select file to upload"<br/>  accept: ".zip,.tar,.gz"<br/>  fileSize: 100<br/>  reference: "meta.fileContent"</pre>                                                                                                                                             | ![file](images/ui-config/option-file.png)                                   |

### Full Example

```yaml
pipelineName: "Title of the pipeline"   # The title displayed on the pipeline page
description: |                          # Pipeline description (Markdown supported)
  This pipeline deploys TIBCO Control Plane on-premises.
  The recipe is located at `charts/provisioner-config-local/recipes/pp-deploy-cp-core-on-prem.yaml`.
  The pipeline deploys the following components:
  * tibco-cp-base
  * capability charts
options:
  - name: "Field name"              # Field label
    type: string                    # Value type: string | number | boolean | array | password
    guiType: input                  # Input widget type
    reference: "meta.installationOwner"  # Path in the recipe YAML; existing recipe value is used as default
  - name: "clusters[0].nodeGroups[0].initialCount"
    type: number
    guiType: input
    reference: "clusters[0].nodeGroups[0].initialCount"
  - name: "Is connect cic1"
    type: boolean
    guiType: checkbox
    reference: "installation.tibco.connectCic1"
    disableOtherFieldsWhenSet: ["meta.fileContent", "networking.vpcs[1].cidrs"]
  - name: "Networking vpcs identifier"
    type: string
    guiType: input
    reference: "networking.vpcs[1].identifier"
  - name: "networking.vpcs[1].cidrs"
    labels:
      - "10.195.0.0/16"
      - "10.195.0.0/17"
      - "10.195.0.0/18"
      - "10.195.0.0/19"
      - "10.195.0.0/20"
      - "10.195.0.0/21"
    values:
      - "10.195.0.0/16"
      - "10.195.0.0/17"
      - "10.195.0.0/18"
      - "10.195.0.0/19"
      - "10.195.0.0/20"
      - "10.195.0.0/21"
    type: array
    guiType: multiselect
    reference: "networking.vpcs[1].cidrs"
  - name: "Deployment Action"
    type: string
    guiType: radio
    labels:
      - "Install"
      - "Upgrade"
      - "Uninstall"
      - "Delete"
      - "Add"
      - "Update"
    values:
      - "install"
      - "upgrade"
      - "uninstall"
      - "delete"
      - "add"
      - "update"
    reference: "meta.deploymentAction"
  - name: "Flag timeout"
    type: string
    guiType: dropdown
    required: true
    labels:
      - "30 minutes"
      - "1 hours"
      - "2 hours"
      - "4 hours"
    values:
      - "30m"
      - "1h"
      - "2h"
      - "4h"
    reference: "helmCharts[0].flags.timeout"
    description: "flags timeout description"
  - name: "File upload"
    type: string
    required: true
    description: "Select file to upload"
    accept: ".zip,.tar,.gz"
    fileSize: 100
    guiType: file
    reference: "meta.fileContent"
  - name: "helmCharts[0].values.content"
    type: string
    guiType: textarea
    lang: yaml
    reference: "helmCharts[0].values.content"
  - name: "Deploy and Provision BWCE"
    type: boolean
    required: true
    description: "Deploy and Provision BWCE"
    guiType: checkbox
    reference: "installation.tibco.bwce"
    enableOtherFieldsWhenSet: ["installation.tibco.bw5ce", "installation.tibco.others"]
  - name: "Deploy and Provision BW5CE"
    type: boolean
    description: "Deploy and Provision BW5CE"
    guiType: checkbox
    reference: "installation.tibco.bw5ce"
  - name: "Deploy and Provision others"
    type: boolean
    description: "Deploy and Provision others"
    guiType: checkbox
    reference: "installation.tibco.others"
  - name: "AutoComplete platform-base version"
    dataSourceUrl: "/cic2-ws/v1/helm-chart-version?chartName=platform-base"
    type: string
    guiType: autocomplete
    required: true
    reference: "meta.autoComplete.platformBase"
    description: "The AutoComplete platform-base version dropdown list"
    enableOtherFieldsWhenSet: ["meta.autoComplete.platform-bootstrap"]
```
