# Network Troubleshooting Toolkit Wiki

Welcome to the wiki for the `Network-Troubleshooting-Toolkit`, a `Python-based` tool designed to automate the collection of diagnostic data from multiple network devices simultaneously. This tool uses secure SSH connections to execute predefined "show" commands and saves the output to timestamped files for easy analysis. It is built for troubleshooting and does not perform configuration changes.

# Table of Contents

* Overview
* Features
* Installation
* Usage
* Configuration
* Output Files
* Troubleshooting
* FAQ
* Contributing
* License

# Overview

The `Network-Troubleshooting-Toolkit` automates the process of gathering diagnostic data from network devices, such as routers and switches, by connecting to them via SSH (with panamiko python library) and executing a customizable list of "show" commands (e.g., `show version`, `show ip int brief`). The tool use multi-threaded for efficiency, saves output to timestamped text files, and is designed to be non-intrusive, ensuring no configuration changes are made to devices.

This tool is ideal for `network engineers` who need to quickly collect and analyze diagnostic data across multiple devices in a network troubleshooting scenario.

## Features

* **Multi-threaded Execution**: Collects data from multiple devices concurrently, reducing troubleshooting time.
* **Secure SSH Connectivity**: Uses the _Paramiko library_ for secure SSH connections.
* **Customizable Configuration**: Reads device details and commands from external files (**network_config.yaml** and **Command_List.txt**) for easy customization.
* **Automated Data Collection**: Executes predefined "show" commands to gather critical diagnostic information.
* **Organized Output**: Saves output to timestamped text files named after the device hostname (e.g., _**router.1.fqdn-2025-08-17-18-00-00.txt**_).

# Installation

## Prerequisites

     Python 3.x Installed on your device.

## Required Python 3.x libraries:

     1. paramiko (for SSH connectivity)
     2. pyyaml (for reading YAML configuration files)

### Steps

   1. Clone the Repository:

      ```bash
         git clone https://github.com/NetFreak85/Network-Troubleshooting-Toolkit.git
         cd Network-Troubleshooting-Toolkit
      ```
   2. Install Dependencies:

      ```bash
         pip install paramiko pyyaml
      ```

# Usage

   1. Configure Network Devices: Edit the _**network_config.yaml**_ file to specify the devices and SSH credentials (see Configuration for details).
   2. Define Commands: Edit the _**Command_List.txt**_ file to list the "show" commands you want to execute, one per line. Example:

       ```plain
         show version
         show hardware
         show module
         show inventory
         show ip int brief
      ```
   3. Run the Script: Execute the command_manager.py script:

      ```bash
         python command_manager.py
      ```
   4. Review Output: 

      ```bash
         Check the generated text files in the project directory, named with the device hostname and timestamp (e.g., _**router.1.fqdn-2025-08-17-18-00-00.txt**_).
      ```
# Configuration

The tool uses two configuration files:

1. network_config.yaml:

      This file specifies the network devices, SSH credentials, and connection options. Example:

         ```yaml
            # Authentication variables for SSH
            Credentials:
               username: "your_username"
               password: "your_password"

            # SSH connection options
            SSH_Options:
               NetworkDevice_SSH_Port: 22
               NetworkDeviceMaxBuffer: 65535
               Time_Sleep: 20
               Allow_agent: True
               Compress: True
               Look_for_keys: False

            # Network Device FQDN or IP Address
            NetworkDevice:
               - router.1.fqdn
               - 1.2.3.4
         ```

* **Credentials**: Replace _your_username_ and _your_password_ with valid SSH credentials.
* **SSH_Options**: Adjust the _port, buffer size_, or _sleep_ time as needed for your environment.
* **NetworkDevice**: List the _hostnames or IP addresses_ of the devices to query.

2. **Command_List.txt**

   This file lists the "show" commands to execute, one per line. Example:

      ```plain
         show version
         show hardware
         show module
         show inventory
         show ip int brief
      ```

# Output Files

   The tool generates one text file per device, named with the device hostname and a timestamp in the format _**hostname-YYYY-MM-DD-HH-MM-SS.txt**_.      
   Each file contains the output of all executed commands for that device, formatted for easy analysis.

   ```plain
      Example filename: router.1.fqdn-2025-08-17-18-00-00.txt
   ```

# Troubleshooting

* SSH Connection Failures:

   * Verify the credentials in _**network_config.yaml**_.
   * Ensure the devices are reachable and the SSH port (default: 22) is open.
   * Check the Time_Sleep value in _**network_config.yaml**_ and increase it if devices respond slowly.

* No Output Files:

   * Confirm that _**Command_List.txt**_ contains valid commands.
   * Ensure the script has write permissions in the directory.

* Partial Output:

   * Increase the _**NetworkDeviceMaxBuffer**_ value in **_network_config.yaml_** if command output is truncated.

* Errors During Execution:

   * Check the terminal for error messages and ensure paramiko and pyyaml are installed.

# FAQ

   ```plain
   Q: Can this tool modify device configurations?
   A: No, the tool is designed to only run "show" commands and does not support configuration changes.

   Q: How do I add more devices?
   A: Add additional hostnames or IP addresses to the NetworkDevice list in network_config.yaml.

   Q: What if a device is unreachable?
   A: The tool will skip unreachable devices and continue processing others. Check the terminal output for error details.

   Q: Can I use this with non-Cisco devices?
   A: Yes, as long as the devices support SSH and the commands in Command_List.txt are valid for those devices.
   ```

# Contributing

Contributions are welcome! To contribute:

   1. Fork the repository.
   2. Create a new branch (git checkout -b feature-branch).
   3. Make your changes and commit (git commit -m "Add feature").
   4. Push to your branch (git push origin feature-branch).
   5. Open a pull request.

Please ensure your changes are well-documented and do not introduce configuration-changing functionality.

# License

This project is provided "as is" for informational and troubleshooting purposes only. The user assumes all responsibility for its use. See the Disclaimer in the main README for details.