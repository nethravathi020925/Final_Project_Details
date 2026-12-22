# Final_Project_Details
CONTEXT-AWARE REST API USAGE ERROR DETECTION AND VALIDATION SYSTEM
Setup Guide: 
Running rest-api-context-project & Pushing to GitHub
1. Extract the Zip FileExtract the downloaded .zip file to a simple location (e.g., Documents\rest-api-context-project).Open that extracted folder in VS Code (File -> Open Folder...).Confirm you can see dashboard.py, evaluation/openapi.yaml, context_awareness/, detect/, classify/, validate/, fix/, and tests/ inside the root folder. 2. Push to Your Own GitHub RepositoryOpen a terminal inside VS Code (Terminal -> New Terminal) and run:Create a .gitignore file in the root folder so you don't upload your virtual environment, API keys, or temp files:Plaintextvenv/
.env
_pycache_/
*.pyc
temp_dashboard_client.py
temp_dashboard_spec.yaml
Initialize Git and push (first create an empty repository on GitHub and copy its URL):PowerShellgit init
git add .
git commit -m "Initial commit: Context-Aware REST API Validation System"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo-name>.git
git push -u origin main
3. Set Up Python Environment & Install DependenciesIn the VS Code terminal (inside rest-api-context-project):Create and activate a virtual environment (Windows PowerShell):PowerShellpython -m venv venvvenv\Scripts\Activate.ps1
(On Mac/Linux, use source venv/bin/activate.)Install required packages:PowerShellpip install -r requirements.txt
(If there is no requirements.txt in the zip, install the core packages directly:)PowerShellpip install streamlit graphviz pyyaml requests flask google-genai pydantic
Install Graphviz system binary (needed so the dependency graph renders in the dashboard):On Windows: install via graphviz.org/download (check "Add Graphviz to the system PATH" during setup), or run winget install Graphviz.Graphviz.Restart VS Code after installing so the terminal picks up the PATH.
4. Configure Your Gemini API KeyGet a free key from Google AI Studio if you don't have one, then set it in the same terminal before running the app:Windows PowerShell:PowerShell$env:GEMINI_API_KEY="your_api_key_here"
Mac/Linux:Bashexport GEMINI_API_KEY="your_api_key_here"
5. Run the DashboardStart the Streamlit app:PowerShellstreamlit run dashboard.py
