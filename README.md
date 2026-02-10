# Ultra-Sparse Image Segmentation

This project investigates binary image segmentation under extreme class imbalance, where target objects occupy less than 0.02% of pixels.

## Key Contributions
- Data-centric training with positive-image oversampling
- Positive-centered patch extraction
- Focal-Tversky loss for ultra-rare targets
- Robust evaluation with validation/test separation and threshold analysis

## Results
- Validation Dice: 0.2039
- Test Dice: 0.1670
- Test IoU: 0.1321

## Tech Stack
PyTorch, U-Net, Focal-Tversky loss
