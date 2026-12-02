# Chest X-ray Pneumonia Classification

A B DATA 497 computer vision final project by Siri Suwannatee. It compares chest X-ray classification models across three labels: normal, bacterial pneumonia, and viral pneumonia. The Streamlit demo uses the included YOLOv26 checkpoint.

- [Project presentation](CXR-Pneumonia-Classification.pdf)
- [Training and evaluation notebook](CXR_Pneumonia_training.ipynb)
- [Streamlit app](web_app.py)
- [Sample images](test_data/)

## Run the demo

From the repository root, install the Python dependencies and start Streamlit:

```sh
python -m pip install -r requirements.txt
python -m streamlit run web_app.py
```

Choose one of the sample images in `test_data/` to see the model's predicted class and scores. This is a classroom prototype for exploring image classification, not a clinical diagnostic tool.

The training notebook was written for Google Colab and uses Colab paths and Google Drive for training data and outputs.

## Data source

The chest X-ray dataset is [Labeled Optical Coherence Tomography (OCT) and Chest X-Ray Images for Classification](https://data.mendeley.com/datasets/rscbjbr9sj/2), version 2, by Daniel Kermany, Kang Zhang, and Michael Goldbaum. The publisher lists the dataset under CC BY 4.0. The full training dataset is available from the publisher.
