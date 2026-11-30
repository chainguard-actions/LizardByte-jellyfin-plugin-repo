<!-- markdownlint-disable -->

# Hardening Report: LizardByte--jellyfin-plugin-repo/v2026.602.212143

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **LizardByte--jellyfin-plugin-repo/v2026.602.212143** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Setup inputs' writes untrusted values to $GITHUB_OUTPUT without sanitizing them first (no printf '%s' ... | tr -d '\n\r'). The values come from inputs.* (INPUTS_ACTION, INPUTS_BRANCH, INPUTS_GH_PAGES_URL, INPUTS_REPOSITORY, INPUTS_RELEASE_TAG, INPUTS_ZIPFILE, INPUTS_PLUGIN_URL) and github.event.repository.* (SOURCE_REPOSITORY_NAME, SOURCE_REPOSITORY_URL), and some pass through shell variables (plugin_name, plugin_url, release_version, zipfile_name, zipfile_path). The block is: { echo "action=${INPUTS_ACTION}"; echo "branch=${INPUTS_BRANCH}"; ... } >> "${GITHUB_OUTPUT}". A value containing a newline can add arbitrary extra outputs.

Locations:

- `action.yml:106`

### script-injection (severity: high)

Rule (b): step 'Setup inputs' expands workflow-controlled env vars without quotes. Examples: `case ${INPUTS_ACTION} in` (line 68), `plugin_name=$(echo ${SOURCE_REPOSITORY_NAME} | ...)` (lines 82, 84), `release_version=$(echo ${INPUTS_RELEASE_TAG} | sed 's/^v//')` (line 88), `repository_name=$(echo ${SOURCE_REPOSITORY_NAME} | ...)` (line 92) and `zipfile_name=$(basename ${INPUTS_ZIPFILE})` (line 96).

Locations:

- `action.yml:68`
- `action.yml:82`
- `action.yml:88`
- `action.yml:96`

### script-injection (severity: high)

Rule (a): step 'Install dependencies' puts an expression directly in run:, as in `${{ steps.setup-python.outputs.python-path }} -m pip install --upgrade pip setuptools wheel`.

Locations:

- `action.yml:131`

### script-injection (severity: high)

Rule (a): step 'JPRM repo' puts many expressions directly in run:. Examples: `${{ steps.inputs.outputs.branch }}`, `if [ "${{ steps.inputs.outputs.action }}" == "add" ]`, `--url ${{ steps.inputs.outputs.gh_pages_url }}`, `--plugin-url ${{ steps.inputs.outputs.plugin_url }}`, `${{ steps.inputs.outputs.zipfile_path }}`, `${{ steps.inputs.outputs.plugin_name }}` and `${{ steps.inputs.outputs.release_version }}`. These outputs come from inputs.* and github.event data.

Locations:

- `action.yml:147`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index ce0e9c5..bdb2ee4 100644
--- a/action.yml
+++ b/action.yml
@@ -1,12 +1,9 @@
----
 name: "Jellyfin manifest manager"
 description: "Update a Jellyfin manifest file in a GitHub repository, and publish to gh-pages."
 author: "LizardByte"
-
 branding:
   color: "green"
   icon: "package"
-
 inputs:
   action:
     description: "The jprm action to perform. Choices are `add` or `remove`."
@@ -45,10 +42,26 @@ inputs:
     description: "The path to the plugin zip file. This will be evaluated if empty."
     default: ""
     required: false
-
 runs:
   using: "composite"
   steps:
     - name: Setup inputs
       id: inputs
       shell: bash
@@ -61,11 +74,11 @@ runs:
         INPUTS_RELEASE_TAG: ${{ inputs.release_tag }}
         INPUTS_ZIPFILE: ${{ inputs.zipfile }}
         SOURCE_REPOSITORY: ${{ github.event.repository.full_name }}
-        SOURCE_REPOSITORY_NAME: ${{ github.event.repository.name }}  # the repository running this action
+        SOURCE_REPOSITORY_NAME: ${{ github.event.repository.name }} # the repository running this action
         SOURCE_REPOSITORY_URL: ${{ github.event.repository.html_url }}
       run: |
         # switch to ensure the action is valid
-        case ${INPUTS_ACTION} in
+        case "${INPUTS_ACTION}" in
           add)
             ;;
           remove)
@@ -79,21 +92,21 @@ runs:
 
         if [[ "${SOURCE_REPOSITORY}" =~ ^LizardByte/ ]]; then
           # strip `-jellyfin` from the end of the name, if in the LizardByte org
-          plugin_name=$(echo ${SOURCE_REPOSITORY_NAME} | sed 's/-jellyfin$//' | tr '[:upper:]' '[:lower:]')
+          plugin_name=$(echo "${SOURCE_REPOSITORY_NAME}" | sed 's/-jellyfin$//' | tr '[:upper:]' '[:lower:]')
         else
-          plugin_name=$(echo ${SOURCE_REPOSITORY_NAME} | tr '[:upper:]' '[:lower:]')
+          plugin_name=$(echo "${SOURCE_REPOSITORY_NAME}" | tr '[:upper:]' '[:lower:]')
         fi
 
         # release version, tag without v prefix
-        release_version=$(echo ${INPUTS_RELEASE_TAG} | sed 's/^v//')
+        release_version=$(echo "${INPUTS_RELEASE_TAG}" | sed 's/^v//')
 
         if [ -z "${INPUTS_ZIPFILE}" ]; then
           # repository name in lowercase
-          repository_name=$(echo ${SOURCE_REPOSITORY_NAME} | tr '[:upper:]' '[:lower:]')
+          repository_name=$(echo "${SOURCE_REPOSITORY_NAME}" | tr '[:upper:]' '[:lower:]')
           zipfile_name=${repository_name}.zip
           zipfile_path=${GITHUB_WORKSPACE}/${repository_name}.zip
         else
-          zipfile_name=$(basename ${INPUTS_ZIPFILE})
+          zipfile_name=$(basename "${INPUTS_ZIPFILE}")
           zipfile_path=${INPUTS_ZIPFILE}
         fi
 
@@ -103,72 +116,89 @@ runs:
           plugin_url=${INPUTS_PLUGIN_URL}
         fi
 
+        safe_action=$(printf '%s' "${INPUTS_ACTION}" | tr -d '\n\r')
+        safe_branch=$(printf '%s' "${INPUTS_BRANCH}" | tr -d '\n\r')
+        safe_gh_pages_url=$(printf '%s' "${INPUTS_GH_PAGES_URL}" | tr -d '\n\r')
+        safe_plugin_name=$(printf '%s' "${plugin_name}" | tr -d '\n\r')
+        safe_plugin_url=$(printf '%s' "${plugin_url}" | tr -d '\n\r')
+        safe_repository=$(printf '%s' "${INPUTS_REPOSITORY}" | tr -d '\n\r')
+        safe_release_tag=$(printf '%s' "${INPUTS_RELEASE_TAG}" | tr -d '\n\r')
+        safe_release_version=$(printf '%s' "${release_version}" | tr -d '\n\r')
+        safe_source_repository=$(printf '%s' "${SOURCE_REPOSITORY_NAME}" | tr -d '\n\r')
+        safe_zipfile_name=$(printf '%s' "${zipfile_name}" | tr -d '\n\r')
+        safe_zipfile_path=$(printf '%s' "${zipfile_path}" | tr -d '\n\r')
         {
-          echo "action=${INPUTS_ACTION}"
-          echo "branch=${INPUTS_BRANCH}"
-          echo "gh_pages_url=${INPUTS_GH_PAGES_URL}"
-          echo "plugin_name=${plugin_name}"
-          echo "plugin_url=${plugin_url}"
-          echo "repository=${INPUTS_REPOSITORY}"
-          echo "release_tag=${INPUTS_RELEASE_TAG}"
-          echo "release_version=${release_version}"
-          echo "source_repository=${SOURCE_REPOSITORY_NAME}"
-          e
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, script-injection, prior-fix

**Notes:**

All the fixes are in action.yml. In the 'Setup inputs' step, the workflow-controlled values the scan flagged are now in double quotes: the case statement and the echo and basename calls. Every value written to GITHUB_OUTPUT now has its newlines stripped first (printf '%s' | tr -d '\n\r'), which re-applies the previous harden's changes. In the 'Install dependencies' and 'JPRM repo' steps, the python path and the steps.inputs.outputs.* values moved into each step's env: block and are used as double-quoted variables. Each of these is a single value, not a list, so quoting them doesn't change the commands' arguments. Nothing was run to test the changes.

