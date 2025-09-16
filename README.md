# Sentiment Analysis App

This is a simple web application built with Python, Streamlit, and the TextBlob library to analyze the sentiment of a given sentence. The app classifies the text as positive, negative, or neutral and displays a sentiment score.

## ✨ Features

* **Real-time Analysis:** Get instant sentiment analysis of your text as you type.
* **Sentiment Score:** See a numerical polarity score that represents the sentiment intensity.
* **Simple UI:** A clean and user-friendly interface powered by Streamlit.

## 📸 Screenshot

_Insert a screenshot of the app here_

![App Screenshot]<img width="963" height="547" alt="ex img" src="https://github.com/user-attachments/assets/d831e572-5fb6-41cf-9751-a86ec47d4fd5" />


---

## 🚀 How to Run Locally

Follow these steps to set up and run the app on your local machine.

### Prerequisites

* Python 3.6+
* pip (Python's package installer)

### Installation

1.  **Clone the Repository**
   
2.  **Create a Virtual Environment**
    It's recommended to use a virtual environment to manage dependencies.
    ```sh
    python -m venv venv
    ```

3.  **Activate the Virtual Environment**
    -   **On macOS/Linux:**
        ```sh
        source venv/bin/activate
        ```
    -   **On Windows (Command Prompt):**
        ```sh
        venv\Scripts\activate
        ```

4.  **Install Required Libraries**
    Install Streamlit and TextBlob using pip.
    ```sh
    pip install streamlit textblob
    ```
    Don't forget to download the TextBlob data corpora.
    ```sh
    python -m textblob.download_corpora
    ```

5.  **Run the App**
    With the virtual environment active, run the Streamlit app.
    ```sh
    streamlit run app.py
    ```
    Your app should now open in your web browser.

---

## 💡 How It Works

The app uses the **TextBlob** library, which has a built-in sentiment analysis feature. When you enter a sentence, TextBlob calculates a **polarity score** ranging from **-1.0** (most negative) to **1.0** (most positive). The app then uses this score to determine if the sentiment is positive, negative, or neutral.

## 🛠️ Technologies Used

* **Python**
* **Streamlit**
* **TextBlob**
