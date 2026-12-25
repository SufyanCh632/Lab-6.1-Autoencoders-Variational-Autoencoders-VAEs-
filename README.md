# Lab-6.1-Autoencoders-Variational-Autoencoders-VAEs-
Here is a professional, GitHub-ready `README.md` for your **Lab 6.1 — Autoencoders & Variational Autoencoders (VAEs)** project.
\
\## Project Overview\
This project demonstrates two deep learning generative models using \*\*PyTorch\*\* and the \*\*FashionMNIST dataset\*\*:\
\
1\. \*\*Autoencoder (AE):\*\* Learns compressed representations of input images and reconstructs them.\
2\. \*\*Variational Autoencoder (VAE):\*\* Learns a probabilistic latent space to reconstruct existing images and generate new samples.\
\
The lab explores image reconstruction, latent-space representation, and generative modeling.\
\
\## Technologies & Libraries\
\- Python\
\- PyTorch\
\- Torchvision\
\- Matplotlib\
\- FashionMNIST Dataset\
\
\## Project Structure\
\`\`\`text\
Lab-6.1-Autoencoders-VAEs/\
│\
├── Lab_6_1.ipynb\
├── README.md\
└── data/\
&#x20;   └── FashionMNIST/\
\`\`\`\
\
\## 1. Dataset & Setup\
The project uses the \*\*FashionMNIST dataset\*\*, containing 28×28 grayscale images of clothing items.\
\
\- Training images: 60,000\
\- Image dimensions: 28 × 28\
\- Number of classes: 10\
\- Batch size: 128\
\- Transformation: ToTensor()\
\
The dataset is automatically downloaded using Torchvision.\
\
\## 2. Autoencoder (AE)\
The Autoencoder consists of two main components:\
\
\*\*Encoder\*\*\
\- Flattens the input image.\
\- Reduces 784 input features to 128 neurons.\
\- Compresses the representation into a 32-dimensional latent vector.\
\
\*\*Decoder\*\*\
\- Reconstructs the image from the compressed representation.\
\- Uses ReLU and Sigmoid activation functions.\
\- Produces a reconstructed 28×28 image.\
\
\*\*Loss Function:\*\* Mean Squared Error (MSE)\
\
\## 3. Variational Autoencoder (VAE)\
The VAE learns a probabilistic latent representation using:\
\
\- Encoder network\
\- Mean (μ) layer\
\- Log variance (logvar) layer\
\- Reparameterization trick\
\- Decoder network\
\
The latent dimension is 20.\
\
\*\*Reparameterization Trick:\*\*\
\
z = μ + ε × exp(0.5 × logvar)\
\
Where ε is sampled from a standard normal distribution.\
\
\## 4. VAE Loss Function\
The VAE combines two loss components:\
\
\*\*Reconstruction Loss (BCE):\*\*\
Measures the difference between original and reconstructed images.\
\
\*\*KL Divergence (KLD):\*\*\
Regularizes the latent distribution towards a standard normal distribution.\
\
\*\*Total Loss:\*\*\
\
Total Loss = BCE + KLD\
\
The loss is averaged over the batch size during training.\
\
\## 5. Training Configuration\
\
\| Parameter | Value |\
\|---|---|\
\| Dataset | FashionMNIST |\
\| Batch Size | 128 |\
\| Optimizer | Adam |\
\| Learning Rate | 0.001 |\
\| Epochs | 3 |\
\| AE Latent Dimension | 32 |\
\| VAE Latent Dimension | 20 |\
\| AE Loss | MSE |\
\| VAE Loss | BCE + KLD |\
\
\## 6. Generated Samples\
The VAE generates 16 new images by sampling random vectors from the latent space.\
\
These samples demonstrate the model's ability to generate new clothing-like images.\
\
\## Expected Results\
The notebook produces:\
\
1\. Original FashionMNIST images.\
2\. Autoencoder reconstructed images.\
3\. VAE training loss.\
4\. Sixteen generated images from the VAE latent space.\
\
\## How to Run\
\
\*\*1. Install dependencies\*\*\
\`\`\`bash\
pip install torch torchvision matplotlib\
\`\`\`\
\
\*\*2. Open Jupyter Notebook\*\*\
\`\`\`bash\
jupyter notebook\
\`\`\`\
\
\*\*3. Run the notebook\*\*\
\
Open \`Lab_6_1.ipynb\` and execute all cells sequentially.\
\
\## Learning Outcomes\
\- Understanding Autoencoder architecture.\
\- Learning dimensionality reduction through neural networks.\
\- Implementing Variational Autoencoders.\
\- Understanding latent-space representations.\
\- Applying reconstruction losses and KL divergence.\
\- Generating new images using probabilistic deep learning models.\
\
\## Conclusion\
This lab demonstrates how Autoencoders compress and reconstruct images, while Variational Autoencoders learn structured latent distributions that enable new image generation.\
\
\*\*Project:\*\* Deep Learning — Lab 6.1  \
\*\*Framework:\*\* PyTorch\

**Suggested GitHub repository name:**

`Lab-6.1-Autoencoders-and-Variational-Autoencoders`

**Small improvement:** Use `vae.eval()` before generating samples and `ae.eval()` before reconstruction visualization. This makes your evaluation workflow more consistent.
