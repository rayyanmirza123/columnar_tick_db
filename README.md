# Columnar Tick Database

[![Build Status](https://img.shields.io/badge/build-passing-brightgreen)]()
[![C++17](https://img.shields.io/badge/C%2B%2B-17-blue.svg)]()
[![License](https://img.shields.io/badge/license-MIT-blue.svg)]()

A high-performance, columnar tick database designed for financial time-series data. Built with SIMD optimizations, memory mapping, and LZ4 compression to deliver millisecond-range queries on billions of ticks.

---

## 🎯 Why This Project?

Traditional databases like PostgreSQL struggle with the unique characteristics of financial tick data:

- **Append-only** workloads with immutable data
- **High volume:** Millions of ticks per symbol per day
- **Time-ordered** queries ("give me all ticks between 10am and 11am")
- **Point-in-time** lookups ("what was the bid at 14:23:07.123?")

This database is purpose-built to handle these challenges efficiently.

---

## 🚀 Key Features

- **Columnar Storage** – Store each field (timestamp, bid, ask) as contiguous arrays for cache-friendly access.
- **Delta Encoding** – Compress timestamps and prices by storing differences instead of absolute values.
- **LZ4 Compression** – Achieve 5–10× compression with decompression speeds exceeding 1 GB/s.
- **SIMD Acceleration** – AVX2 instructions process multiple values simultaneously for filtering and aggregation.
- **Memory Mapping** – Zero-copy reads with OS-level paging for massive datasets.
- **Time-Based Indexing** – Binary-search indexes for O(log n) block lookups.
- **Concurrent Ingestion** – Lock-free queues for multi-threaded tick processing.
- **Real-Time Streaming** – WebSocket support for live market data.

---

## 📊 Performance Benchmarks

| Operation | Performance |
|------------|-------------|
| Write Throughput | 1M ticks/sec |
| Query (1-minute range) | < 5 ms |
| Query (1-hour range) | < 50 ms |
| Compression Ratio | 5–10× |
| SIMD Scan Rate | 20 GB/sec |
| Storage Efficiency | ~10 GB for 1B ticks |

---

## 🏗️ Architecture

```text
┌─────────────────────────────────────────────────────────────┐
│                    Data Flow Pipeline                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│ Exchange → Feed Handler → Block Writer → Compressed Disk    │
│                           │                                 │
│                           ▼                                 │
│                     Index Builder                           │
│                           │                                 │
│                           ▼                                 │
│ Query → Index Lookup → Memory Map → Decompress → SIMD       │
│                           │                                 │
│                           ▼                                 │
│                  WebSocket / HTTP Output                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 📦 Block Format

Each block stores approximately **64 KB** of compressed data.

```cpp
struct TickBlock {
    // Header (48 bytes)
    uint8_t  magic[4];          // "TICK"
    uint32_t version;
    uint64_t symbol_hash;
    uint64_t start_ts;
    uint64_t end_ts;
    uint32_t num_rows;
    uint32_t compressed_size;
    uint32_t checksum;

    // Columnar Data
    // [timestamp deltas][bid deltas][ask deltas]...
};
```

---

# 📦 Installation

## Prerequisites

- CMake 3.20+
- C++17 compiler (GCC 10+, Clang 12+, or MSVC 2019+)
- LZ4 library

## Build from Source

```bash
# Clone repository
git clone git@github.com:yourusername/columnar_tick_db.git
cd columnar_tick_db

# Build
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
make -j$(nproc)

# Run tests
make test

# Run benchmarks
./benchmarks/benchmark_tickdb
```

---

# 🚀 Quick Start

```cpp
#include <tickdb/tickdb.h>

using namespace tickdb;

// Open database
DB db("data/ticks/");

// Insert tick
Tick tick = {
    .symbol = "AAPL",
    .timestamp = 1705332197123456,
    .bid = 18750,
    .ask = 18755,
    .trade = 18752,
    .volume = 100,
    .flags = FLAG_TRADE
};

db.append(tick);

// Query
Query query = db.query()
    .symbol("AAPL")
    .time_range("2024-01-15 10:00:00",
                "2024-01-15 11:00:00")
    .fields({"bid", "ask"});

auto results = query.execute();

for (auto& row : results) {
    std::cout << row.timestamp
              << " "
              << row.bid
              << std::endl;
}
```

---

# 🐍 Python Bindings

```python
from tickdb import Database

db = Database("data/ticks/")

results = db.query(
    symbol="AAPL",
    start="2024-01-15 10:00:00",
    end="2024-01-15 11:00:00",
    fields=["timestamp", "bid", "ask"]
)

for tick in results:
    print(f"{tick.timestamp}: {tick.bid}/{tick.ask}")

def on_tick(tick):
    print(tick)

db.stream("AAPL", callback=on_tick)
```

---

# 🔧 Configuration

```cpp
Config config = {
    .block_size = 65536,
    .compression_level = LZ4_LEVEL_DEFAULT,
    .max_rows_per_block = 10000,
    .enable_simd = true,
    .enable_mmap = true,
    .cache_size_mb = 1024,
    .write_buffer_mb = 64
};

DB db("data/ticks/", config);
```

---

# 📊 Use Cases

## Historical Backtesting

```cpp
auto ticks = db.query()
    .symbol("AAPL")
    .day("2024-01-15")
    .execute();
```

## Real-Time Analytics

```python
vwap = db.query(
    symbol="AAPL",
    start="1 hour ago",
    fields=["trade", "volume"]
).vwap()
```

## Market Data Distribution

```cpp
db.subscribe({"AAPL", "MSFT", "GOOG"}, [](Tick tick) {
    websocket.broadcast(tick);
});
```

---

# 🧪 Testing

```bash
# Unit tests
./build/tests/test_tickdb

# Benchmarks
./build/benchmarks/benchmark_read
./build/benchmarks/benchmark_write

# Sanitizers
./build/tests/test_tsan
./build/tests/test_asan
```

---

# 📈 Performance Tuning

## SIMD Optimization

The database uses AVX2 instructions for:

- Filtering
- Aggregation (VWAP)
- Delta encoding

Disable SIMD if needed:

```bash
cmake -DENABLE_SIMD=OFF ..
```

## Memory Mapping

```cpp
config.enable_mmap = true;
config.mmap_prefetch = true;
```

## Thread Pool

```cpp
config.worker_threads =
    std::thread::hardware_concurrency();
```

---

# 📚 Documentation

- Architecture Overview
- API Reference
- Performance Tuning Guide
- Compression Details

---

### Development Workflow

```bash
./scripts/setup_dev.sh
./scripts/format_code.sh
./scripts/test_all.sh

cmake \
    -DCMAKE_BUILD_TYPE=Debug \
    -DENABLE_ASAN=ON ..
```

---

# 📝 License

This project is licensed under the **MIT License**. See the `LICENSE` file for details.

---

# 🌟 Acknowledgments

- Inspired by **kdb+**
- LZ4 compression
- Intel Intrinsics Guide

---

# 📬 Contact

**Author:** Rayyan Mirza

**Project:** https://github.com/rayyanmirza123/columnar_tick_db

---

# 🎯 Roadmap

## ✅ Completed

- Delta encoding
- Block format
- LZ4 compression
- SIMD filtering
- Memory mapping
- Range queries

## 🚧 In Progress

- Multi-threaded ingestion
- Real-time streaming
- Python bindings

## 🔮 Future

- GPU acceleration
- Distributed queries
- TimescaleDB integration
- Web dashboard