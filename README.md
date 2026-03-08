# Language Translator App

A simple and elegant web-based language translation tool built with Flask and Google Translate API.

## Features

- 🌍 Support for 100+ languages
- 🔄 Auto-detect source language
- 💻 Modern Bootstrap UI
- ⚡ Fast and responsive

## Installation

1. Clone or download this repository

2. Create a virtual environment:
```bash
python3 -m venv venv
```

3. Activate the virtual environment:
```bash
source venv/bin/activate  # On Linux/Mac
# or
venv\Scripts\activate  # On Windows
```

4. Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

1. Activate the virtual environment (if not already activated):
```bash
source venv/bin/activate
```

2. Run the application:
```bash
python app.py
```

3. Open your browser and navigate to:
```
http://127.0.0.1:5000
```

4. Enter text, select source and target languages, and click "Translate"!

## Project Structure

```
translator_app/
├── app.py              # Flask application
├── templates/          # HTML templates
│   └── index.html
├── static/            # Static files (CSS, JS)
│   └── css/
│       └── style.css
├── requirements.txt   # Python dependencies
├── .gitignore        # Git ignore file
└── README.md         # This file
```

## Technologies Used

- **Flask** - Web framework
- **googletrans** - Translation API
- **Bootstrap 5** - UI framework

## License

Free to use for personal and educational purposes.
