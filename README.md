# AI Document Extractor

This workflow automatically extracts structured data from uploaded documents using AI.

## 🚀 Features

- Watches a Google Drive folder
- Detects new files (invoices)
- Downloads documents
- Extracts key data using AI
- Stores results in Google Sheets

## 🧠 How It Works

1. Monitors a specific Google Drive folder
2. When a new file is added:
   - Downloads the document
   - Sends it to an AI model
3. Extracts:
   - Supplier name
   - Date
   - Total value
4. Appends structured data to a spreadsheet

## 🤖 AI Processing

The model is instructed to return **pure JSON output**, which is parsed and stored.

## ⚠️ Notes

- Output parsing includes cleanup for formatting inconsistencies
- In production, stricter validation would be recommended

## 🛠️ Tech Stack

- n8n
- Google Drive API
- Google Sheets API
- Google Gemini (LLM)

---

## 📸 Workflow

![workflow](./ai-document-extractor.png)
