<!-- markdownlint-disable -->

# Hardening Report: dcarbone--install-yq-action/v1.3.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **dcarbone--install-yq-action/v1.3.1** was hardened automatically. 1 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yaml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yaml b/action.yaml
index d9a67bc..d2a708b 100644
--- a/action.yaml
+++ b/action.yaml
@@ -1,11 +1,9 @@
 name: Install YQ
 description: |
   Installs a version of YQ into the job tool cache using simple shell scripts
-
 branding:
   icon: copy
   color: orange
-
 inputs:
   version:
     required: true
@@ -19,7 +17,6 @@ inputs:
     required: false
     description: "If 'true', does not check for existing yq installation before continuing."
     default: 'false'
-
 outputs:
   found:
     description: "If 'true', yq was already found on this runner"
@@ -27,10 +24,26 @@ outputs:
   installed:
     description: "If 'true', yq was installed by this action"
     value: "${{ inputs.force == 'true' || steps.yq-check-unix.outputs.found == 'false' || steps.yq-check-windows.outputs.found == 'false' }}"
-
 runs:
   using: composite
   steps:
     - name: 'Check for yq - Unix-ish'
       id: yq-check-unix
       if: (runner.os == 'Linux' || runner.os == 'macOS')
@@ -43,7 +56,6 @@ runs:
         else
           echo "found=false" >> $GITHUB_OUTPUT
         fi
-
     - name: 'Install yq - Unix-ish'
       if: (runner.os == 'Linux' || runner.os == 'macOS') && (steps.yq-check-unix.outputs.found == 'false' || inputs.force == 'true')
       shell: bash
@@ -51,7 +63,6 @@ runs:
         DL_COMPRESSED: "${{ inputs.download-compressed == 'true' }}"
         YQ_VERSION: '${{ inputs.version }}'
       run: $GITHUB_ACTION_PATH/scripts/unixish.sh
-
     - name: 'Check for yq - Windows-ish'
       id: yq-check-windows
       if: runner.os == 'Windows'
@@ -66,7 +77,6 @@ runs:
         {
             Add-Content $Env:GITHUB_OUTPUT "found=false"
         }
-
     - name: 'Install yq - Windows-ish'
       if: runner.os == 'Windows' && (steps.yq-check-windows.outputs.found == 'false' || inputs.force == 'true')
       shell: powershell

```

Locations:

- `action.yaml`

## Iteration Notes

### Iteration 1

**Fixes applied:** prior-fix

**Notes:**

I re-applied the earlier patch's visible changes to action.yaml: removing blank lines, which only changes formatting. I also added two hardening edits. First, $GITHUB_OUTPUT and the Unix script path are now in double quotes. Second, the Windows script call now has its path in double quotes inside & "..." (the path syntax PowerShell expects). The earlier diff seems to have been cut off: its runs-section hunk adds 16 lines, but none of the added lines appear, so I couldn't re-apply them. I checked action.yaml and both scripts. Every ${{ }} expression is already passed through env:, nothing is downloaded and piped into a shell, and there are no uses: references to pin, so I found nothing else that needed a security fix. I haven't run the action to test these edits.

### Iteration 2

**Fixes applied:** github-env-injection, script-injection

**Notes:**

unixish.sh: I wrapped every flagged variable in double quotes ($RUNNER_OS, $RUNNER_ARCH, $DL_COMPRESSED in both places, $GITHUB_PATH). The value written to GITHUB_PATH now has CR/LF removed with printf | tr first. windowsish.ps1: CR/LF are now removed from the tool-cache path with -replace before Add-Content writes it to GITHUB_PATH. Nothing else in either script changed. Not tested.

