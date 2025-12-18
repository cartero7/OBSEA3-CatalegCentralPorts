# Copilot Instructions for obsea3 Codebase

## Project Overview
- **obsea3** is a multi-component system for marine observatory management, built around ROS2, Python, and web technologies.
- Major components:
  - **ros2_ws/**: ROS2 workspace with multiple packages:
    - `obsea3_api_gateway`: API gateway, authentication, config, and logging (Python)
    - `obsea3_core`: Core logic, instrument routing, safety, and monitoring (Python)
    - `obsea3_hw_interfaces`: Hardware abstraction and device communication (Python)
    - `obsea3_interfaces`: ROS2 message/service definitions
    - `obsea3_web`: Web interface (likely Python/JS)
  - **DemoCatàlegCentral/**: Demo configuration and catalog YAMLs, HTML for demo UI
  - **bin/**: Shell scripts for install, build, deploy, and admin tasks
  - **webtest/**: React-based web frontend (JSX, CSS)

## Key Workflows
- **Build ROS2 workspace:**
  - Use `bin/30_build_ros2_ws.sh` to build all ROS2 packages
- **Install dependencies:**
  - System: `bin/10_install_system_deps.sh`
  - Python: `bin/12_install_python_deps.sh`
- **Run system:**
  - Use `bin/50_run_all.sh` for full stack startup
  - Use `bin/obsea3_api_gateway_run.sh` or `bin/obsea3_web_run.sh` for individual services
- **Clean workspace:**
  - Use `bin/20_clean_ws.sh`
- **Reset/maintenance:**
  - See `bin/more/` for admin scripts (e.g., `obsea_user_admin.py`, `22_reset_ros_daemon.sh`)

## Project Conventions
- **Python code**: Follows standard package/module structure; main entrypoints in each ROS2 package's subfolder
- **YAML config**: All major configs in `config/` or `DemoCatàlegCentral/`
- **Shell scripts**: All automation and orchestration in `bin/`, use these for repeatable tasks
- **Web frontend**: React code in `webtest/src/`, not tightly coupled to backend
- **ROS2**: Custom messages/services in `obsea3_interfaces/`

## Integration & Patterns
- **API Gateway**: Central entrypoint for API, auth, and logging
- **Hardware**: All device logic in `obsea3_hw_interfaces/`
- **Core logic**: Routing, safety, and monitoring in `obsea3_core/`
- **Web**: Separate React app for UI, Python for backend
- **Config**: YAML-driven, see `config/` and `DemoCatàlegCentral/`

## Examples
- To build and run everything:
  ```sh
  ./bin/10_install_system_deps.sh
  ./bin/12_install_python_deps.sh
  ./bin/30_build_ros2_ws.sh
  ./bin/50_run_all.sh
  ```
- To run only the API gateway:
  ```sh
  ./bin/obsea3_api_gateway_run.sh
  ```

## Tips for AI Agents
- Always use provided scripts in `bin/` for setup, build, and run
- Reference YAML configs for system structure and limits
- For new ROS2 nodes, follow patterns in `obsea3_core/` and `obsea3_hw_interfaces/`
- For web changes, keep React and backend decoupled
- Use `bin/more/` scripts for admin/maintenance tasks

---
For questions or missing details, ask for clarification or check the relevant script or config file.