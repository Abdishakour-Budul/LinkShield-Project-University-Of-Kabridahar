## Project Structure

The project is organized into the following directories and files:

```text
LinkShield/
│
├── app.py
├── requirements.txt
├── README.md
│
├── detector/
│   ├── url_analyzer.py
│   ├── classifier.py
│   └── feature_extractor.py
│
├── database/
│   └── database.py
│
├── models/
│   └── phishing_model.pkl
│
├── templates/
│   ├── index.html
│   ├── results.html
│   ├── statistics.html
│   ├── history.html
│   └── admin.html
│
└── static/
    ├── css/
    │   └── style.css
    │
    ├── js/
    │   └── main.js
    │
    └── images/
```

Directory Description

- **app.py:** Main Flask application and application routes.
- **requirements.txt:** List of required Python packages.
- **detector/:** Contains URL analysis, feature extraction, and classification modules.
- **database/:** Handles database connections and data storage.
- **models/:** Stores the trained Machine Learning model.
- **templates/:** Contains the HTML pages of the application.
- **static/:** Contains CSS, JavaScript, and image files.
- **README.md:** Provides project information and documentation.
