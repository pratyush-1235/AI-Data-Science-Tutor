# AI Data Science Tutor

A Streamlit-based AI tutor powered by Google's Gemini API. It provides conversational explanations and structured guidance for data science topics, with industry-oriented context.

## Features

- Conversational AI interface for data science questions.
- Guidance framed around finance, healthcare, retail and manufacturing.
- Chat history display and persistence during local use.
- Dark-mode toggle and sidebar controls.
- Resume feedback workflow for data-science roles.

## Tech stack

- Python and Streamlit
- Google Generative AI (Gemini)
- Pandas and Plotly
- FPDF for PDF-related output
- python-dotenv for local environment configuration

## Run locally

1. Clone the repository:

   ```bash
   git clone https://github.com/pratyush-1235/AI-Data-Science-Tutor.git
   cd AI-Data-Science-Tutor
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   # Windows PowerShell
   .venv\Scripts\Activate.ps1
   # macOS/Linux
   source .venv/bin/activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirement.txt
   ```

4. Create a local `.env` file containing:

   ```env
   GEMINI_API_KEY=your_api_key
   ```

5. Run the app:

   ```bash
   streamlit run app.py
   ```

The app stores chat history in a local `chat_history.json` file. That file is ignored by Git to help keep user conversations out of version control.

## Security

Never commit API keys, local environment files or personal chat history. Configure credentials through environment variables or a secrets manager.
