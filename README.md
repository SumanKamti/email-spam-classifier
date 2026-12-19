# Email Spam Classifier

A Flask app that classifies email text as **spam** or **ham** (legitimate mail). It uses TF-IDF and logistic regression to answer a practical question — how much spam can a text-only filter catch, and how often does it flag legitimate mail?

On 5,493 held-out messages, the model caught **2,743 of 2,757 spam emails** and incorrectly flagged **61 of 2,736 legitimate emails**.

## Demo

Enter a subject, a message body, or both and click **Check**. The percentage always estimates the probability of **spam**, even when the label is HAM. These local screenshots use fictional messages.

| Email form | Prize offer | Team meeting |
|:---:|:---:|:---:|
| ![Empty email form](docs/screenshots/form.png) | ![Spam prediction with 96.7% spam probability](docs/screenshots/spam.png) | ![Ham prediction with 3.0% spam probability](docs/screenshots/ham.png) |

## Run locally

Use Python 3.11 and Git. The trained model and vectorizer are included, so you can run the app without opening a notebook.

```bash
git clone https://github.com/SumanKamti/email-spam-classifier.git
cd email-spam-classifier
python -m venv .venv
```

Activate the environment with `.\.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` on macOS and Linux. Then run the following from the repository root.

```bash
python -m pip install -r requirements.txt
python app/app.py
```

Open [localhost on port 8000](http://127.0.0.1:8000/). Use sample messages and avoid pasting confidential email.

### JSON API

Send a non-empty string to `POST /predict`. This example uses a Bash shell.

```bash
curl http://127.0.0.1:8000/predict \
  -H 'Content-Type: application/json' \
  -d '{"text":"Project meeting on Thursday Please review the attached budget before our team meeting on Thursday at 10 am. Thanks, Maya"}'
```

```json
{"label":"ham","probability":0.029678611948248067}
```

The API returns spam probability on a 0–1 scale. Missing, blank or non-string input returns HTTP 400.

## How it works

```mermaid
flowchart LR
    A[HTML form] --> B[Flask]
    C[JSON request] --> B
    B --> D[Trim and lowercase]
    D --> E[TF-IDF vectorizer]
    E --> F[Logistic regression]
    F --> G[Label and spam probability]
    G --> H[HTML or JSON response]
```

- **Python and Flask** handle both routes. The form joins the subject and body before classification. Jinja renders the result in the HTML/CSS page.
- **scikit-learn** converts words and adjacent word pairs into weighted features. Logistic regression combines their weights to estimate spam probability.
- **Joblib** loads both fitted objects from [models/](models/) at startup. Only load model files from a trusted source.
- **pandas and Matplotlib** support data cleaning and exploratory plots in the notebooks.

## Dataset and training

The included Enron CSV contains 27,464 labeled messages. Removing missing or blank text leaves **13,784 spam** and **13,678 ham** messages. The repository does not record the exact upstream dataset version.

The [training notebook](feature_extraction_%26_model_trainig_%26_model_evaluation.ipynb) uses a stratified 80/20 split with seed 42. It fits TF-IDF on the 21,969 training messages only, excluding terms found in fewer than three messages or more than 90% of them. The resulting 260,089 features feed a logistic regression model with balanced class weights and a limit of 1,000 iterations.

To explore or retrain, install the optional notebook tools in the same environment and launch Jupyter from the repository root.

```bash
python -m pip install jupyterlab "pandas<3" matplotlib
python -m jupyterlab
```

Start with [EDA.ipynb](EDA.ipynb) for class balance and message lengths. Running the training notebook replaces both files in `models/`.

## Evaluation

The saved model reproduced the notebook's test results. Precision, recall and F1 treat spam as the positive class.

| Accuracy | Precision | Recall | F1 |
|---:|---:|---:|---:|
| 98.63% | 97.82% | 99.49% | 98.65% |

| Actual class | Predicted ham | Predicted spam |
|---|---:|---:|
| Ham | 2,675 | 61 |
| Spam | 14 | 2,743 |

## Limitations and next steps

The test messages come from the same historical corpus as the training data. Performance on recent email is unknown. The classifier reads text only and cannot inspect attachments or verify sender identity.

A useful next experiment would be to test on newer messages and compare decision thresholds to see how many false alarms can be avoided for each additional spam message missed.

## Credits

Suman and Sagar are credited in the app. See the [GitHub contributors](https://github.com/SumanKamti/email-spam-classifier/graphs/contributors) for commit history.
