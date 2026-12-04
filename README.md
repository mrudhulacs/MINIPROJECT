# GenDFL-ZT: Generative-AI Decentralized Federated Learning with Zero Trust for Privacy-Preserving Intrusion Detection

## About the Project

GenDFL-ZT is a privacy-preserving network intrusion detection framework that combines Generative AI, Decentralized Federated Learning (DFL), and Zero Trust Security.

The project uses the CICIDS2017 dataset to identify malicious network traffic while reducing the need to share raw data between clients. It simulates six decentralized peers that collaboratively train an intrusion detection model through peer-to-peer gossip communication.

A 1D-CNN model is used for intrusion detection, while a Conditional Variational Autoencoder (cVAE) generates synthetic network traffic to address class imbalance. Differential privacy techniques and Zero Trust peer verification are incorporated to improve privacy and security.

The implementation and experiments are performed using Python in Google Colab.

## Objectives

- Develop a decentralized federated learning framework for network intrusion detection.
- Preserve data privacy by avoiding direct sharing of raw network traffic.
- Improve detection performance using synthetic data generation.
- Implement Zero Trust-based peer verification.
- Detect and mitigate malicious or poisoned peer updates.
- Evaluate the proposed framework using machine learning and security metrics.

## Key Features

- **Decentralized Federated Learning:** Uses peer-to-peer gossip communication between six simulated clients.
- **1D-CNN Model:** Performs network intrusion detection.
- **Generative AI:** Uses a Conditional Variational Autoencoder (cVAE) to generate synthetic network traffic.
- **Differential Privacy:** Applies gradient clipping and Gaussian noise.
- **Zero Trust Security:** Verifies peers before accepting their model updates.
- **Poisoning Attack Simulation:** Evaluates the framework against malicious peer behaviour.
- **Weighted Aggregation:** Uses Metropolis-Hastings-based weighted aggregation.
- **Peer-to-Peer Topologies:** Uses ring and random communication topologies.
- **Traffic-Level Security Actions:** Determines whether traffic should be ALLOWED, RE-AUTHENTICATED, or QUARANTINED.

## Technologies Used

- Python
- TensorFlow
- NumPy
- Pandas
- Scikit-learn
- Imbalanced-learn
- Matplotlib
- Seaborn
- Google Colab

## Dataset

**CICIDS2017 Dataset**

The project uses the CICIDS2017 dataset for network intrusion detection.

The dataset contains benign and malicious network traffic records used to train and evaluate the intrusion detection model.

### Data Preprocessing

The preprocessing steps include:

- Data cleaning and preprocessing.
- Removal of duplicate and invalid records.
- Feature selection using Mutual Information.
- Selection of the top 30 features.
- Min-Max normalization.
- Binary classification of network traffic.
- Distribution of data among six simulated clients using a non-IID Dirichlet distribution.

## System Architecture

The proposed GenDFL-ZT framework consists of the following major components:

1. **Dataset Preprocessing:** Cleans the CICIDS2017 dataset, selects relevant features, and normalizes the data.
2. **Client Distribution:** Distributes the preprocessed data among six simulated peers.
3. **Synthetic Data Generation:** Uses cVAE to generate synthetic traffic samples to address class imbalance.
4. **Local Model Training:** Each peer trains its own 1D-CNN intrusion detection model.
5. **Peer-to-Peer Communication:** Peers exchange model updates through decentralized gossip communication.
6. **Weighted Aggregation:** Applies Metropolis-Hastings-based aggregation to combine model updates.
7. **Zero Trust Verification:** Verifies peers and rejects suspicious or malicious updates.
8. **Privacy Protection:** Applies gradient clipping and Gaussian noise.
9. **Intrusion Detection:** Evaluates network traffic and determines the appropriate security action.

## Methodology

The proposed framework follows these steps:

1. Load the CICIDS2017 dataset.
2. Perform data cleaning and preprocessing.
3. Select the top 30 relevant features using Mutual Information.
4. Normalize the selected features using Min-Max scaling.
5. Distribute the data among six clients using a non-IID Dirichlet distribution.
6. Generate synthetic traffic samples using cVAE.
7. Train local 1D-CNN models at each simulated peer.
8. Exchange model updates through ring and random peer-to-peer topologies.
9. Perform weighted aggregation using the Metropolis-Hastings method.
10. Apply differential privacy techniques.
11. Verify peers using Zero Trust security mechanisms.
12. Evaluate the framework over 10 communication rounds.

## Experimental Scenarios

The framework evaluates the following scenarios:

- **Scenario 1: Decentralized Federated Learning without an attacker**  
  Evaluates the learning process without simulated malicious peers.

- **Scenario 2: Decentralized Federated Learning with a poisoning peer**  
  Evaluates the effect of malicious model updates on the learning process.

- **Scenario 3: Proposed GenDFL-ZT Framework**  
  Evaluates the proposed framework with Zero Trust verification and privacy protection.

- **Baseline Comparison: Centralized SMOTE-based Approach**  
  Provides a baseline for comparison with the proposed approach.

## Evaluation Metrics

The framework evaluates performance using the following metrics:

### Intrusion Detection Metrics

- Accuracy
- Precision
- Recall
- F1-Score
- Detection Latency
- Confusion Matrix

### Security and Privacy Metrics

- Malicious Peer Rejection Rate
- Honest Peer False Rejection Rate
- Attack Blocking Rate
- Benign False Quarantine Rate
- Membership Inference AUC
- Synthetic Data Fidelity

## Results and Screenshots


### 1. Training Performance

<img width="837" height="258" alt="image" src="https://github.com/user-attachments/assets/65536416-d30a-4f45-acbf-1f921d2dee7d" />

### 2. Zero Trust Verification

<img width="1110" height="527" alt="image" src="https://github.com/user-attachments/assets/fd775c5c-e3d9-4308-b0ec-cb4c7b2f1ea2" />


### 3. Final Evaluation Results

<img width="513" height="552" alt="image" src="https://github.com/user-attachments/assets/39b8ceb5-fe2b-4b9b-8f00-924057a5f725" />


## Advantages

- Protects data privacy during collaborative model training.
- Supports decentralized model learning.
- Addresses class imbalance through synthetic data generation.
- Identifies suspicious peers and malicious updates.
- Evaluates resilience against model poisoning attacks.
- Combines intrusion detection with Zero Trust security.

## Limitations

- The six peers are simulated within a single execution environment.
- The project does not implement communication between physically separate machines.
- A physical Software-Defined Networking (SDN) controller is not deployed.
- The results are based on the implemented experimental setup and CICIDS2017 dataset.

## Future Enhancements

- Deploy peers across multiple physical or virtual machines.
- Integrate with a real-time Software-Defined Networking environment.
- Implement real-time network traffic monitoring.
- Improve peer authentication and trust evaluation.
- Extend the framework to additional intrusion detection datasets.
- Evaluate scalability with a larger number of decentralized peers.

## How to Run the Project

This project was implemented and executed using **Google Colab**.

### Step 1: Open the Notebook

Open the project notebook:

`notebooks/GenDFL_ZT_CICIDS2017.ipynb`

### Step 2: Open in Google Colab

Upload the notebook to Google Colab or open it directly from the GitHub repository using Google Colab.

### Step 3: Install Required Libraries

Run the installation commands provided in the notebook to install the required Python libraries.

### Step 4: Upload or Access the Dataset

Download the CICIDS2017 dataset and provide the required dataset files in the location specified in the notebook.

### Step 5: Execute the Notebook

Run all notebook cells sequentially, starting from data preprocessing through model training, decentralized learning, Zero Trust verification, and performance evaluation.

### Step 6: View the Results

Review the generated evaluation metrics, graphs, confusion matrix, and other experimental outputs in Google Colab.

**Note:** The project was developed and tested in Google Colab. The notebook contains the implementation and execution workflow.

## Project Structure

<img width="1199" height="1312" alt="image" src="https://github.com/user-attachments/assets/71928ceb-47dd-4e01-9e69-feb1276692ac" />


## Acknowledgement

We would like to acknowledge the Canadian Institute for Cybersecurity for providing the CICIDS2017 dataset used in this project.

We also acknowledge the developers and contributors of the open-source Python libraries and frameworks that supported the implementation and experimentation of this project.

## Project Team

- **Mrudhula CS**
- **Sirisha P**
- **Dhanashree A**


## License

This project is intended for academic and educational purposes.

