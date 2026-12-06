# AI Data Visualization Agent

![AI Data Visualization Agent start screen](docs/screenshot.png)

A Streamlit app that lets you ask questions about a CSV file in plain English. A Together AI language model writes Python analysis code for your question, and the code runs in an [E2B](https://e2b.dev) cloud sandbox. The resulting charts and output appear in the app.

## How it works

1. Upload a CSV file. The app previews the first rows, or the full dataset if you tick the box.
2. Type a question, for example "plot monthly sales by region".
3. The app sends the question and the dataset path to the selected Together AI model.
4. Python code is extracted from the model's response and executed inside an E2B sandbox.
5. Any generated images or matplotlib figures are displayed in the app, along with the model's explanation.

## Tech stack

Python · Streamlit · Together AI · E2B Code Interpreter · Pandas · Matplotlib · Pillow

## Run locally

```bash
pip install -r requirements.txt
streamlit run ai_visual.py
```

Enter your **Together AI API key** and **E2B API key** in the sidebar, choose a model, then upload a CSV.

## Notes

- API keys are entered in the UI at runtime and are not stored in the repository.
- The generated code runs in E2B's remote sandbox, not on your machine.
- This is a prototype. Review the generated analysis before relying on it.

## License

[MIT](LICENSE)
