# Product Search and Category Filter

A React application that allows users to search products by name and filter by category with real-time updates.

## Features

- **Search**: Real-time product search by name (case-insensitive)
- **Category Filter**: Filter products by Electronics, Clothing, Home, or All
- **Responsive Design**: Works on desktop and mobile devices
- **Modern UI**: Clean, card-based layout with hover effects

## Product Data

The application uses the following product dataset:

```javascript
const products = [
  { id: 1, name: "Laptop", category: "Electronics", price: 60000 },
  { id: 2, name: "Headphones", category: "Electronics", price: 2000 },
  { id: 3, name: "T-shirt", category: "Clothing", price: 800 },
  { id: 4, name: "Shoes", category: "Clothing", price: 2500 },
  { id: 5, name: "Coffee Mug", category: "Home", price: 300 }
];
```

## How to Run

### Option 1: Direct HTML (Recommended for quick testing)
1. Open `index.html` in your web browser
2. The application will load immediately with all functionality

### Option 2: Using React Components
If you have a React development environment:
1. Use `app.jsx` as your main component
2. Use `app.css` for styling
3. Import and render the `ProductSearchApp` component

## Test Cases

### Test Case 1 – Display All Products
- **Input**: Category: All, Search: ""
- **Expected Output**: All 5 products displayed

### Test Case 2 – Search Product
- **Input**: Search: "shoe", Category: All
- **Expected Output**: Only "Shoes" displayed

### Test Case 3 – Category Filter
- **Input**: Search: "", Category: Electronics
- **Expected Output**: "Laptop" and "Headphones" displayed

### Test Case 4 – Combined Search + Filter
- **Input**: Search: "t", Category: Clothing
- **Expected Output**: Only "T-shirt" displayed

### Test Case 5 – No Matching Results
- **Input**: Search: "phone", Category: Clothing
- **Expected Output**: "No products found" message

## Technical Implementation

### React Concepts Used
- **Functional Components**: Modern React component structure
- **useState Hook**: State management for search and filter
- **Array.filter()**: Dynamic product filtering
- **Controlled Components**: React-controlled input fields
- **Props**: Component data passing

### Key Features
- **Real-time Search**: Updates as you type
- **Case-insensitive Search**: Works regardless of letter case
- **Dynamic Filtering**: Combines search and category filters
- **Responsive Grid Layout**: Adapts to screen size
- **Hover Effects**: Interactive product cards

## File Structure

```
lecture-problem-statement/
├── index.html          # Complete standalone application
├── app.jsx            # React component
├── app.css            # Styling
└── README.md          # This file
```

## Browser Compatibility

- Chrome (recommended)
- Firefox
- Safari
- Edge

The application uses modern JavaScript features and CSS Grid, which are supported in all modern browsers.
