# RobRun‑Interface‑Manager

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-b45309?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-9333ea?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a> <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-4f46e5?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-0d9488?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-0f766e?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a>
</div>

RobRun‑Interface‑Manager is a lightweight, cross‑platform tool designed to streamline the management of multiple RobRun installations and their associated interfaces. Whether you are a game developer, a systems administrator, or a hobbyist working with RobRun, this utility simplifies the process of launching, configuring, and monitoring your installations from a single, intuitive command‑line interface.

The project is intentionally written in Python 3.10+ and leverages the `click` library for command‑line parsing, `pyyaml` for configuration handling, and `rich` for a polished terminal output. It can be installed via `pip`, cloned from source, or packaged as a standalone executable using PyInstaller.

Below, we provide a comprehensive guide to understanding, configuring, and utilizing RobRun‑Interface‑Manager, along with troubleshooting tips and frequently asked questions.

---

## Overview

RobRun‑Interface‑Manager addresses several pain points commonly encountered when working with multiple RobRun instances:

- **Centralized control**: A single CLI to start, stop, and monitor all installed RobRun servers.
- **Dynamic configuration**: Automatic detection of installed versions and flexible override via YAML files.
- **Resource monitoring**: Live CPU, memory, and network statistics for each instance, presented in a clear, color‑coded format.
- **Interface management**: Automated launching of the RobRun web interface for each instance, with support for custom ports and authentication tokens.
- **Extensibility**: A plugin architecture that allows developers to add new commands or modify existing behavior without altering the core codebase.

The tool is ideal for developers who maintain multiple test environments, system administrators who need to keep production servers in check, or enthusiasts who wish to keep a tidy overview of their local installations.

---

## Key Features

- **Auto‑Discovery**
 Detects all RobRun binaries installed in common directories (`/usr/local/bin`, `C:\Program Files\RobRun`, or user‑specified paths).
- **Configuration Flexibility**
 Supports a global `config.yml` with per‑instance overrides, enabling per‑instance port assignments, environment variables, and launch arguments.
- **Process Lifecycle Management**
 Start, stop, restart, and status commands with graceful shutdown hooks.
- **Real‑Time Monitoring**
 Live dashboards powered by `rich.live` showing CPU, memory, and network usage per instance.
- **Web Interface Proxying**
 Automatically launches the RobRun web interface on a user‑defined port, with optional reverse‑proxy support.
- **Plugin System**
 External Python modules can hook into lifecycle events (`on_start`, `on_stop`) to perform custom actions.
- **Cross‑Platform Support**
 Works seamlessly on Linux, macOS, and Windows.
- **Logging**
 Structured JSON logs for each instance, stored in a dedicated `logs/` directory.
- **Unit‑Tested**
 90 %+ code coverage, ensuring reliability across environments.

---

## Configuration

RobRun‑Interface‑Manager uses a YAML configuration file named `config.yml` located in the same directory as the executable or in the user’s home directory (`~/.robrun_interface_manager/config.yml`). The file is optional; if omitted, default values are used. Below is a detailed description of each configurable section:

```yaml
# Global settings
global:
 # Default path where RobRun binaries are searched for
 search_paths:
    - "/usr/local/bin"
    - "/opt/robrun"
    - "C:\\Program Files\\RobRun"
 # Default log level: DEBUG, INFO, WARNING, ERROR, CRITICAL
 log_level: INFO
 # Default port range for web interfaces
 web_port_range:
    start: 8000
    end:   8100

# Per‑instance configuration
instances:
 # Example instance named "dev"
 dev:
    # Absolute or relative path to the RobRun binary
    binary: "./robrun-dev"
    # Custom command‑line arguments
    args:
      - "--config"
      - "dev_config.yaml"
      - "--verbose"
    # Environment variables specific to this instance
    env:
      RUNTIME_MODE: "development"
      LOG_LEVEL: "DEBUG"
    # Custom port for the web interface
    web_port: 8001
    # Optional authentication token for the web interface
    auth_token: "dev-secret-token"

 # Example instance named "prod"
 prod:
    binary: "/usr/local/bin/robrun"
    args: ["--config", "prod_config.yaml"]
    env:
      RUNTIME_MODE: "production"
    web_port: 8002
    auth_token: "prod-secret-token"
```

### Section Breakdown

- **`global.search_paths`**
 A list of directories where the tool will look for RobRun binaries. The tool will scan each directory and register any executable named `robrun` or `robrun.exe`.

- **`global.log_level`**
 Controls the verbosity of the internal logger. Lower levels (`DEBUG`) provide detailed information useful during development; higher levels (`ERROR`) suppress routine output.

- **`global.web_port_range`**
 If an instance does not specify a `web_port`, the tool will assign the next available port within this range, ensuring no clashes.

- **`instances.<name>`**
 Each instance is identified by a unique key (`dev`, `prod`, etc.). The `binary` field must point to an executable. If the path is relative, it is resolved against the configuration file’s directory.

- **`instances.<name>.args`**
 A list of command‑line arguments passed directly to the RobRun binary. These are appended after any default arguments.

- **`instances.<name>.env`**
 Environment variables that are set for the instance’s process. They override any system‑wide defaults.

- **`instances.<name>.web_port`**
 The TCP port on which the RobRun web interface will listen. If omitted, the tool auto‑assigns a free port in the configured range.

- **`instances.<name>.auth_token`**
 Optional token used by the web interface for authentication. If present, the interface will enforce token checks; otherwise, it will be open.

### Loading Configuration

The tool loads the configuration at startup. If any instance references a missing binary or an invalid port, the tool reports an error and skips that instance. Users can override the configuration via environment variables or command‑line flags, as described in the usage section.

---

## Usage Steps

Below are step‑by‑step instructions for installing, configuring, and using RobRun‑Interface‑Manager.

### 1. Installation

#### From PyPI

```bash
pip install robrun-interface-manager
```

#### From Source

```bash
git clone https://github.com/yourorg/RobRun-Interface-Manager.git
cd RobRun-Interface-Manager
python -m pip install .
```

#### Standalone Executable (Windows)

```bash
pyinstaller --onefile main.py
```

The resulting `robrun-interface-manager.exe` can be copied to any folder on your `PATH`.

### 2. Preparing the Configuration

Create a `config.yml` in the same directory as the executable or in `~/.robrun_interface_manager/`. Populate it with the structure shown in the configuration section above. For a quick start, you can copy the sample file provided in the repository:

```bash
cp sample_config.yml config.yml
```

Edit the file to match your environment.

### 3. Launching Instances

```bash
robrun-interface-manager start
```

This command starts all instances defined in the configuration. It will:

1. Resolve binary paths.
2. Apply environment variables.
3. Launch the process.
4. Start the web interface on the assigned port.
5. Output a live dashboard.

### 4. Managing Lifecycle

- **Stop all instances**

  ```bash
 robrun-interface-manager stop
  ```

- **Restart a specific instance**

  ```bash
 robrun-interface-manager restart dev
  ```

- **Check status**

  ```bash
 robrun-interface-manager status
  ```

 The status command lists each instance with its PID, uptime, and current resource usage.

### 5. Live Monitoring

While the tool is running, a real‑time dashboard appears in the terminal. It shows:

- Instance name
- PID
- Uptime
- CPU usage (%)
- Memory usage (MB)
- Network I/O (bytes/s)
- Web interface URL

Press `Ctrl+C` to exit the dashboard; the processes will continue running in the background.

### 6. Accessing Web Interfaces

Open a browser and navigate to:

```
http://localhost:<web_port>/?token=<auth_token>
```

If no token is configured, simply omit the `?token=` part. The web interface is served by the RobRun binary and is automatically proxied by the manager if necessary.

### 7. Adding a New Instance

1. Add a new section under `instances` in `config.yml`:

   ```yaml
 new_instance:
     binary: "/opt/robrun/robrun"
     args: ["--config", "new_config.yaml"]
     env:
       RUNTIME_MODE: "staging"
     web_port: 8005
     auth_token: "staging-secret"
   ```

2. Save the file.
3. Run `robrun-interface-manager restart new_instance`.

### 8. Using Plugins

Plugins are Python modules located in the `plugins/` directory. Each plugin must expose an `on_start(instance)` and/or `on_stop(instance)` function. For example:
