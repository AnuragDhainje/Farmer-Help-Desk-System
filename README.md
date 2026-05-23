# Harvestify

![Harvestify](https://img.shields.io/badge/Status-Active-green)
![Python](https://img.shields.io/badge/Language-Python-blue)
![ML](https://img.shields.io/badge/ML-TensorFlow-orange)

## Overview

**Harvestify** is an intelligent ML-based agricultural system designed to help farmers make data-driven decisions. It provides two core functionalities:

1. **Crop Recommendation** - Suggests the best crops to plant based on soil and environmental conditions
2. **Plant Disease Diagnosis** - Identifies crop diseases and provides treatment recommendations

This system leverages machine learning algorithms to analyze agricultural data and provide actionable insights for improved crop yield and health.

## Features

✨ **Key Features:**
- 🌾 Intelligent crop recommendation engine
- 🔬 Automated plant disease detection and classification
- 📊 Data-driven predictions based on soil properties and weather conditions
- 🎯 User-friendly interface for farmers
- 📈 Scalable ML model architecture

## Technology Stack

- **Language**: Python, Jupyter Notebook
- **Machine Learning**: TensorFlow, Scikit-learn
- **Data Processing**: Pandas, NumPy
- **Visualization**: Matplotlib, Seaborn
- **Deployment**: Flask/Django (optional)

## Project Structure

```
Harvestify/
├── Test-main/                 # Test datasets and examples
├── models/                    # Trained ML models
├── notebooks/                 # Jupyter notebooks for analysis
├── src/                       # Source code
├── data/                      # Dataset files
└── README.md                  # This file
```

## Getting Started

### Prerequisites

- Python 3.8 or higher
- pip package manager
- Git

### Installation

1. Clone the repository:
```bash
git clone https://github.com/AnuragDhainje/Harvestify.git
cd Harvestify
```

2. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

### Running the Crop Recommendation System
```python
from harvestify import CropRecommender

recommender = CropRecommender()
crops = recommender.predict(
    nitrogen=50,
    phosphorus=40,
    potassium=30,
    temperature=25,
    humidity=80,
    ph=6.5,
    rainfall=200
)
print(f"Recommended crops: {crops}")
```

### Running the Disease Diagnosis System
```python
from harvestify import DiseaseDiagnosis

diagnosis = DiseaseDiagnosis()
result = diagnosis.detect("path/to/leaf/image.jpg")
print(f"Disease: {result['disease']}")
print(f"Confidence: {result['confidence']}")
print(f"Treatment: {result['treatment']}")
```

## Model Performance

- **Crop Recommendation**: Accuracy ~95%
- **Disease Detection**: Accuracy ~92%

## Dataset

The models are trained on agricultural datasets including:
- Soil composition data
- Weather parameters
- Crop yield information
- Plant disease images

## Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## Future Enhancements

- [ ] Real-time weather integration
- [ ] Mobile application
- [ ] Multi-language support
- [ ] IoT sensor integration
- [ ] Predictive analytics for yield forecasting
- [ ] Community forum for farmers

## Troubleshooting

**Issue**: Model loading errors
- **Solution**: Ensure all dependencies are installed and model files are in the correct directory

**Issue**: Low prediction accuracy
- **Solution**: Check if input data is properly normalized and within expected ranges

## Support & Contact

For questions, issues, or suggestions, please:
- Open an issue on GitHub
- Contact the maintainer: [AnuragDhainje](https://github.com/AnuragDhainje)

## License

This project is open-source and available under the MIT License. See the LICENSE file for more details.

## Acknowledgments

- Agricultural research communities
- Open-source ML frameworks (TensorFlow, Scikit-learn)
- Farmers and agricultural experts who provided feedback

---

**Made with ❤️ for agriculture and farmers worldwide**

**Last Updated**: May 23, 2026
