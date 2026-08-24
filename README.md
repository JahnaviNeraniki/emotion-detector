# Emotion Detector

Final project for the IBM AI Engineering course: an emotion detection web application
built with the Watson NLP EmbedAI library and deployed with Flask.

## Project structure

- `EmotionDetection/emotion_detection.py` — calls the Watson NLP emotion prediction
  service and formats the response (anger, disgust, fear, joy, sadness, dominant emotion).
- `EmotionDetection/__init__.py` — package initializer.
- `server.py` — Flask web server exposing the `/emotionDetector` endpoint and the
  front-end page.
- `templates/index.html`, `static/mywebscript.js` — front-end for submitting text
  and displaying results.
- `test_emotion_detection.py` — unit tests covering each dominant emotion.

## Running

```bash
pip install -r requirements.txt
python server.py
```

Then open `http://localhost:5000` in a browser.

## Testing

```bash
python -m unittest test_emotion_detection.py
```

## Static analysis

```bash
pylint server.py EmotionDetection/emotion_detection.py EmotionDetection/__init__.py
```
