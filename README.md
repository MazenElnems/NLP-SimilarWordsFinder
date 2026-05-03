# NLP Similar Words Finder

This project demonstrates **finding similar words** with **Word2Vec trained from scratch** (no pretrained embeddings). The main artifact is a Jupyter notebook that:

- Downloads the **text8** corpus via [Gensim’s downloader](https://radimrehurek.com/gensim/auto_examples/howtos/run_downloader_api.html).
- **Trains** a **Skip-gram** (`sg=1`) Word2Vec model with fixed settings (vector size 100, window 5, `min_count` 5, 4 workers, 10 epochs).
- Exposes helpers for **most similar words**, **pairwise similarity**, **word analogies** (e.g. king − man + woman), and **vocabulary checks**.
- Lets you **save** the model to `word2vec_text8.model` and **reload** it later.

The notebook file lives next to this folder (project root): `Similar_Words_Finder_using_Word2Vec_Trained_from_Scratch.ipynb`.

## Prerequisites

- **Python 3.8+** (3.10+ recommended)
- **Internet** on the first run (to download `text8` if it is not cached yet)
- **pip** and optionally **Jupyter** or **VS Code** with the Jupyter extension

## How to run locally

1. Open a terminal and go to the project directory (the folder that contains the notebook):

   ```bash
   cd "path/to/Project"
   ```

2. Create a virtual environment (recommended):

   ```bash
   python -m venv .venv
   ```

   Activate it:

   - **Windows (PowerShell):** `.venv\Scripts\Activate.ps1`
   - **macOS/Linux:** `source .venv/bin/activate`

3. Install dependencies:

   ```bash
   pip install -U pip gensim notebook
   ```

4. Start Jupyter and open the notebook:

   ```bash
   jupyter notebook
   ```

   Choose `Similar_Words_Finder_using_Word2Vec_Trained_from_Scratch.ipynb`, then **Run → Run All** (or run cells top to bottom).

   **Alternative:** In **VS Code** or **Cursor**, open the `.ipynb` file and use **Run All** from the notebook toolbar.

5. Training **text8** with 10 epochs may take **several minutes** the first time. After the “Save & Load Model” section runs, you should see **`word2vec_text8.model`** in the working directory.

6. The **interactive** cell asks for a word in the terminal/notebook prompt; enter a word that exists in the trained vocabulary for best results.

## Notes

- If a word was too rare for `min_count=5`, it will not appear in the vocabulary; the notebook’s helpers explain that case instead of crashing.
- Re-running training overwrites `word2vec_text8.model` if you execute the save cell again.
