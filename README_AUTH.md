# Authentication System for E-commerce App

This document explains how the authentication system works for cart, wishlist, and buy now actions.

## Overview

The app now requires users to be logged in before they can:
- Add items to cart
- Add items to wishlist  
- Proceed to checkout (Buy Now)

## How It Works

### 1. Authentication Check
When a user clicks on any of these actions:
- The system checks if they have a valid authentication token
- If not authenticated, they are redirected to the login page
- The intended action is stored temporarily

### 2. Pending Actions
The system stores the user's intended action in localStorage:
```javascript
{
  type: 'addToCart' | 'addToWishlist' | 'buyNow',
  product: 'Product Name'
}
```

### 3. After Login/Signup
- User completes authentication
- System retrieves the pending action
- User is informed about what they can now do
- Pending action is cleared

## Components Updated

### ProductDetail.jsx
- `handleAddToBag()` - Now requires authentication
- `handleAddToWishlist()` - Now requires authentication  
- `handleBuyNow()` - New function that requires authentication and redirects to checkout

### ProductCard.jsx
- `handleAddToCart()` - Now requires authentication
- `handleAddToWishlist()` - Now requires authentication

### Cart.jsx
- Entire component now requires authentication
- Unauthenticated users are redirected to login

### Checkout.jsx
- Entire component now requires authentication
- Unauthenticated users are redirected to login
- Empty cart users are redirected to cart

### Login.jsx
- Handles pending actions after successful login
- Shows appropriate messages based on pending action

### Signup.jsx
- Informs users about pending actions after successful signup

## Files Created

### utils/auth.js
Contains authentication utility functions:
- `isAuthenticated()` - Checks if user is logged in
- `requireAuth(action, navigate)` - Redirects to login if not authenticated
- `getPendingAction()` - Retrieves stored pending action
- `clearPendingAction()` - Clears stored pending action

### contexts/AuthContext.js
Provides authentication state throughout the app:
- User information
- Login/logout functions
- Authentication status

### components/AuthPrompt.jsx
Modal component for authentication prompts (can be used for future enhancements)

## Usage Example

```javascript
import { requireAuth } from '../utils/auth';

const handleAddToCart = () => {
  // Check authentication before adding to cart
  if (!requireAuth({ type: 'addToCart', product: product.name }, navigate)) {
    return;
  }
  
  // Proceed with adding to cart
  // ... cart logic
};
```

## Security Features

1. **Token-based Authentication**: Uses JWT tokens stored in localStorage
2. **Route Protection**: Protected routes redirect to login
3. **Action Preservation**: User's intended action is preserved during authentication flow
4. **Automatic Redirects**: Users are automatically redirected after authentication

## Future Enhancements

1. **Token Expiration**: Add token expiration handling
2. **Refresh Tokens**: Implement refresh token mechanism
3. **Social Login**: Add Google, Facebook login options
4. **Remember Me**: Implement "remember me" functionality
5. **Password Reset**: Add password reset functionality

