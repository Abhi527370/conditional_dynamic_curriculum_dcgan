cat > README.md << 'EOF'
# Conditional Dynamic Curriculum DCGAN on CIFAR-100

This project implements a Conditional DCGAN with dynamic curriculum learning on CIFAR-100.

The model uses class-conditional generation, where the generator receives both random noise and a class label:

The curriculum begins with CLIP-based initial image difficulty and then updates difficulty dynamically during training using the current discriminator.

Main Idea

Instead of using a fixed curriculum, image difficulty is updated during training.

For each real image and its class label:

D(real_image, class_label) high  -> easy image
D(real_image, class_label) low   -> hard image
difficulty = 1 - D(real_image, class_label)

The difficulty scores are updated using EMA smoothing, then images are reassigned into curriculum bins.

Curriculum Strategy

The training uses 5 cumulative curriculum stages:

Stage 1: easiest bin
Stage 2: bin 1 + bin 2
Stage 3: bin 1 + bin 2 + bin 3
Stage 4: bin 1 + bin 2 + bin 3 + bin 4
Stage 5: all bins

Dynamic difficulty is recomputed every 5 epochs.

Features
CIFAR-100 training
Conditional DCGAN
CLIP-based initial difficulty estimation
Dynamic discriminator-based difficulty update
EMA smoothing of difficulty scores
Difficulty bin rebuilding
Bin migration heatmaps
Difficulty histograms
Global FID calculation every 5 epochs
Global Inception Score calculation every 5 epochs
Random generated mosaics
True classwise generated mosaics with 5 samples per class
Checkpoint saving
Best generator saving
Loss, FID, IS, and difficulty plots