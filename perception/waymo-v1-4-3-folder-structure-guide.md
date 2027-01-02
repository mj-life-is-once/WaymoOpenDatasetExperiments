# Waymo Open Dataset v1.4.3 — Folder Structure Summary

This guide summarizes the directory layout of the **`waymo_open_dataset_v_1_4_3`** Google Cloud Storage bucket to help you pick the right files for your local `av-perception-mini` pipeline.

---

## 1. Top-Level Layout: `archived_files/` vs. `individual_files/`

Both top-level directories contain the exact same dataset splits; the only difference is **packaging**:

| Folder | Format | Typical File Size | When to Use |
| :--- | :--- | :--- | :--- |
| **`archived_files/`** | Bundled `.tar` archives (\~25 segments per archive) | \~25 GB per file | Bulk cluster downloads when pulling the entire dataset split at once. |
| **`individual_files/`** | Standalone `.tfrecord` files (1 segment per file) | \~1 GB per file | **Recommended for local dev.** Lets you pick and download just 1–2 segments without untarring 25 GB archives. |

---

## 2. Subfolder Breakdown (Splits)

Inside both `archived_files/` and `individual_files/`, the dataset is divided into five splits:

| Subfolder | Contents & Labels | Use in `av-perception-mini`? |
| :--- | :--- | :--- |
| **`validation/`** | 20-second segments with **full ground-truth 3D/2D box labels**, camera JPEGs, LiDAR metadata, ego pose (`4x4`), and HD maps. | **Yes (Recommended).** Smaller to browse than `training/` and has every label needed for your Silver and Gold tables. |
| **`training/`** | Same schema and full ground-truth labels as `validation/`, with many more segments. | Optional (use only if you want more than a few segments later). |
| **`testing/`** | Segments **without** public ground-truth object labels (used for benchmark leaderboard submissions). | **Skip.** Missing the 3D/2D labels needed for curation rules. |
| **`testing_3d_camera_only_detection/`** | Camera-only evaluation split without public ground-truth labels. | **Skip.** |
| **`domain_adaptation/`** | Specialized subset intended for cross-city / domain-transfer research. | **Skip.** |

---

## 3. Recommended Download for Local Testing

Navigate to:

```text
waymo_open_dataset_v_1_4_3/individual_files/validation/
```

Download **any 2 `.tfrecord` files** (\~2 GB total, \~400 frames at 10 Hz) directly into:

```text
av-perception-mini/data/raw/
```

From there, run `make ingest` (`01_ingest.py`) to stream each `.tfrecord` file into `data/blobs/` (camera JPEGs) and `data/bronze/` (raw Parquet metadata).