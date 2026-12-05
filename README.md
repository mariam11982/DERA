# DERA: Low-Dose CT Denoising Simulation

Proof-of-concept simulation for **DERA**, an AI idea that cleans low-dose CT images.

- Two illustrative CT images (lung and liver) are scanned in simulation at lower doses (photon noise added to the raw data, then FBP reconstruction).
- A small residual CNN (RED-CNN / DnCNN style) removes the noise.
- Results are compared with the full-dose image (noise, RMSE, SSIM).

The images are illustrative (AI-generated), so the results are a proof of concept, not a clinical evaluation.

Static site: open `index.html`. No build step.
