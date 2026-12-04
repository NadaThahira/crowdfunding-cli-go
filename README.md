# Crowdfunding CLI: Role-Based Fundraising Platform in Go

A terminal-based crowdfunding simulation built in Go. The application supports role-based workflows for Project Owners and Investors, managing campaign lifecycles, fund contributions, and real-time progress tracking using in-memory static data structures and custom sorting/searching algorithms.

## Features

### Role-Based Access
- Interactive terminal login menu allowing users to switch between **Project Owner** (`Pemilik Proyek`) and **Investor** roles.

### Project Owner (`Pemilik Proyek`)
- **Campaign Management:** Create, edit, and delete fundraising campaigns with target amounts and categories.
- **Progress Monitoring:** View all active campaigns sorted by campaign name, total funds raised, or investor count.
- **Goal Tracking:** Filter and inspect campaigns that have successfully reached their funding targets.

### Investor (`Investor`)
- **Campaign Discovery:** Search available campaigns by exact name or filter by category.
- **Fund Contribution:** Invest funds into selected campaigns and modify existing contribution amounts.
- **Portfolio Overview:** Track funding progress across available campaigns.

## Data Structures & Algorithms

The application operates entirely in memory without external database dependencies, demonstrating fundamental algorithmic implementations in Go:

- **Static Storage:** Uses a fixed-size array (`Proyek`) with a maximum capacity of `1,000` `Penggalangan` structs, storing campaign name, description, category, target amount, collected funds, and investor count.

| Operation | Algorithm | Target Field(s) | Time Complexity |
| :--- | :--- | :--- | :--- |
| **Sorting** | Insertion Sort | Campaign name, investor count | `O(n^2)` |
| **Sorting** | Selection Sort | Total funds collected | `O(n^2)` |
| **Searching** | Binary Search | Campaign name (on sorted records) | `O(log n)` |
| **Searching** | Sequential Search | Campaign category | `O(n)` |

## CLI Preview

```text
===========================
           LOGIN
---------------------------
0. Keluar
1. Pemilik Proyek
2. Investor
===========================
Pilih (0/1/2)?
```

## Prerequisites

- [Go](https://go.dev/dl/) (version 1.18 or higher recommended)

## Running Locally

1. Clone the repository:
   ```bash
   git clone [https://github.com/NadaThahira/crowdfunding-cli-go.git](https://github.com/NadaThahira/crowdfunding-cli-go.git)
   cd crowdfunding-cli-go
   ```

2. Run the application:
   ```bash
   go run tubes.go
   ```

3. Select a role (`1` for Project Owner or `2` for Investor) and follow the on-screen prompts.

## Technical Notes & Limitations

- **In-Memory Persistence:** All campaign and investment records reside in memory during runtime and reset when the program exits.
- **Input Formatting:** Standard CLI token scanning requires single-token inputs without spaces for fields such as descriptions and categories (e.g., use underscores or hyphens like `Teknologi_Hijau`).
- **Future Improvements:** Persist state to JSON/SQLite storage, support multi-word string inputs via buffered readers (`bufio`), and add unit tests for the sorting and searching modules.
