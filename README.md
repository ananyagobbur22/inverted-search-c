# Inverted Search using Hashing (C)

## 📌 Overview
This project implements an inverted search system that maps words to the files in which they appear. It uses hashing and linked lists to efficiently index and retrieve documents based on user queries.

## 🚀 Features
- Build inverted index from multiple files
- Fast search using hashing
- Linked list handling for collisions
- Displays files containing the searched word

## 🛠️ Technologies Used
- C Programming
- Hash Tables
- Linked Lists
- File Handling
- Dynamic Memory Allocation

## ⚙️ How It Works
- Reads multiple input files
- Tokenizes words
- Stores them in hash table
- Each entry links to list of file references
- Search retrieves files instantly

## 🧪 Usage

### Compile

inverted-search-c/
│
├── src/
│   ├── main.c
│   ├── hash.c
│   ├── list.c
│   └── search.c
│
├── include/
│   ├── hash.h
│   ├── list.h
│   └── search.h
│
├── test_files/
│   ├── file1.txt
│   ├── file2.txt
