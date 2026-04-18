# Rust Port Scanner

A multithreaded **TCP port scanner** written in **Rust** that scans an IP address for open ports using configurable worker threads.

This project demonstrates:

* **Command-line argument parsing**
* **Thread spawning**
* **Message passing with channels**
* **TCP connection attempts**
* **Concurrent port scanning**

---

## Features

* Scans ports **1 through 65535**
* Uses **multiple threads** for faster scanning
* Allows user-defined thread count with `-j`
* Displays open ports after scanning completes
* Includes help command usage instructions

---

## How It Works

The scanner attempts to establish a TCP connection to each port on the target IP address.

* If the connection succeeds, that port is considered **open**
* Each thread scans a subset of ports in parallel
* Open ports are sent back to the main thread using Rust's **mpsc channel**
* Results are collected, sorted, and printed

---

## Usage

### Default Scan (4 Threads)

```bash
cargo run -- <IP_ADDRESS>
```

Example:

```bash
cargo run -- 127.0.0.1
```

This scans the target IP using the default **4 threads**.

---

### Custom Thread Count

```bash
cargo run -- -j <THREADS> <IP_ADDRESS>
```

Example:

```bash
cargo run -- -j 100 192.168.1.1
```

This scans the target IP using **100 threads**.

---

### Help Menu

```bash
cargo run -- -h
```

or

```bash
cargo run -- -help
```

---

## Example Output

```bash
....
22 is open
80 is open
443 is open
```

Each `.` indicates that an open port was found during scanning.

---

## Project Structure

### `Arguments` Struct

Stores command-line arguments:

* `flag` → option passed (`-j`, `-h`, etc.)
* `ipaddr` → target IP address
* `threads` → number of worker threads

---

### `Arguments::new()`

Parses and validates CLI arguments:

* Checks argument count
* Parses IP addresses
* Parses thread count
* Handles help flags

---

### `scan()`

Each thread:

1. Starts scanning at a unique port offset
2. Attempts a TCP connection
3. Sends open ports back through the channel
4. Increments by `num_threads`

This ensures threads do not scan overlapping ports.

---

### `main()`

Responsible for:

1. Parsing arguments
2. Creating the communication channel
3. Spawning threads
4. Collecting results
5. Sorting and printing open ports

---

## Technologies Used

* **Rust**
* `std::thread`
* `std::sync::mpsc`
* `std::net::TcpStream`

---

## Learning Concepts Demonstrated

This project is useful for practicing:

* Rust ownership in threads
* Channels for thread communication
* Network programming
* CLI utility development
* Parallel workloads

---

## Possible Improvements

Some enhancements that could be added:

* **Timeout handling** for slow ports
* **Service detection** (identify HTTP, SSH, etc.)
* **IPv6 testing improvements**
* **Range scanning** for specific port intervals
* **Banner grabbing**
* **Verbose mode**

---

## Disclaimer

This tool is intended for **educational purposes only**.

Only scan devices or networks that you **own or have permission to test**. Unauthorized scanning may violate laws or network policies.

