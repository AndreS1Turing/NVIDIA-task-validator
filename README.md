# NVIDIA SFT Task Validator

This repository contains the validation tool used to audit and verify the structure, formatting, and metadata of SFT (Supervised Fine-Tuning) data notebooks.

## 📋 Overview

The `NVIDIA_SFT_Task_Validator.ipynb` script scans the current directory for **other** Jupyter Notebooks (`.ipynb`), parses their content, and ensures they adhere to strict formatting guidelines required for the SFT pipeline.

It checks for:

  * **Cell Formatting:** Correct tag syntax and spacing.
  * **Conversation Logic:** Proper sequence of User/System/Assistant turns.
  * **Model Families:** Enforces consistency (either `nemo` or `qwen`, never both).
  * **Metadata Constraints:** Validates word counts and turn counts against defined ranges.
  * **JSON Integrity:** Ensures report cells contain valid, parsable JSON.

## 🚀 Usage

1.  **Place the Validator:** Ensure `NVIDIA_SFT_Task_Validator.ipynb` is in the **same folder** as the task notebooks you want to check.
2.  **Open the Validator:** Open `NVIDIA_SFT_Task_Validator.ipynb` in VS Code or Jupyter.
3.  **Run All Cells:** Execute the script.
4.  **View Report:** The output will appear at the bottom of the notebook in a table format:

<!-- end list -->

```text
STATUS     | FILENAME                       | DETAILS
--------------------------------------------------------------------------------
✅ VALID   : Task_Biology_01.ipynb
❌ INVALID : Task_Physics_02.ipynb
   🔴 [Cell 5] [assistant_nemo_1] - Structure Error
       Reason:  The tag must be followed by exactly one blank line before content.
```

## 📝 Formatting Rules

To ensure your notebook passes validation, adhere to the following rules:

### 1\. Cell Headers

Every cell must begin with a **bold tag** followed immediately by a **blank line**.

  * **Format:** `**[tag_name]**`
  * **Example:**
    ```markdown
    **[user]**

    Write a python script to calculate the Fibonacci sequence.
    ```

### 2\. Supported Tags

The validator accepts specific tags in specific orders.

#### Conversation Section

  * `[system]`
  * `[user]`
  * `[assistant]`
  * `[turn_metadata]` (Must appear immediately before the *final* `[assistant]` response).

#### Model Comparison Section

After the conversation, the notebook must contain Model Evaluation blocks.

  * **Single Family Rule:** You must use **EITHER** `nemo` **OR** `qwen` tags throughout the notebook. You cannot mix them.
  * **Block Structure:** Blocks must occur in groups of 3 in this exact order:
    1.  `[assistant_{FAMILY}_{INDEX}]`
    2.  `[assistant_{FAMILY}_{INDEX}_validation_report]`
    3.  `[assistant_{FAMILY}_{INDEX}_human_report]`

### 3\. Metadata & Ranges

The first cell of your notebook defines constraints. The validator parses natural language ranges (e.g., "Over 5", "10-20", "Up to 50").

**Supported Keys:**

  * `Conversation length`: Number of user turns.
  * `System prompt length`: Word count of system prompts.
  * `User prompt length`: Average word count of user prompts.

### 4\. JSON Requirements

The following cells **must** contain a valid JSON block enclosed in markdown code fences (` ```json ` ... ` ``` `):

  * `[turn_metadata]`
  * `[assistant_..._validation_report]`
  * `[assistant_..._human_report]`

## 🔍 Common Errors & Troubleshooting

| Error Type | Cause | Fix |
| :--- | :--- | :--- |
| **Format Error** | Missing bolding or blank lines. | Ensure top line is `**[tag]**` and line 2 is empty. |
| **Structure Error** | `[turn_metadata]` is missing or misplaced. | Move `[turn_metadata]` to the cell right before the final `[assistant]`. |
| **Mixed Families** | Found both `nemo` and `qwen` tags. | Stick to one model family per notebook. |
| **Sequence Error** | Blocks are out of order. | Ensure the order is Response -\> Validation -\> Human Report. |
| **JSON Syntax Error** | Invalid JSON formatting. | Check for missing commas, unclosed braces, or trailing commas in your JSON. |
| **Length Error** | Word/Turn count violation. | Check the metadata ranges in Cell 1 and adjust your content. |

## 🛠 Requirements

  * Python 3
  * Standard libraries: `os`, `json`, `re`