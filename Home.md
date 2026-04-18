# 42ChessEngine Documentation
## Core Memory Layout & Architecture
> Comprehensive documentation of the engine's data structures and memory. Designed for high-throughput search, cache-aware execution, and incremental state management.

## 📑 Table of Contents
- [Constants & Configuration](#constants--configuration)
- [Core Data Structures](#core-data-structures)
  - [`bitboard_t` — 64-Bit Square Mapping](#bitboard_t--64-bit-square-mapping)
  - [`move_t` — Packed 16-Bit Move Encoding](#move_t--packed-16-bit-move-encoding)
  - [`movelist_t` — Move Collection Buffer](#movelist_t--move-collection-buffer)
  - [`board_t` — Complete Board State](#board_t--complete-board-state)

---

## Constants & Configuration
| Constant | Value | Description |
|:---------|:------|:------------|
| `MAX_MOVES` | `256` | Maximum legal move buffer size per position |
| `MAX_COLORS` | `2` | `WHITE` (0) / `BLACK` (1) |
| `MAX_TYPES` | `6` | `PAWN`, `KNIGHT`, `BISHOP`, `ROOK`, `QUEEN`, `KING` |
| `COLOR_STATES` | `3` | `WHITE`, `BLACK`, `BOTH` (occupancy masks) |

---

## Core Data Structures

### `bitboard_t` — 64-Bit Square Mapping
An unsigned 64-bit integer where each bit corresponds to a chess square. Enables **bitwise parallelism** for move generation, attack computation, and occupancy filtering.

*(MSB → LSB)*
| Rank | H | G | F | E | D | C | B | A | Range |
|:----:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:------|
| **8** | 63 | 62 | 61 | 60 | 59 | 58 | 57 | 56 | H8 → A8 |
| **7** | 55 | 54 | 53 | 52 | 51 | 50 | 49 | 48 | H7 → A7 |
| **6** | 47 | 46 | 45 | 44 | 43 | 42 | 41 | 40 | H6 → A6 |
| **5** | 39 | 38 | 37 | 36 | 35 | 34 | 33 | 32 | H5 → A5 |
| **4** | 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | H4 → A4 |
| **3** | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 | H3 → A3 |
| **2** | 15 | 14 | 13 | 12 | 11 | 10 | 09 | 08 | H2 → A2 |
| **1** | 07 | 06 | 05 | 04 | 03 | 02 | 01 | 00 | H1 → A1 |

#### 🔍 Design & Performance Justification
| Aspect | Implementation Detail |
|:-------|:----------------------|
| **Memory Alignment** | Native 8-byte alignment on x86_64/ARM64. Zero padding in arrays or structs. |
| **Cache Efficiency** | Fits entirely in a single 64-byte cache line. 12 piece bitboards = 96 bytes total material state. |
| **CPU Optimization** | Hardware-accelerated `POPCNT`, `TZCNT`, `BSF` enable O(1) square enumeration. Bitwise ops (`&`, `|`, `^`, `<<`, `>>`) replace iterative array scans. |

---

### `move_t` — Packed 16-Bit Move Encoding
A compact, branchless move representation optimized for search loops, sorting algorithms, and transposition table storage.

*(MSB → LSB)*
| Field Range | 15–12 | 11–6 | 5–0 |
|:-----------:|:-----:|:----:|:---:|
| **Component** | FLAGS | DESTINATION (0–63) | SOURCE (0–63) |
| **Bit Width** | 4 bits | 6 bits | 6 bits |
| **Mask** | `0xF000` | `0x0FC0` | `0x003F` |
| **Shift** | `>> 12` | `>> 6` | `& 0x3F` |
#### 🏳️ Flags Breakdown & UCI Compatibility
*(Bits 12–15)*
| Bit | Flag Name | Hex Mask | Logical Grouping | UCI Mapping Behavior |
|:---:|:----------|:---------|:-----------------|:---------------------|
| 15 | `PROMOTION` | `0x8000` | High-bit trigger for pawn promotion | Appends piece suffix (`q`, `r`, `b`, `n`) to `src`→`dst` |
| 14 | `EN_PASSANT` | `0x4000` | Special pawn capture rule | `src`→`dst` only (board state resolves captured pawn) |
| 13 | `DOUBLE_PUSH` | `0x2000` | Pawn advances 2 ranks from start | `src`→`dst` only (sets en passant target square) |
| 12 | `CAPTURE` | `0x1000` | Material exchange / tactical | `src`→`dst` only (drives MVV-LVA & evaluation) |

> 💡 **Logical Grouping Note**: When `PROMOTION` (`0x8000`) is set, bits 12–13 are repurposed to encode the promotion piece type (`00`→Queen, `01`→Rook, `10`→Bishop, `11`→Knight). This dual-use pattern maximizes the 4-bit field while preserving branchless flag checks (`flags & 0x8000` for promotion type, `flags & 0x7000` for piece index).

#### 🔍 Design & Performance Justification
| Aspect | Implementation Detail |
|:-------|:----------------------|
| **Memory Alignment** | 2-byte size ensures dense packing. Arrays of `move_t` align to 2-byte boundaries with zero internal fragmentation. |
| **Cache Efficiency** | 75% smaller than traditional `struct { from, to, flags }`. Keeps killer moves, PV, and quiescence lists entirely in L1 cache. |
| **CPU Optimization** | Extraction compiles to single-cycle `AND`/`SHR` instructions. Enables branchless unpacking and SIMD-friendly sorting during MVV-LVA evaluation. |

---

### `movelist_t` — Move Collection Buffer
A preallocated, stack-friendly container for move generation and search. Eliminates dynamic allocation overhead during deep recursion.

| Property | `moves` | `count` | *(padding)* |
|:---------|:--------|:--------|:------------|
| **Type** | `move_t[MAX_MOVES]` | `uint64_t` | — |
| **Size** | `MAX_MOVES × 2B` | `8B` | `0–6B` |
| **Offset** | `0x00` | `(MAX_MOVES × 2)` | Compiler-added |
| **Purpose** | Preallocated move buffer | Valid move counter | 8-byte struct alignment |
| **Engine Tip** | Contiguous layout enables HW prefetching | O(1) `push`/`pop` via `list.count++` | Set `MAX_MOVES % 4 == 0` to eliminate padding |

#### 🔍 Design & Performance Justification
| Aspect | Implementation Detail |
|:-------|:----------------------|
| **Memory Alignment** | `count` placement after `moves` ensures 8-byte alignment. Defining `MAX_MOVES` as a multiple of 4 (e.g., `256`) guarantees zero padding. |
| **Cache Efficiency** | Stack-allocated and contiguous. Eliminates heap allocation overhead during deep search iterations. |
| **CPU Optimization** | Sequential access triggers hardware prefetching. Enables O(1) bounds checking and fast move insertion/removal for iterative deepening. |

---

### `board_t` — Complete Board State
The central state container for position evaluation, rule enforcement, and transposition lookup.

| Property | `pieces` | `occupancy` | `hash` | `fm_num` | `turn` / `castling` / `hm_clock` | *(padding)* |
|:---------|:---------|:------------|:-------|:---------|:---------------------------------|:------------|
| **Type** | `bitboard_t[2][6]` | `bitboard_t[3]` | `uint64_t` | `uint32_t` | `uint8_t` × 3 | — |
| **Size** | `96B` | `24B` | `8B` | `4B` | `3B` | `1B` |
| **Offset** | `0x00` | `0x60` | `0x78` | `0x80` | `0x84` | `0x87` |
| **Purpose** | Piece locations by color/type | Occupancy masks (W/B/Both) | Zobrist position key | Fullmove counter | Turn, castling, 50-move rule | Struct alignment |
| **Engine Tip** | Parallel bitwise ops & magic tables | Fast legality via `~occupancy[opp]` | Incremental XOR updates | Rule tracking only | Branchless indexing; bitmask ops | Total: `136B` (fits in 3 cache lines) |

#### 🔍 Design & Performance Justification
| Aspect | Implementation Detail |
|:-------|:----------------------|
| **Memory Alignment** | Fields ordered largest→smallest to minimize fragmentation. Three `uint8_t` fields share a 4-byte word, leaving 1 byte trailing padding for 8-byte alignment (`sizeof(board_t) = 136`). |
| **Cache Efficiency** | ~136 bytes total fits within three 64-byte cache lines. Enables fast `memcpy` during node exploration and reduces TLB pressure. |
| **CPU Optimization** | Incremental updates via XOR/Zobrist avoid full-state recomputation. Turn/castling/clock fields are updated branchlessly during `make_move`/`unmake_move`. |