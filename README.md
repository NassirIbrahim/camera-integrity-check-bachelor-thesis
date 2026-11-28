# Camera Integrity Check (C.I.C): AI-Vision System for Surveillance Camera Integrity Verification

**Author:** Nassiri Ibrahim  
**Degree:** Bachelor's Degree (Bac+3) in Computer Systems Engineering (ISI)  
**Institution:** SUPMTI Meknes, Morocco | **Host Company:** 3D Smart Factory  
**Date:** June 25, 2023 (Report No. 336/2023)  

### Abstract 

This end-of-cycle project (Bachelor's thesis) presents Camera Integrity Check (C.I.C), an AI-vision system that verifies the integrity of surveillance cameras. Manual inspection of cameras is slow, costly, subjective, and error-prone. The proposed system treats the problem as anomaly detection: models are trained on normal images only and are then used to flag images whose quality has degraded.
Two deep learning models are studied: a Variational Autoencoder (VAE) and a Convolutional Autoencoder (CAE). Images are extracted from video streams of the CUHK Avenue dataset, and two types of anomalies, Gaussian blur and pixel corruption, are introduced artificially. The VAE reconstructions are evaluated with the MSE, SSIM and PSNR metrics, while the CAE relies on a reconstruction-error threshold. The experiments show that the choice of metric and threshold strongly affects the results, and that the detection capability of the convolutional model remains limited. These findings define the directions for future work.
**Keywords:** Anomaly detection – Autoencoder – Variational Autoencoder – Computer vision – Video surveillance – Deep learning
* **Technologies:** Python, TensorFlow, Keras, PyTorch, OpenCV, NumPy, VAE, CAE.
* **Full Report:** Available in [`Nassiri_Ibrahim_Bachelor-Thesis_PFC(Bac+3)_EN`](./Nassiri_Ibrahim_Bachelor-Thesis_PFC(Bac+3)_EN.pdf).
