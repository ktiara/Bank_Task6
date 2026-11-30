# Exercise 10: Using I/O — Task 6 (Bank Identification via NBP)

**Course:** Java Programming  
**University:** Akademia Finansów i Biznesu Vistula (Vistula University)  
**Author:** Tiara Kali (Student ID: 77750)  

---

## Overview

This project is a solution for **Task 6** from **Exercise 10 (Using I/O)**. The program identifies the Polish bank associated with a user's bank account based on the first three digits of the account number, using live data from the National Bank of Poland (NBP).

---

## Task Description

1. Prompt the user to enter the **first three digits** of a bank account number.
2. Fetch and read the text file directly from the official NBP URL:  
   `https://ewib.nbp.pl/plewibnra?dokNazwa=plewibnra.txt`
3. Parse the loaded content to extract two fields:
   - **Abbreviated bank number** (first 3 digits)
   - **Name of the bank**
4. Display the corresponding bank name to the user (or notify if no matching bank code is found).

---

## How It Works

- **Input Handling:** Reads a 3-digit prefix from standard input (`Scanner` / `BufferedReader`) and validates the format.
- **Network I/O Stream:** Opens a `URL` connection to the NBP endpoint and reads the file line by line via `InputStreamReader` and `BufferedReader`.
- **Parsing & Lookup:** Splits each record from the NBP directory, matches the abbreviated bank identifier against the user's input, and prints the resolved bank name.

---

## Requirements

- **Java Development Kit (JDK):** Java 17 or higher
- **Internet Connection:** Required to fetch the live `plewibnra.txt` file from `ewib.nbp.pl`

---

## How to Run

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd <repository-folder>
