# Multimodal Emotion Recognition from Bengali Videos using Deep Learning

## 📖 Introduction
This project develops a robust multimodal emotion recognition system for Bengali videos by integrating both audio and facial cues. The system classifies four basic emotions: **Happy, Neutral, Anger, and Sad**. It addresses the scarcity of Bengali-specific affective computing resources through a novel audio-video dataset and leverages multimodal fusion to improve recognition accuracy.

## 🎯 Motivation
- Bengali is the 7th most spoken language globally but lacks extensive emotion recognition research.
- A multimodal system improves emotion detection accuracy over single-modality approaches.
- Potential applications include virtual assistants, customer feedback analysis, and enhanced human-computer interaction in Bengali.

## 📚 Literature Review Summary
| Year | Key Contribution | Limitations |
|------|------------------|-------------|
| 2023 | Attention-based fusion of facial and speech features | Weak on rare emotions; scalability issues |
| 2024 | Audiovisual fusion with LSTM and temporal dynamics | Fusion may weaken strong signals |
| 2025 | Multi-attention network for real-world videos | Confuses similar emotions; sensitive to noise |

## 🗂️ Dataset: B-VED (Bangla Emotional Video & Audio Dataset)
- **Source**: Bengali drama clips
- **Emotions**: 4 (Angry, Happy, Neutral, Sad)
- **Actors**: 20+
- **Videos**: 600 total (150 per emotion)

## ⚙️ Methodology
1. **Data Collection**: Bengali drama clips
2. **Preprocessing**:
   - Audio extraction & noise reduction
   - Frame extraction & normalization
3. **Model Training**:
   - Audio: Wav2Vec2
   - Video: ResNet18
4. **Fusion**: Confidence-weighted late fusion
5. **Evaluation**: Accuracy, Precision, Recall, F1-Score

## 🔧 Implementation

### Audio Processing
- **Resampling**: 16 kHz
- **Normalization**: Mean normalization
- **Denoising**: Demucs for background music removal
- **Model**: Wav2Vec2-base-960h

### Video Processing
- **Architecture**: ResNet18
- **Input**: 224x224x3 face images
- **Training**: Fine-tuned on ImageNet with emotion labels

### Multimodal Fusion
- **Strategy**: Confidence-weighted late fusion
- **Logic**:
  - Both confident & agree → use prediction
  - Both confident & disagree → average probabilities
  - One confident → use confident modality
  - Neither confident → average probabilities

## 📊 Results

### Audio Model Performance
| Emotion | Precision | Recall | F1-Score |
|---------|-----------|--------|----------|
| Angry   | 0.93      | 0.79   | 0.86     |
| Happy   | 0.65      | 0.67   | 0.66     |
| Neutral | 0.65      | 0.70   | 0.67     |
| Sad     | 0.80      | 0.83   | 0.81     |
| **Accuracy** | | | **0.75** |

### Video Model Performance
| Emotion | Precision | Recall | F1-Score |
|---------|-----------|--------|----------|
| Angry   | 0.74      | 0.87   | 0.80     |
| Happy   | 0.86      | 0.96   | 0.91     |
| Neutral | 0.78      | 0.72   | 0.75     |
| Sad     | 0.89      | 0.69   | 0.78     |
| **Accuracy** | | | **0.81** |

### Multimodal Fusion Performance
- **Overall Accuracy**: **88%** (+7% over video-only, +12% over audio-only)
- **Neutral Recognition**: 100% precision
- **Happy Recognition**: 96% precision
- **Macro F1-Score**: ~0.97

## ✨ Key Contributions
1. **Improved Accuracy**: Multimodal fusion outperforms unimodal approaches
2. **Transfer Learning Insights**: Effective strategies for low-resource settings
3. **Novel Bengali Dataset**: First publicly available Bengali multimodal emotion dataset
4. **Cross-Cultural Applications**: Adaptable methodology for other under-resourced languages

## 🚧 Challenges & Future Directions
### Challenges
- Data scarcity for Bengali affective computing
- Class imbalance and representative sampling
- Model optimization for real-world conditions

### Future Work
- Expand emotion labels to include nuanced emotions
- Collect more spontaneous, real-world data
- Investigate advanced fusion techniques (cross-modal attention)
- Develop lightweight models for real-time applications
- Explore cross-language transfer learning

## 📄 Reference
1. Mamieva et al. (2023) - Multimodal Emotion Detection via Attention-Based Fusion
2. Salas-Cáceres et al. (2024) - Multimodal Emotion Recognition with Temporal Dynamics
3. Moorthy & Moon (2025) - Hybrid Multi-Attention Network for Audio-Visual Emotion Recognition

---
**Authors**: Anik Kanti Bormon, Dipalok Sen, Nafis Emran Khan  
**Supervisor**: Plabon Talukder  
**Institution**: Department of CSE, Metropolitan University, Bangladesh  
**Batch**: 55th  
