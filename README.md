# Catalog MCP Server

A Java 17 Model Context Protocol (MCP) server that exposes a ShopNest catalog service to MCP-compatible AI clients over standard input/output (stdio).

The server provides three tools for listing categories, searching products, and retrieving an individual product.

## Requirements

- Java 17 or newer
- Maven 3.8 or newer
- A running ShopNest catalog API

By default, the server connects to `http://localhost:8080`. Set `CATALOG_URL` to use a different catalog API base URL.

## Build

```powershell
mvn clean package
```

This creates an executable shaded JAR at:

```text
target/catalog-mcp-1.0-SNAPSHOT.jar
```

## Run

Start the MCP server:

```powershell
$env:CATALOG_URL = "http://localhost:8080"
java -jar target/catalog-mcp-1.0-SNAPSHOT.jar
```

The server communicates using MCP over stdio. Start it from an MCP client configuration rather than an interactive terminal.

## MCP client configuration

Use the following shape with MCP-compatible clients that support stdio servers. Adjust the JAR path and catalog URL for your environment.

```json
{
  "mcpServers": {
    "catalog": {
      "command": "java",
      "args": [
        "-jar",
        "C:\\path\\to\\catalog-mcp\\target\\catalog-mcp-1.0-SNAPSHOT.jar"
      ],
      "env": {
        "CATALOG_URL": "http://localhost:8080"
      }
    }
  }
}
```

Use an absolute JAR path in client configurations so the server can start correctly regardless of the client's working directory.

## Available tools

| Tool | Description | Parameters |
|---|---|---|
| `list_categories` | Lists catalog categories and the product count in each category. | None |
| `search_products` | Searches products by price range and sort order. Results are paginated with 20 products per page. | `minPrice`, `maxPrice`, `sort`, `page` |
| `get_product` | Retrieves one product by numeric ID. | `id` (required) |

### Tool parameters

**`search_products`**

- `minPrice`: lowest price in dollars; default `0`
- `maxPrice`: highest price in dollars; default `1000000`
- `sort`: `price,asc` or `price,desc`; default `price,asc`
- `page`: zero-based page number; default `0`

**`get_product`**

- `id`: numeric product ID greater than or equal to 1

Example search:

```json
{
  "minPrice": 10,
  "maxPrice": 50,
  "sort": "price,asc",
  "page": 0
}
```

## Catalog API

The server expects the following REST endpoints:

| MCP operation | Catalog endpoint |
|---|---|
| List categories | `GET /categories` |
| Search products | `GET /products/search?size=20&page={page}&sort={sort}&minPrice={min}&maxPrice={max}` |
| Get product | `GET /products/{id}` |

Successful catalog responses are returned as text. HTTP 404 responses are reported as `Not found.`; other non-success status codes are returned as tool errors.

## Development

Compile and package:

```powershell
mvn clean package
```

Run the server:

```powershell
java -jar target/catalog-mcp-1.0-SNAPSHOT.jar
```

The implementation is in `src/main/java/CatalogMcpServer.java`. Protocol logging is written to stderr so stdout remains reserved for MCP messages.
