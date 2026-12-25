pip install fastapi "uvicorn[standard]" paramiko streamlit pyyaml pydantic sqlalchemy apscheduler pytest httpx

python -c "import fastapi, paramiko, streamlit, yaml, sqlalchemy, apscheduler, pytest; print('ALL DEPENDENCIES INSTALLED SUCCESSFULLY')"


Step 1.4 – Verify installations
Execute:
python -c "import fastapi, paramiko, streamlit, yaml, sqlalchemy, apscheduler, pytest; print('ALL DEPENDENCIES INSTALLED SUCCESSFULLY')"


Expected output:
ALL DEPENDENCIES INSTALLED SUCCESSFULLY


4. Create our initial project structure
Once the dependencies are installed, execute these PowerShell commands:
mkdir backend
mkdir backend\api
mkdir backend\config
mkdir backend\ssh
mkdir backend\monitoring
mkdir backend\database
mkdir backend\security

mkdir dashboard
mkdir dashboard\pages

mkdir config
mkdir tests


Our initial project structure will look like:
InfrastructureMonitor/
│
├── backend/
│   ├── api/
│   ├── config/
│   ├── ssh/
│   ├── monitoring/
│   ├── database/
│   └── security/
│
├── dashboard/
│   └── pages/
│
├── config/
│
├── tests/
│
└── venv/


We will create individual Python files during the next stages.
5. Stage 1 verification checklist
Environment readiness
0/6

[ ] Python 3.11 or 3.12 is installed
[ ] Virtual environment created successfully
[ ] Virtual environment activated
[ ] All Python dependencies installed
[ ] Dependency import test successful
[ ] Project directories created

Your next action
Please complete Stage 1 and share the following information:
1. Python version output.
2. Whether virtual environment activation succeeded.
3. Dependency installation result.
4. Any error messages, if encountered.
Don't proceed to SSH connectivity yet.

Once Stage 1 is verified, we will build the first FastAPI application and test it locally. Then we will establish SSH connectivity to just one UAT Linux server before expanding to the remaining servers.

Our first milestone is simple: successfully connect to one UAT server from your Windows laptop and retrieve its hostname and uptime through our monitoring application.
