# Model Context Protocol (MCP) Servers

A collection of custom **Model Context Protocol (MCP)** servers built using Python and FastMCP. These servers extend AI assistants like Claude Desktop and VS Code with useful tools and persistent data storage.

## GitHub Repository

**Repository:** [MCP_concepts](https://github.com/Punitha1705/MCP_concepts)

## What is MCP?

The **Model Context Protocol (MCP)** is an open standard that allows AI applications to connect with external tools, data sources, and services.

### Core Architecture
- **MCP Host / Client:** AI applications such as Claude Desktop, VS Code, and Cursor.
- **MCP Server:** A Python program that provides tools and capabilities.
- **Transport Layer:** Enables communication between the client and server, commonly using STDIO.

## Features

- Custom MCP servers using Python and FastMCP.
- Product and inventory management.
- Add, view, search, update, and delete products.
- Low-stock product identification.
- JSON-based data storage.
- Tools for AI assistants through MCP.

## Technologies Used

- Python
- Model Context Protocol (MCP)
- FastMCP
- JSON
- STDIO Transport

## Prerequisites

- Python 3.10+
- MCP Python SDK (`mcp[cli]`)
- An MCP-compatible client such as Claude Desktop or VS Code.

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Punitha1705/MCP_concepts.git
cd MCP_concepts
```

### 2. Install Dependencies

```bash
pip install "mcp[cli]"
```

### 3. Run the Inventory MCP Server

```bash
python inventory_mcp.py
```

## Inventory Management Tools

- `add_product` – Add a new product.
- `view_all_products` – View all available products.
- `search_product_by_id` – Search for a product using its ID.
- `update_product_quantity` – Update product stock.
- `delete_product` – Remove a product.
- `get_low_stock_products` – Identify products with quantity below 5.

## Data Storage

Inventory details are stored in `inventory_data.json`. The file is created automatically when the server runs for the first time.



- GitHub: [Punitha1705](https://github.com/Punitha1705)
- Project Repository: [MCP_concepts](https://github.com/Punitha1705/MCP_concepts)
