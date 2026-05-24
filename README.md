# Multimodal Wildlife Detection

## Project Goal

Train an RGB wildlife detector using Thermal supervision.

---

## Dataset Structure

```text
Group_4/
    Day_1/
        Day_1/
            sample_x/
                RGB video
                Thermal video

    Day_2/
        Day_2/
            sample_x/
                RGB video
                Thermal video
```

---

## Workflow

1. Frame Extraction
2. RGB/Thermal Synchronization
3. Pair Metadata Creation
4. Thermal Annotation
5. RGB Label Transfer
6. YOLO Dataset Export
7. Model Training

---

## Technology Stack

- Python 3.11
- Conda
- OpenCV
- FFmpeg
- CVAT
- YOLOv8
- Pandas
- JupyterLab

---

## Conda Environment

Create environment:

```bash
conda env create -f environment.yml
```

Activate:

```bash
conda activate wildlife
```

---

## Git Workflow

Before work:

```bash
git pull
```

After work:

```bash
git add .
git commit -m "Describe your work"
git push
```

---

## Important Rules

DO NOT upload:
- raw videos
- extracted frames
- annotations
- trained weights

GitHub is ONLY for:
- scripts
- metadata
- notebooks
- configs
- documentation
