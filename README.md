# 🚗 Car Evaluation Predictor

Pick a car's specs (price, maintenance cost, doors, seats, boot size, safety) and two models tell you how acceptable that car is: **unacc**, **acc**, **good** or **vgood**.

It's a small side-by-side comparison: a neural network and an SVM trained on the same data, so you can see where they agree and where they don't.

🔗 **Live app:** https://nn-deploy-4yycqwnjwxgethqjvnreka.streamlit.app/

## 🧠 The models

- **Neural network (MLP):** Keras, 32 → 16 → 4 neurons, ReLU + softmax, trained for 50 epochs. Shows a confidence score with each prediction
- **SVM:** scikit-learn `SVC` with an RBF kernel, trained on the same scaled features

Both use the [UCI Car Evaluation dataset](https://archive.ics.uci.edu/dataset/19/car+evaluation) (6 categorical features, 4 classes), ordinal encoded and standard scaled, with a stratified 80/20 train/test split.

## 🚀 Run it locally

```bash
pip install -r requirements.txt
streamlit run app.py
```

The trained models and encoders are already in the repo, so the app runs straight away. To retrain them from scratch (it downloads the dataset, so you need internet):

```bash
python save_models.py
```

## 📎 More

- 📄 Report: [NN Report (PDF)](https://github.com/user-attachments/files/25188018/NN.-.Report.pdf)
- 📓 Training notebook: [NN Model training code](https://github.com/user-attachments/files/25188058/NN.Model.traning.Code.ipynb)

## 🧰 Built with

Python · TensorFlow / Keras · scikit-learn · pandas · Streamlit
