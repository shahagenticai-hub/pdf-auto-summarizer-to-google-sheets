# PDF Auto Summarizer to Google Sheets

An automated workflow built with **n8n** that takes any uploaded PDF, extracts its content, summarizes it using AI and saves the structured results directly into **Google Sheets** with zero manual work.

## How It Works
1. User uploads a **PDF** through an n8n Form
2. **Extract from File** node pulls all text out of the PDF
3. **OpenRouter AI** reads the text and generates a clean summary
4. **JavaScript Code** node structures the output into Title, Summary and Date fields
5. Structured data is saved as a new row in **Google Sheets** automatically

## Tools Used
- n8n
- OpenRouter
- JavaScript
- Google Sheets

## Real Life Use Cases
- 📚 Researchers summarizing multiple papers and storing results in one sheet
- 🏢 Companies processing incoming PDF reports or proposals automatically
- ⚖️ Law firms extracting key points from legal documents quickly
- 🎓 Students summarizing lecture notes and reference PDFs
- 📰 Content teams organizing article and report summaries in one place
- 🏦 Finance teams processing PDF invoices and financial reports

## Workflow Preview
![PDF Auto Summarizer to Google Sheets](screenshot.png)
