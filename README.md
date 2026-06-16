# ⚡ Java Concurrent HFT Arbitrage Engine

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)]
[![Java: 17+](https://img.shields.io/badge/Java-17+-orange.svg)](https://www.java.com/)

## 📌 Project Overview
This project is a High-Frequency Trading (HFT) simulation built entirely in **Java** and hosted via Google Colab. It steps away from Python-based data analytics to demonstrate backend enterprise software engineering, focusing heavily on **Multithreading, Concurrency, and Thread-Safe Memory Management.**

The engine spins up a thread pool to manage multiple asynchronous "Exchange Feeds" that constantly update live market prices. Simultaneously, an independent "Scanner Thread" analyzes the shared memory state to detect and execute arbitrage opportunities in real-time.

## 🛠️ Core Concepts & Technologies Demonstrated
* **Environment Configuration:** Provisioning a native Python VM (Google Colab) via Linux subsystems to install the Java Development Kit (JDK), compile `.java` files, and execute JVM binaries via bash.
* **Concurrency (`java.util.concurrent`):** Implemented an `ExecutorService` thread pool to manage the lifecycle of four distinct, competing execution threads.
* **Thread-Safe Data Structures:** Utilized a `ConcurrentHashMap` to prevent Race Conditions while multiple exchange threads write data and the scanner thread reads data simultaneously.
* **Graceful Degradation:** Handled `InterruptedException` signals to ensure all threads, socket simulations, and memory locks are safely released upon system shutdown via `executor.shutdownNow()`.

## 🏗️ Execution Flow
1. **Boot:** The main execution thread initializes the `ExecutorService`.
2. **Data Ingestion:** Three independent `Runnable` threads are spawned to simulate live WebSocket feeds from Binance, Coinbase, and Kraken.
3. **Asynchronous Analysis:** A fourth thread continuously scans the `ConcurrentHashMap` every 400ms. If the spread between the lowest and highest exchange prices exceeds a set threshold, it triggers an execution alert.
4. **Shutdown:** After a set duration, the master thread sends interrupt signals to the worker threads, cleanly collapsing the system.

## 🚀 How to Run the Project
1. Open the `.ipynb` file in **Google Colab**.
2. Run **Cell 1** to install the `openjdk-17-jdk-headless` package via `apt-get`.
3. Run **Cell 2** to write the Java source code to the Colab filesystem.
4. Run **Cell 3** to compile (`javac`) and execute (`java`) the trading engine. Watch the live thread logs output directly to the notebook terminal!
