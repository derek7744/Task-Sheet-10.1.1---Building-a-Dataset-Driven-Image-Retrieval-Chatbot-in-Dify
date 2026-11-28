[building_a_dataset_driven_image_retrieval_chatbot_in_dify.md](https://github.com/user-attachments/files/35538147/building_a_dataset_driven_image_retrieval_chatbot_in_dify.md)# Building a Dataset-Driven Image Retrieval Chatbot in Dify

In this activity, you will build a **Dify Chatflow** that uses a local CSV dataset (`catalog.csv`) and local character images as its "brain." Instead of calling an external text-to-image generator, your chatbot will search the dataset, verify whether the user's prompt matches a stored record, extract the image URL using Python, and display the image along with a trace of the matched dataset row.

---

## Architecture Overview

```text
USER INPUT (query)
       │
       ▼
KNOWLEDGE RETRIEVAL (catalog.csv • Vector Search • Top K = 1)
       │
       ▼
CODE NODE (Python3: keyword verification + URL & brain_trace formatting)
       │
       ▼
ANSWER NODE ({{image_md}} + {{brain_trace}})
```

---

## Phase 1: Account & Local Dataset Setup

### Step 1: Create or Log In to Your Dify Account
1. Open your web browser and go to [https://cloud.dify.ai/](https://cloud.dify.ai/).
2. Sign up for a free account or log in to your existing Dify workspace.
3. Confirm you can see the left sidebar navigation (**Home**, **Studio**, **Agents**, **Knowledge**).

### Step 2: Create the Local Dataset Folder and Add Images
1. On your computer, create a dedicated folder named `dify-image-dataset` (for example, on your Desktop or backup folder).
2. Place your character image files inside `dify-image-dataset`—for example:
   * `luffy.jpg` or `luffy.jpeg` (make sure the extension matches your CSV)
   * `goku.png`
   * `zoro.jpg`
   * `naruto.jpg`
   * `doraemon.png`
3. Double-check every image filename and extension in File Explorer so there are no spelling mismatches or double extensions (such as `luffy.jpg.jpg`).

### Step 3: Create and Format `catalog.csv`
1. Inside `dify-image-dataset`, create a file named `catalog.csv`.
2. Use these exact column headers in Row 1:
   * `id,title,tags,visual_traits,asset_ref`
3. Enter one character record per row (`IMG-01` to `IMG-05`), pointing `asset_ref` to `http://localhost:8080/<exact-filename>`. Example rows:

```csv
id,title,tags,visual_traits,asset_ref
IMG-01,Monkey D. Luffy,"luffy, one piece, straw hat, pirate, grin, crossed arms","black messy hair, straw hat with red band, red open vest, yellow buttons, big grin, scar under left eye, blue sky with white clouds, anime illustration",http://localhost:8080/luffy.jpeg
IMG-02,Son Goku,"goku, dragon ball, saiyan, fist, fighting stance, orange gi","spiky black hair, determined expression, orange martial arts gi, blue undershirt, blue wristbands and belt, white background, anime illustration",http://localhost:8080/goku.png
IMG-03,Roronoa Zoro,"zoro, one piece, swordsman, katana, green outfit, scar","short green hair, scar over left eye, green robe, purple sash, three swords with katanas, silver-gray gradient background, anime illustration",http://localhost:8080/zoro.jpg
IMG-04,Naruto Uzumaki,"naruto, uzumaki, shinobi, headband, whiskers, spiral","spiky yellow blond hair, blue eyes, black headband with metal leaf plate, cheek whisker marks, black and orange outfit with red spiral, light cream background with vertical japanese text, anime illustration",http://localhost:8080/naruto.jpg
IMG-05,Doraemon,"doraemon, cat, gadget, bell, blue, round","round blue robotic cat, white face and belly, red collar with yellow bell, white paws, blue sky background, anime illustration",http://localhost:8080/doraemon.png
```

4. Save `catalog.csv` as a standard CSV file inside `dify-image-dataset`.

### Step 4: Start the Local HTTP Image Server
1. Open Command Prompt (`cmd`) or a terminal.
2. Change directory (`cd`) to your `dify-image-dataset` folder path—for example:

```cmd
cd C:\Users\hp\Desktop\dify-image-dataset
```

3. Run the local HTTP server:

```cmd
python -m http.server 8080
```

4. Test in your browser by opening `http://localhost:8080/luffy.jpeg` (or whichever file you mapped to `IMG-01`) to verify the image loads directly from your machine.
5. **Keep this terminal window open** for the entire lab and demo session.

---

## Phase 2: Create the Knowledge Base in Dify

### Step 5: Upload and Index `catalog.csv`
1. In Dify, click **Knowledge** in the left navigation menu, then click **+ Create**.
2. Upload / import your `catalog.csv` file.
3. Under **Chunk Settings** (**General** mode), configure:
   * **Delimiter:** `\n`
   * **Maximum chunk length:** `500`
   * **Chunk overlap:** `1`
   * **Text Pre-processing Rules:** Check **Replace consecutive spaces, newlines and tabs** (leave **Delete all URLs and email addresses** unchecked so your `http://localhost:8080/...` URLs are preserved).
4. Click **Preview Chunk** and verify that your character rows split cleanly into chunks (`5 ESTIMATED CHUNKS` for 5 character rows).
5. Under **Index Method** and **Retrieval Setting** (without enabling **Score Threshold**):
   * **Index Method:** **High Quality**
   * **Search Mode:** **Vector Search**
   * **Top K:** `1`
6. Save and process the document until indexing finishes (`HQ • VECTOR`).

---

## Phase 3: Build, Wire, and Test the Chatflow

### Step 6: Create a Blank Chatflow App
1. Click **Studio** in the left sidebar and click **Create from Blank**.
2. Select **Chatflow**.
3. Give your app a clear name (for example, `ai chatbot image generation`) and click **Create**.

### Step 7: Configure the `USER INPUT` Node
1. Click the **USER INPUT** (`START`) node on the canvas.
2. Verify that `userinput.query` (`String`) is present under **INPUT FIELD**.
3. Set **NEXT STEP** to **Knowledge Retrieval**.

### Step 8: Configure the `KNOWLEDGE RETRIEVAL` Node
1. Click the **KNOWLEDGE RETRIEVAL** node.
2. Set **QUERY TEXT** to `User Input / query` (`String`).
3. Under **KNOWLEDGE BASE**, click **`+`** and choose your indexed `catalog.csv` knowledge base.
4. Do **not** enable **Score Threshold**.
5. Set **NEXT STEP** to **Code**.

### Step 9: Configure the `CODE` Node (Python Extraction & Keyword Check)
1. Click the **Code** node and ensure the runtime is set to **PYTHON3**.
2. Under **INPUT VARIABLES**, configure two inputs:
   * `result` mapped to **Knowledge Retrieval / result** (`Array[Object]`)
   * `query` mapped to **User Input / query** (`String`)
3. Under **OUTPUT VARIABLES**, add two `String` variables:
   * `image_md` (`String`)
   * `brain_trace` (`String`)
4. Paste the following complete Python script into the editor:

```python
def main(result: list, query: str = "") -> dict:
  not_available_msg = "Not available in the brain."
  not_available_trace = (
      "**Dataset Search Result:** Not available in the brain."
  )

  if not result:
    return {
        "image_md": not_available_msg,
        "brain_trace": not_available_trace,
    }

  top_chunk = result[0].get("content", "")

  stop_words = {
      "who",
      "is",
      "what",
      "the",
      "image",
      "of",
      "show",
      "me",
      "a",
      "an",
      "for",
      "with",
      "character",
      "picture",
      "photo",
  }
  clean_query = "".join(
      ch if ch.isalnum() or ch.isspace() else " " for ch in query.lower()
  )
  keywords = [
      w for w in clean_query.split() if len(w) > 2 and w not in stop_words
  ]

  if keywords and not any(kw in top_chunk.lower() for kw in keywords):
    return {
        "image_md": not_available_msg,
        "brain_trace": not_available_trace,
    }

  url = ""
  for token in top_chunk.replace(",", " ").replace(";", " ").split():
    if token.startswith("http://") or token.startswith("https://"):
      url = token.strip('"').rstrip(";")
      break

  image_md = (
      f"![Dataset Match]({url})" if url else "Image URL missing in record."
  )
  brain_trace = (
      "**Dataset 'Brain' Match Used:**\n"
      f"```text\n{top_chunk}\n```"
  )
  return {"image_md": image_md, "brain_trace": brain_trace}
```

### Step 10: Configure the `ANSWER` Node, Preview, and Publish
1. Make sure the connection path on the canvas goes:
   `USER INPUT` → `KNOWLEDGE RETRIEVAL` → `CODE` → `ANSWER` (remove any leftover connection from an old `LLM` node if present).
2. Click the **ANSWER** node, clear any old `LLM / text` variable, and insert:
   * **Line 1:** `Code / image_md` (`{{image_md}}`)
   * **Line 2:** `Code / brain_trace` (`{{brain_trace}}`)
3. Click **Preview** at the top right of Studio and test three kinds of prompts:
   * **Name match:** `"what is the image of luffy?"` → returns the Luffy image and `IMG-01` record.
   * **Trait/tag match:** `"spiky yellow blond hair"` → returns the Naruto image and `IMG-04` record.
   * **Missing character:** `"who is saitama?"` → returns `"Not available in the brain."` instead of a false match.
4. Click **Publish** in the top-right corner once your preview tests work as expected.

---

## Task Sheet 10.1.1 Submission Requirements

To complete **Task Sheet 10.1.1**, submit both of the following as evidence:

1. **GitHub Issue:** Create an issue in the repository containing your published **Dify chatbot link**.
2. **Word Evidence Document (`.docx`):** Upload a `.docx` file containing step-by-step screenshots and proof of your completed setup (dataset folder and `catalog.csv`, active `python -m http.server 8080` terminal, Knowledge Base chunk preview and indexing, Chatflow node configuration, and Preview/Published test results for matching and non-matching prompts).
