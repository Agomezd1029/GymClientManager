# GymClientManager

A simple Python system to manage gym clients with data persistence.  
This project was designed as a performance test simulation and covers the main topics of Python programming: variables, control flow, functions, collections, file handling, and error management.

## 🚀 Features
- Register new clients
- List all clients
- Search clients by ID or name
- Update client information
- Delete clients
- Save and load data from JSON files (persistence)

## 📚 Data Structure
Each client contains:
- ID (unique)
- Name
- Age
- Plan type (monthly, quarterly, annual)
- Status (active/inactive)

Data is stored in:
- **List of dictionaries** (in memory)
- **JSON file** (persistent storage)

## 🛠️ Functions
- `create_client()`
- `list_clients()`
- `search_client()`
- `update_client()`
- `delete_client()`

## ▶️ How to Run
1. Clone or download the project.
2. Run the main file:
   ```bash
   python gym_client_manager.py
