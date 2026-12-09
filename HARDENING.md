<!-- markdownlint-disable -->

# Hardening Report: winterjung--split/v2.1.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **winterjung--split/v2.1.0** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag instead of a SHA digest: `image: docker://winterjung/split:v2`. Whoever controls that tag can change the image this action runs. Pin it to a digest, e.g. `docker://winterjung/split@sha256:<digest> # v2`.

Locations:

- `action.yml:220`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index ef02176..f8f6d28 100644
--- a/action.yml
+++ b/action.yml
@@ -220,7 +220,7 @@ outputs:
     description: 100th element
 runs:
   using: docker
-  image: docker://winterjung/split:v2
+  image: docker://winterjung/split:v2@sha256:7ef63197d8c0e3b1997bcee8f6bbc1889b1e61b77528f1af5dc4f6e0128231a5
   args:
     - ${{ inputs.msg }}
     - ${{ inputs.separator }}

```

Locations:

- `action.yml`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed main.py without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/main.py b/main.py
index ed91de5..9bb0b16 100644
--- a/main.py
+++ b/main.py
@@ -11,8 +11,13 @@ def set_action_output(name: str, value: str):
     if not path:
         print_action_error('$GITHUB_OUTPUT env is required.')
         exit(1)
+    # Sanitize newlines to prevent $GITHUB_OUTPUT injection attacks.
+    # An attacker-controlled value containing '\n' or '\r' could inject
+    # additional key=value pairs into the output file.
+    safe_name = name.translate(str.maketrans('', '', '\n\r'))
+    safe_value = value.translate(str.maketrans('', '', '\n\r'))
     with open(path, 'a') as github_output_file:
-        github_output_file.write(f'{name}={value}\n')
+        github_output_file.write(f'{safe_name}={safe_value}\n')
 
 
 def print_action_error(msg: str):

```

Locations:

- `main.py`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned the image in runs.image to a digest I looked up and kept the scheme and tag in the reference: docker://winterjung/split:v2@sha256:7ef63197d8c0e3b1997bcee8f6bbc1889b1e61b77528f1af5dc4f6e0128231a5. Re-applied the earlier main.py fix, which strips newlines and carriage returns from output names and values before they are written to $GITHUB_OUTPUT. Nothing was tested. The action runs the prebuilt image rather than building from this repo, so the main.py change only matters if the image is rebuilt from this source. The args were left exactly as upstream had them: Docker passes them to the container as separate arguments with no shell, so they can't be used to inject commands.

