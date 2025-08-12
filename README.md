# Saree Marketplace

A web application for buying and selling sarees online.

## Features

- Browse and search for sarees
- View detailed product information
- Add items to a shopping cart
- Checkout and place orders
- View order history
- Seller listings with contact information

## Technology Stack

### Frontend
- React.js
- CSS3
- Webpack
- Babel

### Backend
- Node.js
- Express.js
- JSON data storage

## Project Structure

```
SAREE/
├── client/          # React frontend
│   ├── public/      # Static assets
│   ├── src/         # React components and source code
│   └── webpack.config.js  # Webpack configuration
├── server/          # Node.js/Express backend
│   ├── products.json     # Sample product data
│   ├── sellers.json      # Sample seller data
│   └── index.js          # Server entry point
├── DEPLOYMENT.md    # Deployment guide
└── README.md        # This file
```

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm (v6 or higher)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/Abhirup70/SAREE.git
   cd SAREE
   ```

2. Install dependencies for the server:
   ```bash
   cd server
   npm install
   ```

3. Install dependencies for the client:
   ```bash
   cd ../client
   npm install
   ```

### Running the Application

1. Start the server:
   ```bash
   cd ../server
   npm start
   ```

2. Start the client (in a new terminal):
   ```bash
   cd client
   npm start
   ```

3. Open your browser and navigate to `http://localhost:3000`

## API Endpoints

- `GET /api/products` - Get all products
- `GET /api/products/:id` - Get a specific product
- `GET /api/sellers` - Get all sellers
- `GET /api/sellers/:id` - Get a specific seller

## Deployment

See [DEPLOYMENT.md](DEPLOYMENT.md) for detailed deployment instructions.

## Contributing

1. Fork the repository
2. Create a new branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -am 'Add some feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Create a new Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
