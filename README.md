
# Invoice Field Extraction for Spice Route Restaurant

## Project Overview
This project uses Google's Gemini AI model to extract important
information from restaurant invoices and convert it into structured JSON.

## Objectives
- Generate 20 sample invoices.
- Extract invoice fields using Gemini API.
- Validate extracted JSON using a JSON schema.
- Calculate extraction accuracy.

## Technologies Used
- Python
- Google Gemini API
- Google Colab
- JSON
- JSON Schema

## Extracted Fields
- Supplier Name
- Invoice Number
- Invoice Date
- Line Items
- Subtotal
- Tax
- Total
- Currency

## Dataset
20 sample invoices were generated for testing.

## Validation
All extracted JSON files were checked against the JSON schema.

## Accuracy Results
Overall Accuracy: 100%

## Project Structure
- sample_data/ : Sample invoice files
- outputs/ : Extracted JSON files
- schema.json : JSON validation schema
- expected_fields.json : Expected invoice data
- accuracy_report.txt : Accuracy report

## Conclusion
The project successfully extracted and validated invoice
information from 20 sample invoices using Gemini AI.
