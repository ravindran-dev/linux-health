<p align="center">
  <img src="https://img.shields.io/badge/Linux%20Health-System%20Checkup-blueviolet?style=for-the-badge" />
</p>

# Linux-health
A lightweight, fast, and dependency-free Linux system health monitoring tool written in Go.
The tool provides a clean, boxed CLI view of essential system metrics for quick diagnostics.



## Overview

`linux-health` is designed to give a concise yet meaningful snapshot of a Linux system's current health.
It avoids heavy dependencies, background daemons, or graphical interfaces, making it suitable for servers, virtual machines, and SSH environments.



## Features

### System Metrics

* CPU usage
* Memory usage
* Disk usage
* Load average
* System uptime

### Process Analysis

* Detects the top memory-consuming process
* Displays process name, PID, and memory usage

### Disk Analysis

* Identifies the largest directories (disk hotspots) inside the user home directory

### Service Health

* Detects failed or inactive systemd services
* Displays a healthy message when no issues are found

### Network Status

* Determines whether any non-loopback network interface is active

### Output

* Clean, boxed terminal output
* Designed for readability and consistency across terminals



## Project Structure

```
linux-health/
├── cmd/
│   └── linux-health/
│       └── main.go
│
├── internal/
│   ├── system/       
│   ├── process/       
│   ├── disk/        
│   ├── service/      
│   └── network/      
│
├── pkg/
│   └── output/        
│       └── block.go
│
├── go.mod
└── README.md
```



## Requirements

* Linux operating system
* Go 1.20 or newer
* systemd (for service health checks)



## Installation

Clone the repository:

```bash
git clone https://github.com/ravindran-dev/linux-health.git
cd linux-health
```

Build the binary:

```bash
go build -o linux-health ./cmd/linux-health
```



## Usage

Run directly using Go:

```bash
go run ./cmd/linux-health
```

Or run the compiled binary:

```bash
./linux-health
```



## Sample Output

```
┌──────────────────────────────────────┐
│          LINUX SYSTEM HEALTH         │
├──────────────────────────────────────┤
│ SCORE   : 100 / 100  [ GOOD ]        │
│ UPTIME  : 0h 7m                      │
├──────────────────────────────────────┤
│ CPU     : 3.8 %     [ OK ]           │
│ MEMORY  : 13.8 %    [ OK ]           │
│ DISK    : 77.9 %    [ OK ]           │
│ LOAD    : 0.74      [ OK ]           │
├──────────────────────────────────────┤
│ TOP MEM : gnome-shell                │
│           PID 2381   269 MB          │
├──────────────────────────────────────┤
│ HOTSPOTS:                            │
│   /home/user/Downloads 12.4G         │
├──────────────────────────────────────┤
│ SERVICES:                            │
│   No failed services                 │
├──────────────────────────────────────┤
│ NETWORK : active                     │
└──────────────────────────────────────┘
```



## Design Principles

* Minimal dependencies
* Predictable and stable output
* Suitable for automation and scripting
* Clear separation between data collection and presentation



## Future Enhancements

* Optional colorized output
* Watch mode for periodic refresh
* Export output as JSON
* Threshold-based alerts
* 
## License

MIT License

<!-- about-the-author:start -->

<br />

<p align="center">
  <img src="https://raw.githubusercontent.com/ravindran-dev/ravindran-dev/main/assets/author-banner.svg" width="100%" alt="About the Author" />
</p>

<p align="center">
  <a href="https://github.com/ravindran-dev">
    <img src="https://avatars.githubusercontent.com/ravindran-dev?size=220" width="110" alt="Ravindran S" />
  </a>
</p>

<h3 align="center">Ravindran S</h3>

<p align="center">
  <b>AI &amp; ML Engineer · Linux Systems Builder · Full-Stack Developer</b><br />
  B.E. CSE (AI &amp; ML) at Chennai Institute of Technology, Chennai, India
</p>

<p align="center">
  I build keyboard-first Linux desktops, small and fast edge-AI models, and full-stack products.
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/ravindran-dev/ravindran-dev/main/assets/focus.svg" width="90%" alt="Linux and systems · Edge AI and ML · Full-stack · Open source (AWS s2n-tls contributor)" />
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,cpp,rust,go,ts,react,fastapi,pytorch,linux,arch,docker,aws&theme=dark" alt="Python, C++, Rust, Go, TypeScript, React, FastAPI, PyTorch, Linux, Arch, Docker, AWS" />
</p>

<p align="center">
  <a href="https://ravindran-dev.github.io"><img src="https://img.shields.io/badge/Portfolio-ravindran--dev.github.io-7C3AED?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  <a href="https://github.com/ravindran-dev"><img src="https://img.shields.io/badge/GitHub-ravindran--dev-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://www.linkedin.com/in/ravindran-s-982702327"><img src="https://img.shields.io/badge/LinkedIn-Ravindran%20S-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <br />
  <a href="https://leetcode.com/u/ravindrans_dev/"><img src="https://img.shields.io/badge/LeetCode-ravindrans__dev-FFA116?style=for-the-badge&logo=leetcode&logoColor=111111" alt="LeetCode" /></a>
  <a href="https://stackoverflow.com/users/32134462/ravindran-s"><img src="https://img.shields.io/badge/Stack%20Overflow-Ravindran%20S-F58025?style=for-the-badge&logo=stackoverflow&logoColor=white" alt="Stack Overflow" /></a>
  <a href="mailto:ravindrans.dev@gmail.com"><img src="https://img.shields.io/badge/Email-ravindrans.dev%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

<p align="center">
  <sub>If this project helped you, a star on the repo means a lot.</sub>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/ravindran-dev/ravindran-dev/main/assets/footer.svg" width="100%" alt="" />
</p>

<!-- about-the-author:end -->
