# GeoCheckingTool

A small Autodesk Maya script that helps rigging artists review geometry names before taking over a model. It flags possible naming issues in the Script Editor so the modeling and rigging teams can address them before rigging begins.

## What it checks

- Scans transforms ending in `_Geo` or `_geo` and strips namespaces before validation.
- Checks capitalization in each underscore-separated part of a name, such as `L_Arm_Geo`.
- Looks up name parts in `vocab.json`, a bundled list based on commonly used English words. The current file contains 3,051 entries. The spelling check skips the conventional tokens `L`, `R`, `C`, and `Geo`.

## Usage

1. Download `GeoCheckingTool.py` and `vocab.json` into the same Maya scripts directory.
2. Make a copy of `vocab.json` named `Geo_Naming_Data.json` in that directory. The original script expects this filename.
3. Run the following in Maya's **Script Editor** on the **Python** tab:

```python
import GeoCheckingTool

GeoCheckingTool.run()
```

Review the output in the Script Editor. The script reports possible issues without renaming scene objects. Asset-specific terms and abbreviations may need manual review.

Developed by Martin Lee in 2022.
