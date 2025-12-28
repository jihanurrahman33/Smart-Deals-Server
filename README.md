# Smart Deals Server

A Node.js backend server for a smart deals auction platform that allows users to create product listings, place bids, and manage user accounts.

## Features

- **User Management**: Register and manage user accounts with duplicate email prevention
- **Product Management**: Create, read, update, and delete product listings
- **Bidding System**: Place, view, and manage bids on products
- **Latest Products**: Retrieve the 6 most recently added products
- **User-specific Queries**: Filter products and bids by email

## Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js v5
- **Database**: MongoDB (using MongoDB Atlas)
- **Dependencies**:
  - `cors` - Enable Cross-Origin Resource Sharing
  - `dotenv` - Environment variable management
  - `mongodb` - MongoDB Node.js driver

## Prerequisites

Before running this project, ensure you have:

- Node.js (v14 or higher)
- MongoDB Atlas account
- A `.env` file with required environment variables

## Installation

1. Clone the repository:
```bash
git clone https://github.com/jihanurrahman33/Smart-Deals-Server.git
cd Smart-Deals-Server
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the root directory with the following variables:
```env
DB_USER=your_mongodb_username
DB_PASS=your_mongodb_password
PORT=3000
```

4. Start the server:
```bash
npm start
```

The server will run on `http://localhost:3000` (or your specified PORT).

## API Endpoints

### Root
- `GET /` - Health check endpoint

### Users
- `POST /users` - Create a new user (prevents duplicates by email)
  - Body: `{ email, name, ... }`

### Products
- `GET /latest-products` - Get the 6 most recent products
- `GET /products` - Get all products (optional query: `?email=user@email.com`)
- `GET /products/:id` - Get a specific product by ID
- `POST /products` - Create a new product
  - Body: `{ title, price_min, price_max, image, email, created_at, ... }`
- `PATCH /products/:id` - Update a product
  - Body: `{ name, price }`
- `DELETE /products/:id` - Delete a product

### Bids
- `GET /bids` - Get all bids (optional query: `?email=user@email.com`)
- `GET /products/bids/:productId` - Get all bids for a specific product (sorted by bid price descending)
- `POST /bids` - Create a new bid
  - Body: `{ product, buyer_email, bid_price, ... }`
- `PATCH /bids/:id` - Update a bid
  - Body: `{ status, ... }`
- `DELETE /bids/:id` - Delete a bid

## Database Structure

### Collections

1. **users**: Stores user information
2. **products**: Stores product listings
3. **bids**: Stores bid information linked to products

## Environment Variables

| Variable | Description |
|----------|-------------|
| `DB_USER` | MongoDB Atlas username |
| `DB_PASS` | MongoDB Atlas password |
| `PORT` | Server port (default: 3000) |

## Scripts

- `npm start` - Start the server
- `npm test` - Run tests (not configured yet)

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the ISC License.

## Author

[jihanurrahman33](https://github.com/jihanurrahman33)

## Support

For support, please open an issue in the GitHub repository.