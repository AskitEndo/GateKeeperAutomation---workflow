# The Gatekeeper: AI-Powered Hackathon Triage System

### 🚨 The Crisis

In 2024, **BrinHack** faced an operational bottleneck. 48 hours before the event, registrations surged by **600%** (200 -> 1,200+). We had 150 spots.
The manual review team (4 people) could technically review 1 application every 3 minutes.

- **Time required:** 60 hours.
- **Time available:** 24 hours.

We were going to lose our best candidates because they would be stuck in a queue behind hundreds of spam applications.

### 🛠 The Solution

I built **The Gatekeeper**, an automated n8n workflow that uses **AI-Powered Validation** to filter candidates completely offline.

**The Logic:**
Instead of a human reading "I want to learn," the system performs an intelligent analysis:

1.  **Local Data Processing:** Reads candidate data from `hackathon_applicants_500.csv` in the same directory - no external API calls for data fetching.
2.  **AI Motivation Analysis:** Uses **Google Gemini Flash** to analyze each motivation statement.
    - _Logic:_ Evaluates the depth and authenticity of the motivation (scores 0-10).
    - _Spam Detection:_ Identifies generic, AI-generated, or low-effort responses.
3.  **Score-Based Filtering:** Applies simple, effective criteria:
    - Score > 2 AND not spam: **ACCEPTED**
    - Score ≤ 2 OR spam detected: **REJECTED**
4.  **Offline Results:** Writes all decisions to `applicant_result.csv` with columns:
    - Applicant Name
    - Email (for contacting accepted candidates)
    - AI Score (0-10 quality rating)
    - Decision (ACCEPTED/REJECTED)

### ⚡ Impact

- **Processed 500+ applicants in minutes.**
- Completely offline operation - no data leaves your system except AI API calls.
- Results stored locally in structured CSV format.
- Zero manual review needed for clear-cut cases.

### 📂 Repository Structure

- `The Gatekeeper - Hackathon AI Filter.json` -> The n8n automation workflow file.
- `hackathon_applicants_500.csv` -> Sample dataset with applicant information (anonymized data).
- `applicant_result.csv` -> Output file containing filtering decisions.
- `.env.example` -> Template for environment variables configuration.
- `.gitignore` -> Protects sensitive files from being committed to Git.
- `README.md` -> This documentation.

### 🚀 How to Run

#### Setup Environment Variables

1.  **Copy the environment template:**

    ```bash
    cp .env.example .env
    ```

2.  **Get your Gemini API Key:**

    - Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
    - Create a new API key
    - Copy the key

3.  **Configure your `.env` file:**
    Open `.env` and replace `your_api_key_here` with your actual API key:
    ```env
    GEMINI_API_KEY=your_actual_api_key_here
    ```

#### Run the Workflow

1.  Install n8n: `npm install -g n8n` or use n8n Cloud.

2.  **Set environment variables in n8n:**

    - **Option A (Recommended):** Set environment variable in your system before starting n8n:

      ```bash
      # Windows PowerShell
      $env:GEMINI_API_KEY="your_api_key_here"
      n8n start

      # Linux/Mac
      export GEMINI_API_KEY="your_api_key_here"
      n8n start
      ```

    - **Option B:** Use n8n's environment variable feature:
      - Settings → Environments → Add variable: `GEMINI_API_KEY`

3.  Import `The Gatekeeper - Hackathon AI Filter.json` into n8n.

4.  Ensure `hackathon_applicants_500.csv` is in the same directory as the workflow execution path.

5.  Run the workflow - results will be written to `applicant_result.csv`.

### 📊 Data Structure

**Input (hackathon_applicants_500.csv):**

- Timestamp
- Applicant Name
- Email
- GitHub URL
- College
- Motivation Statement
- Years Exp

**Output (applicant_result.csv):**

- Applicant Name
- Email
- AI Score
- Decision (ACCEPTED/REJECTED)

### 🔒 Privacy & Security

This workflow operates completely offline for data processing:

- Reads applicant data from local CSV file
- Only sends motivation statements to Gemini API for analysis
- Writes results to local CSV file
- No applicant data sent to external webhooks or third-party services
- Maintains confidentiality of candidate information

**🔐 API Key Security:**

- **NEVER** commit `.env` file to Git (already in `.gitignore`)
- API key is stored in environment variable, not in workflow JSON
- Share `.env.example` (template) with collaborators, not `.env` (actual keys)
- Before pushing to GitHub, always verify `.env` is not staged:
  ```bash
  git status  # Ensure .env is not listed
  ```
