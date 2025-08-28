# Fashion Attribute Extraction from Dress Images  

This project demonstrates an end-to-end workflow for extracting **fashion attributes** from dress images using AI-powered vision analysis. The process includes image URL validation, analysis via free vision APIs, terminology standardization, and structured data output.  

---  

## Objective  

Extract four key fashion attributes—**neckline, silhouette, waistline, sleeves**—from a set of dress images, ensuring cleaned, accurate, and standardized results using **industry-standard terminology**.  

---  

## Workflow  

### 1. Image Validation and Cleaning  

- Load image URLs from a file (e.g., CSV, JSON, or Python list).  
- For each URL:  
    - Verify accessibility (HTTP 200 and valid image file).  
    - Skip broken or inaccessible links.  

### 2. AI-Powered Attribute Extraction  

- Use free AI vision tools (e.g., Groq API).  
- For each image:  
    - Extract the following attributes:  
        - **Neckline**: Sweetheart, V-neck, Crew, Halter, etc.  
        - **Silhouette**: A-line, Mermaid, Sheath, Ball gown, etc.  
        - **Waistline**: Empire, Natural, Drop waist, etc.  
        - **Sleeves**: Sleeveless, Cap sleeves, Long sleeves, Puff sleeves, etc.  

### 3. Data Validation and Distribution Analysis  

- Map and correct attributes to standard fashion terms.  
- Remove duplicates and ambiguous results.  
- Ensure consistency in terminology (e.g., "A-line" instead of "aline").  

### 4. Structured Output  

- Export results as CSV or JSON with the following fields:  
    - `image_url`  
    - `neckline`  
    - `silhouette`  
    - `waistline`  
    - `sleeves`  

---  

This structured approach ensures accurate and standardized extraction of fashion attributes from dress images.  