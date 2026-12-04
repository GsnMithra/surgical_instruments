<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/hero-dark.svg">
  <img alt="surgical_instruments: a YOLOv5 detector for surgical instruments." src=".github/readme/hero-light.svg">
</picture>

Detects surgical instruments in images with a YOLOv5 model fine-tuned from `yolov5s.pt`.

The model learns four classes, set in `surgical_data.yaml`:

- Scalpel
- Straight Dissection Clamp
- Straight Mayo Scissor
- Curved Mayo Scissor

## Run

Open `surgical_tools.ipynb` in Jupyter or Colab. It clones [ultralytics/yolov5](https://github.com/ultralytics/yolov5), installs its requirements, asks you for a batch size and number of epochs, and trains:

```bash
python yolov5/train.py --img <size> --batch <batch> --epochs <epochs> \
  --data yolov5/data/surgical_data.yaml --weights yolov5s.pt --cache
```

Training results, including sample predictions, are written to `yolov5/runs/train/`.

The dataset isn't included. Put images and YOLO-format labels in `surgical_dataset/images/train` and `surgical_dataset/images/val`, and copy `surgical_data.yaml` into `yolov5/data/`.
