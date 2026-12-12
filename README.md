# BOOKHAVEN — Online Bookstore

BOOKHAVEN is a student-project ecommerce bookstore demonstrating three connected layers:

1. **Frontend:** HTML, CSS, and JavaScript.
2. **API:** Node.js and Express.
3. **Business logic:** GnuCOBOL performs order validation and all money calculations.

> This is a learning/demo application. It does not take payments, create customer accounts, or persist orders in a database. Product stock is held in server memory and resets when the server restarts.

## Features

- Responsive bookstore homepage and product catalog
- Eight sample books with prices and stock quantities
- Search and category filters
- Shopping cart with quantity controls
- Checkout through a real Express API
- COBOL validates product IDs, quantity, and stock
- COBOL calculates line subtotals and the grand total
- API returns the COBOL result to the browser

## Project structure

```text
bookhaven-project/
├── frontend/
│   ├── index.html
│   ├── styles.css
│   └── app.js
├── cobol/
│   └── bookstore.cob
├── server.js
├── package.json
├── .gitignore
└── README.md
```

## Requirements

- Node.js 18 or newer
- npm
- GnuCOBOL compiler (`cobc`)
- GitHub Codespaces or a Linux/macOS development environment

## Run in GitHub Codespaces (Ubuntu)

1. Open your GitHub repository in Codespaces.
2. Open the terminal.
3. Install GnuCOBOL:

   ```bash
   sudo apt update
   sudo apt install -y gnucobol
   ```

4. Confirm the compiler is installed:

   ```bash
   cobc --version
   ```

5. Install the Node.js dependencies:

   ```bash
   npm install
   ```

6. Start the application:

   ```bash
   npm start
   ```

7. Open the forwarded port **3000** when Codespaces offers it. The frontend and API are served by the same Express application.

The server compiles `cobol/bookstore.cob` at startup. If compilation fails, the server exits instead of pretending that the COBOL calculation worked.

## How the three parts work together

1. The browser requests `GET /api/products` and displays the catalog.
2. The customer adds books and quantities to the cart.
3. At checkout, the browser sends `POST /api/orders` with product IDs and quantities.
4. Express looks up trusted prices and current stock in its server-side catalog.
5. Express sends fixed-width records to the compiled COBOL executable through standard input.
6. COBOL checks the product ID, numeric fields, quantity, and stock. It calculates every subtotal and the grand total in centavos.
7. COBOL writes result records to standard output.
8. Express parses the COBOL output and returns a JSON order result.
9. The browser displays the returned order details and grand total.

**Important:** JavaScript displays an estimated cart total for convenience, but the checkout result is calculated by COBOL. The API does not use the browser's estimated total.

## COBOL input/output contract

Each order item is sent to COBOL as one 19-character line:

| Field | Width | Meaning |
|---|---:|---|
| Product ID | 3 | Numeric ID from 001 to 008 |
| Price | 8 | Price in centavos |
| Quantity | 4 | Requested whole-number quantity |
| Stock | 4 | Current available stock |

Example layout (illustrative): `00100045000020015`

COBOL emits one `ITEM|id|quantity|subtotal-in-centavos` line for each valid item, followed by `OK|grand-total-in-centavos`. If validation fails, it emits an `ERROR|...` line. Express rejects the order if it receives an error.

The server uses the product catalog as the trusted source of prices and stock; customers cannot submit their own prices.

## API endpoints

### `GET /api/health`

Returns API health and confirms that the COBOL program was compiled at startup.

### `GET /api/products`

Returns the product catalog, including current in-memory stock.

### `POST /api/orders`

Request body:

```json
{
  "items": [
    { "productId": 1, "quantity": 2 },
    { "productId": 2, "quantity": 1 }
  ]
}
```

A successful response includes an order reference, item subtotals, grand total, and `calculationEngine: "GnuCOBOL"`.

## Manual testing checklist

- Open the home page and confirm the eight books appear.
- Search for a title such as `Atomic Habits`.
- Filter by a category such as `Finance`.
- Add a book to the cart and change its quantity.
- Place a valid order and confirm the result says `GnuCOBOL`.
- Try requesting more copies than the displayed stock; the API should reject the order.
- Try a zero quantity through an API test; COBOL should reject it.
- Try an unknown product ID through an API test; the API should reject it.
- Open `/api/health` and confirm `cobol` is `compiled`.

Example API test using curl:

```bash
curl -X POST http://localhost:3000/api/orders \
  -H "Content-Type: application/json" \
  -d '{"items":[{"productId":1,"quantity":2}]}'
```

Example invalid quantity test:

```bash
curl -X POST http://localhost:3000/api/orders \
  -H "Content-Type: application/json" \
  -d '{"items":[{"productId":1,"quantity":0}]}'
```

## Notes and limitations

- Stock is stored in memory, not a database. Restarting the server restores the sample stock.
- Orders are not permanently saved.
- The application does not process real payments.
- Book cover images are loaded from Open Library's cover service. If an image is unavailable, a designed fallback cover appears.
- The COBOL integration uses `/dev/stdin`, so this setup is intended for Linux-based Codespaces.
- The server compiles COBOL at startup. The generated executable is ignored by Git and should not be committed.

## Be ready to explain

- **Frontend:** collects selections and displays API responses.
- **Express API:** validates request structure, supplies trusted catalog data, invokes COBOL, and formats the response.
- **COBOL:** validates numeric product/quantity/stock fields and performs subtotal and grand-total arithmetic.
- **Integration:** Node.js sends fixed-width order records to COBOL through standard input and reads its standard output.
