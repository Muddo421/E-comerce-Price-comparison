# Online Price Comparison System

A MERN-stack web app that compares product prices across e-commerce stores in real time, so users can find the best deal in one place instead of checking each site by hand.

> In testing, it reduced manual price-checking time by 80% for test users.



## Features

- Search any product and see prices from multiple online stores side by side
- Real-time price data fetched through APIs and web scraping
- Clean, responsive interface built with React
- REST API backend built with Node.js and Express
- Product and price data stored in MongoDB
- [Add or remove: sort by lowest price, price history, user login, wishlist, etc.]

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React.js, [CSS framework, e.g. Tailwind / Bootstrap] |
| Backend | Node.js, Express.js |
| Database | MongoDB (Mongoose) |
| Data sources | [APIs used, e.g. store APIs] and web scraping with [Cheerio / Puppeteer / Axios] |

## How It Works

1. The user searches for a product on the React frontend.
2. The request goes to the Express backend.
3. The backend collects prices from supported stores using APIs and web scraping.
4. Results are cleaned, combined and returned to the frontend.
5. The user sees all prices in one view and can open the store with the best deal.

## Project Structure

```
price-comparison/
├── client/          # React frontend
├── server/          # Express backend
│   ├── routes/
│   ├── controllers/
│   ├── models/
│   └── scrapers/    # Store-specific scraping logic
├── .env.example
└── README.md
```



## Getting Started

### Prerequisites

- Node.js (v16 or later)
- MongoDB (local install or MongoDB Atlas)
- npm

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/Muddo421/<your-repo-name>.git
cd <your-repo-name>

# 2. Install backend dependencies
cd server
npm install

# 3. Install frontend dependencies
cd ../client
npm install
```

### Environment Variables

Create a `.env` file inside `server/`:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
# Add any API keys your project uses:
# API_KEY=your_api_key
```

Never commit your `.env` file. Keep it in `.gitignore`.

### Run the App

```bash
# Start the backend (from /server)
npm start

# Start the frontend (from /client)
npm start
```

The app runs at `http://localhost:3000` and the API at `http://localhost:5000`.

## Limitations

- Prices depend on the availability and structure of the source websites. If a store changes its layout, its scraper may need an update.
- Use scraping responsibly and follow each website's terms of service and `robots.txt`.

## Future Improvements

- Price history charts and price-drop alerts
- Support for more stores
- User accounts and saved wishlists
- Caching to speed up repeated searches

## Author

**Muddassir**
GitHub: [Muddo421](https://github.com/Muddo421)

## License

This project is open source and available under the [MIT License](LICENSE).
