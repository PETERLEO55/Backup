## 2. Architecture

The service uses a dual-path extraction architecture to optimize processing time and cloud API consumption.

**Processing workflow:**

1. Receive and validate document uploads through FastAPI.
2. Inspect PDF content to identify digitally generated versus scanned documents.
3. Route digital PDFs to local vector-based extraction using PyMuPDF.
4. Route scanned documents and image uploads to Azure AI Document Intelligence.
5. Reconstruct Arabic text and normalize extracted values.
6. Apply extraction quality checks and return standardized JSON responses.

### Architecture Diagram

```mermaid
flowchart TD
    A[Client Document Upload] --> B[FastAPI Gateway]
    B --> C[File Validation]
    C --> D{Document Type Detection}
    D -->|Digital PDF| E[PyMuPDF Vector Extraction]
    D -->|Scanned PDF / Image| F[Azure AI Document Intelligence]
    E --> G[Text Normalization]
    F --> G
    G --> H[Arabic RTL Reconstruction]
    H --> I[Date and Field Normalization]
    I --> J[Quality Validation]
    J --> K[Standardized JSON Response]
```

## 3. Key Technical Contributions
