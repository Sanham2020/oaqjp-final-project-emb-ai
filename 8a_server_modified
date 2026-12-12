
"""
Flask web application for Watson Emotion Detection.
"""

from flask import Flask, render_template, request
from EmotionDetection.emotion_detection import emotion_detector

app = Flask(__name__)


@app.route("/")
def render_index_page():
    """Render the home page."""
    return render_template("index.html")


@app.route("/emotionDetector")
def emo_detector():
    """Analyze the submitted text and display emotion scores."""

    text_to_analyze = request.args.get("textToAnalyze")

    # Check for blank input
    if text_to_analyze is None or text_to_analyze.strip() == "":
        return "Invalid text! Please try again!"

    # Call the emotion detection function
    response = emotion_detector(text_to_analyze)

    # Handle invalid responses
    if response["dominant_emotion"] is None:
        return "Invalid text! Please try again!"

    anger = response["anger"]
    disgust = response["disgust"]
    fear = response["fear"]
    joy = response["joy"]
    sadness = response["sadness"]
    dominant_emotion = response["dominant_emotion"]

    return (
        "For the given statement, the system response is:<br>"
        f"'anger': {anger}<br>"
        f"'disgust': {disgust}<br>"
        f"'fear': {fear}<br>"
        f"'joy': {joy}<br>"
        f"'sadness': {sadness}<br>"
        f"The dominant emotion is {dominant_emotion}."
    )


if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
