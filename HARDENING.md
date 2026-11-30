<!-- markdownlint-disable -->

# Hardening Report: LizardByte--jellyfin-plugin-repo/v2026.417.125702

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **LizardByte--jellyfin-plugin-repo/v2026.417.125702** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Setup inputs' writes values taken from inputs (action, branch, gh_pages_url, repository, release_tag, plugin_url, zipfile) and from github.event.repository.* to $GITHUB_OUTPUT. It uses plain `echo "key=${VAR}"` lines, and also writes derived variables such as release_version, plugin_url, zipfile_name and zipfile_path. None of these values is cleaned with `printf '%s' ... | tr -d '\n\r'` first, so a value containing a newline can add extra output entries.

Locations:

- `action.yml:106`

### script-injection (severity: high)

Rule (b): step 'Setup inputs' expands env vars from inputs and the github context without double quotes. Examples: `case ${INPUTS_ACTION} in`, `plugin_name=$(echo ${SOURCE_REPOSITORY_NAME}} | sed ...)`, `release_version=$(echo ${INPUTS_RELEASE_TAG} | sed 's/^v//')`, `zipfile_name=$(basename ${INPUTS_ZIPFILE})`, plus the unquoted plugin_url and zipfile_path assignments.

Locations:

- `action.yml:68`

### script-injection (severity: high)

Rule (a): step 'Install dependencies' puts an expression directly into run: `${{ steps.setup-python.outputs.python-path }} -m pip install --upgrade pip setuptools wheel`.

Locations:

- `action.yml:130`

### script-injection (severity: high)

Rule (a): step 'JPRM repo' puts many expressions directly into run without quotes, for example `${{ steps.setup-python.outputs.python-path }}`, `if [ "${{ steps.inputs.outputs.action }}" == "add" ]`, `--url ${{ steps.inputs.outputs.gh_pages_url }}`, `--plugin-url ${{ steps.inputs.outputs.plugin_url }}`, `${{ steps.inputs.outputs.branch }}`, `${{ steps.inputs.outputs.zipfile_path }}` and `${{ steps.inputs.outputs.release_version }}`. Most of these outputs come straight from caller inputs.

Locations:

- `action.yml:145`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 4ed2660..6d78ca1 100644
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
         SOURCE_REPOSITORY: ${{ github.event.repository }}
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
-          plugin_name=$(echo ${SOURCE_REPOSITORY_NAME}} | sed 's/-jellyfin$//' | tr '[:upper:]' '[:lower:]')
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
 
@@ -103,71 +116,87 @@ runs:
           plugin_url=${INPUTS_PLUGIN_URL}
         fi
 
+        safe_action=$(printf '%s' "${INPUTS_ACTION}" | tr -d '\n\r')
+        safe_branch=$(printf '%s' "${INPUTS_BRANCH}" | tr -d '\n\r')
+        safe_gh_pages_url=$(printf '%s' "${INPUTS_GH_PAGES_URL}" | tr -d '\n\r')
+        safe_repository=$(printf '%s' "${INPUTS_REPOSITORY}" | tr -d '\n\r')
+        safe_release_tag=$(printf '%s' "${INPUTS_RELEASE_TAG}" | tr -d '\n\r')
+        safe_release_version=$(printf '%s' "${release_version}" | tr -d '\n\r')
+        safe_source_repository=$(printf '%s' "${SOURCE_REPOSITORY_NAME}" | tr -d '\n\r')
+        safe_plugin_url=$(printf '%s' "${plugin_url}" | tr -d '\n\r')
+        safe_zipfile_name=$(printf '%s' "${zipfile_name}" | tr -d '\n\r')
+        safe_zipfile_path=$(printf '%s' "${zipfile_path}" | tr -d '\n\r')
         {
-          echo "action=${INPUTS_ACTION}"
-          echo "branch=${INPUTS_BRANCH}"
-          echo "gh_pages_url=${INPUTS_GH_PAGES_URL}"
-          echo "repository=${INPUTS_REPOSITORY}"
-          echo "release_tag=${INPUTS_RELEASE_TAG}"
-          echo "release_version=${release_version}"
-          echo "source_repository=${SOURCE_REPOSITORY_NAME}"
-          echo "plugin_url=${plugin_url}"
-          echo "zipfile_name=${zipfile_name}"
-          echo "zipfile_path=${zipfile_path}"
+          echo "action=${safe_action}"
+    
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, script-injection, prior-fix

**Notes:**

All fixes are in action.yml.

- **Setup inputs step:** every place an input or github.event.repository value is used is now double-quoted. I also removed the stray '}' in upstream's `${SOURCE_REPOSITORY_NAME}}`, which tacked a literal '}' onto plugin_name. That changes behaviour, but plugin_name is never written to an output, so nothing reads it.
- **Output writes:** each value is now stripped of newlines with `printf '%s' | tr -d '\n\r'` before it goes to $GITHUB_OUTPUT. Every value is a plain variable, so no command's exit status is hidden.
- **Install dependencies and JPRM repo steps:** all `${{ }}` expressions in the scripts now come in through env: and are used as double-quoted variables.
- **plugin_name is always empty:** upstream never writes a `plugin_name` output, so `steps.inputs.outputs.plugin_name` is always empty. In the remove branch, plugin_name and release_version use `${VAR:+"$VAR"}`, so an empty value is left out of the command, as it was upstream. A side effect is that `jprm repo remove` still gets the wrong arguments (upstream's existing bug), and I didn't change that.
- **Prior fix:** the previous harden's quoting and newline-stripping changes are applied again.

