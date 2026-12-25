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


from fastapi import FastAPI
from datetime import datetime, timezone

app = FastAPI(
    title="Infrastructure Monitoring API",
    description="Centralized monitoring for SIT, UAT and Production",
    version="1.0.0"
)


@app.get("/")
def home():
    return {
        "application": "Infrastructure Monitor",
        "message": "Monitoring API is running",
        "timestamp": datetime.now(timezone.utc).isoformat()
    }


@app.get("/health")
def health_check():
    return {
        "status": "UP",
        "service": "Infrastructure Monitoring API"
    }


@app.get("/api/v1/environments")
def get_environments():
    return {
        "environments": ["UAT"],
        "message": "Environment configuration loaded"
    }


@app.get("/api/v1/monitoring/status")
def monitoring_status():
    return {
        "monitoring_active": False,
        "message": "Monitoring engine is not started yet",
        "last_execution": None
    }




-----------



import paramiko
from pathlib import Path


class SSHConnectionError(Exception):
    pass


class SSHManager:

    def __init__(self, timeout=10):
        self.timeout = timeout

    def execute_command(self, ssh, command):
        try:
            stdin, stdout, stderr = ssh.exec_command(
                command,
                timeout=self.timeout
            )

            output = stdout.read().decode("utf-8", errors="replace")
            error = stderr.read().decode("utf-8", errors="replace")
            exit_code = stdout.channel.recv_exit_status()

            if exit_code != 0:
                raise SSHConnectionError(
                    f"Command failed: {error.strip()}"
                )

            return output.strip()

        except Exception as exc:
            if isinstance(exc, SSHConnectionError):
                raise
            raise SSHConnectionError(
                f"Remote command execution failed: {exc}"
            ) from exc

    def get_server_information(
        self,
        host,
        username,
        password,
        port=22
    ):
        ssh = paramiko.SSHClient()

        # Load previously verified SSH host keys.
        known_hosts = Path.home() / ".ssh" / "known_hosts"

        if not known_hosts.is_file():
            raise SSHConnectionError(
                "SSH known_hosts file not found. "
                "Verify and register the server host key first."
            )

        ssh.load_host_keys(str(known_hosts))

        # Never automatically trust an unknown server.
        ssh.set_missing_host_key_policy(
            paramiko.RejectPolicy()
        )

        try:
            ssh.connect(
                hostname=host,
                port=port,
                username=username,
                password=password,
                timeout=self.timeout,
                banner_timeout=self.timeout,
                auth_timeout=self.timeout,
                allow_agent=False,
                look_for_keys=False
            )

            hostname = self.execute_command(
                ssh, "hostname"
            )

            uptime = self.execute_command(
                ssh, "uptime"
            )

            os_release = self.execute_command(
                ssh, "cat /etc/os-release"
            )

            return {
                "hostname": hostname,
                "uptime": uptime,
                "os_release": os_release,
                "connection_status": "CONNECTED"
            }

        except paramiko.AuthenticationException as exc:
            raise SSHConnectionError(
                "SSH authentication failed. Verify credentials."
            ) from exc

        except paramiko.BadHostKeyException as exc:
            raise SSHConnectionError(
                "SSH host key mismatch. Verify with your administrator."
            ) from exc

        except paramiko.SSHException as exc:
            raise SSHConnectionError(
                f"SSH protocol error: {exc}"
            ) from exc

        except OSError as exc:
            raise SSHConnectionError(
                f"Network or connection error: {exc}"
            ) from exc

        finally:
            ssh.close()



Once Stage 1 is verified, we will build the first FastAPI application and test it locally. Then we will establish SSH connectivity to just one UAT Linux server before expanding to the remaining servers.

Our first milestone is simple: successfully connect to one UAT server from your Windows laptop and retrieve its hostname and uptime through our monitoring application.





-----------



from fastapi import APIRouter, HTTPException
from pydantic import BaseModel, SecretStr, Field

from backend.ssh.ssh_manager import (
    SSHManager,
    SSHConnectionError
)

router = APIRouter(
    prefix="/api/v1/ssh",
    tags=["SSH Connectivity"]
)


class SSHConnectionRequest(BaseModel):
    host: str = Field(min_length=1, max_length=253)
    port: int = Field(default=22, ge=1, le=65535)
    username: str = Field(min_length=1, max_length=128)
    password: SecretStr


@router.post("/test")
def test_ssh_connection(request: SSHConnectionRequest):

    manager = SSHManager(timeout=10)

    try:
        result = manager.get_server_information(
            host=request.host,
            port=request.port,
            username=request.username,
            password=request.password.get_secret_value()
        )

        return {
            "status": "SUCCESS",
            "server_information": result
        }

    except SSHConnectionError as exc:
        raise HTTPException(
            status_code=502,
            detail=str(exc)
        ) from exc



--------


from fastapi import FastAPI
from datetime import datetime, timezone

from backend.api.ssh_api import router as ssh_router

app = FastAPI(
    title="Infrastructure Monitoring API",
    description="Centralized monitoring for SIT, UAT and Production",
    version="1.0.0"
)

app.include_router(ssh_router)


@app.get("/")
def home():
    return {
        "application": "Infrastructure Monitor",
        "message": "Monitoring API is running",
        "timestamp": datetime.now(timezone.utc).isoformat()
    }


@app.get("/health")
def health_check():
    return {
        "status": "UP",
        "service": "Infrastructure Monitoring API"
    }


@app.get("/api/v1/environments")
def get_environments():
    return {
        "environments": ["UAT"],
        "message": "Environment configuration loaded"
    }


@app.get("/api/v1/monitoring/status")
def monitoring_status():
    return {
        "monitoring_active": False,
        "message": "Monitoring engine is not started yet",
        "last_execution": None
    }


---------
