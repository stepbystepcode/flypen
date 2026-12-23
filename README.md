<p align="center">
<img src="https://github-production-user-asset-6210df.s3.amazonaws.com/57084184/270096729-18a461fc-e7ed-4bda-881d-da808878d525.svg"/>
</p>
<h2 align="center">Flypen</h2>
<p align="center">
  <a href="https://raw.githubusercontent.com/stepbystepcode/flypen/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="LICENSE"></a>
  <a href="https://github.com/topics/cpp"><img src="https://img.shields.io/badge/language-c++-blue.svg" alt="language"></a>
</p>

*Read this in other languages: [English](README.md), [简体中文](README.zh_Hans.md).*

## Overview
Flypen is a C++ backend for an office collaboration web application. It supports real-time document editing, chat and notifications, user management, and Markdown document storage.

The frontend project is available at [flypen-frontend](https://github.com/stepbystepcode/flypen-frontend).

## Features
- Real-time collaborative editing of documents
- Chat and notifications
- User management and access control
- Document management and storage (Markdown)

## Architecture
- Server application built with the C++ Drogon framework
- MariaDB database for storage
- REST APIs for client communication
- Database access through MySQL Connector/C++ 8.1.0

## Getting Started

### Installation (Automatic)
```bash
sudo apt install git gcc g++ cmake libjsoncpp-dev uuid-dev zlib1g-dev openssl libssl-dev
git clone https://github.com/stepbystepcode/flypen.git --recursive
cd flypen
./run.sh
```

### Installation (Manual)
<details>
<summary>Not Recommended</summary>
<br><br>
<pre>
git clone https://github.com/stepbystepcode/flypen.git
cd flypen
git submodule update --init
cd drogon
git submodule update --init
sudo apt install git gcc g++ cmake libjsoncpp-dev uuid-dev zlib1g-dev openssl libssl-dev
mkdir build
cd build
cmake ..
make -j 8
sudo make install
cd ../..
cd jwt-cpp
mkdir build
cd build
cmake ..
make -j 8
sudo make install
cd ../..
wget https://dev.mysql.com/get/Downloads/Connector-C++/mysql-connector-c++-8.1.0-linux-glibc2.28-x86-64bit.tar.gz
tar zxvf mysql-connector-c++-8.1.0-linux-glibc2.28-x86-64bit.tar.gz
mv mysql-connector-c++-8.1.0-linux-glibc2.28-x86-64bit mysql-connector
rm mysql-connector-c++-8.1.0-linux-glibc2.28-x86-64bit.tar.gz
mkdir build
./run.sh
</pre>
</details>

## API Documentation
See [API.md](API.md) for details on APIs for authentication, user management, documents, and more.

## License
This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

## Contact
For questions, please reach out at stepbystepcode@hotmail.com
