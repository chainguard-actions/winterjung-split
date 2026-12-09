<!-- markdownlint-disable -->

# Hardening Report: winterjung--split/v2.1.1-rc1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **winterjung--split/v2.1.1-rc1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag instead of a SHA256 digest: `image: docker://winterjung/split:v2`. Anyone who can push to that image can change what the action runs. Pin it to a digest, e.g. `docker://winterjung/split@sha256:<digest> # v2`.

Locations:

- `action.yml:214`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index b646e8e..b92f378 100644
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

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

In action.yml, runs.image was the mutable tag docker://winterjung/split:v2. I looked up the tag's current digest and pinned it to docker://winterjung/split:v2@sha256:7ef63197d8c0e3b1997bcee8f6bbc1889b1e61b77528f1af5dc4f6e0128231a5. The docker:// scheme and the v2 tag are kept in the reference. The digest is the same one the previous harden used, so this one edit fixes both findings. runs.args were not changed. Nothing was run to test the action after the edit.

