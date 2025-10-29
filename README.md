# Shop - iOS E-commerce Application

A modern e-commerce iOS application built with SwiftUI and Firebase, featuring a complete shopping experience with user authentication, product catalog, shopping cart, and admin panel.

### 📱 Features

#### For Users
- **Authentication**: Secure user registration and login via Firebase Authentication
- **Product Catalog**: Browse through available products with images and descriptions
- **Product Details**: View detailed information about each product
- **Shopping Cart**: Add products to cart and manage quantities
- **Order Management**: Place orders and track order history
- **User Profile**: Manage personal information and view order history

#### For Administrators
- **Admin Panel**: Dedicated interface for administrators
- **Product Management**: Add, edit, and remove products from the catalog
- **Order Management**: View and manage all customer orders
- **Order Status Updates**: Update order statuses (pending, processing, completed, etc.)
- **Image Upload**: Upload product images to Firebase Storage

### 🏗️ Architecture

The application follows the **MVVM (Model-View-ViewModel)** architecture pattern:

- **Model**: Data structures (`Product`, `Order`, `Position`, `UserModel`, `OrderStatus`)
- **View**: SwiftUI views for UI presentation
- **ViewModel**: Business logic and state management
- **Services**: Firebase integration layer

### 📂 Project Structure

```
Shop/
├── Model/
│   ├── Product.swift          # Product data model
│   ├── Order.swift            # Order data model
│   ├── Position.swift         # Cart position model
│   ├── UserModel.swift        # User data model
│   └── OrderStatus.swift      # Order status enum
├── View/
│   ├── AuthView.swift         # Authentication screen
│   ├── CatalogView.swift      # Product catalog
│   ├── ProductDetailView.swift # Product details
│   ├── CartView.swift         # Shopping cart
│   ├── ProfileView.swift      # User profile
│   ├── MainTabBarView.swift   # Main tab navigation
│   ├── AdminInterface/
│   │   ├── AdminOrdersView.swift  # Admin orders list
│   │   ├── OrderView.swift        # Order details
│   │   └── AddProductView.swift   # Add/edit products
│   └── Components/
│       ├── ProductCell.swift      # Product list item
│       ├── OrderCell.swift        # Order list item
│       ├── PositionCell.swift     # Cart item
│       └── ImagePicker.swift      # Image picker component
├── ViewModel/
│   ├── CatalogViewModel.swift
│   ├── ProductDetailViewModel.swift
│   ├── CartViewModel.swift
│   ├── ProfileViewModel.swift
│   ├── OrderViewModel.swift
│   ├── AdminOrdersViewModel.swift
│   └── MainTabBarViewModel.swift
├── Services/
│   ├── AuthService.swift      # Firebase Authentication
│   ├── DataBaseService.swift  # Firestore database operations
│   └── StorageService.swift   # Firebase Storage for images
└── ShopApp.swift              # App entry point
```

### 🛠️ Technologies

- **SwiftUI**: Modern declarative UI framework
- **Firebase Authentication**: User authentication and authorization
- **Cloud Firestore**: NoSQL database for products, orders, and user data
- **Firebase Storage**: Image storage and retrieval
- **Combine**: Reactive programming for data flow
- **MVVM Pattern**: Clean architecture and separation of concerns

### 🚀 Getting Started

#### Prerequisites

- Xcode 14.0 or later
- iOS 15.0 or later
- CocoaPods or Swift Package Manager
- Firebase account

#### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/Shop.git
cd Shop
```

2. Install dependencies (if using CocoaPods):
```bash
pod install
```

3. Open the project:
```bash
open Shop.xcodeproj
# or if using CocoaPods:
open Shop.xcworkspace
```

4. Configure Firebase:
   - Create a new project in [Firebase Console](https://console.firebase.google.com/)
   - Add an iOS app to your Firebase project
   - Download `GoogleService-Info.plist`
   - Replace the existing `GoogleService-Info.plist` in the project

5. Set up Firebase services:
   - Enable **Authentication** (Email/Password)
   - Create a **Firestore Database**
   - Set up **Firebase Storage**

6. Configure Firestore collections:
   - `products` - for product catalog
   - `orders` - for customer orders
   - `positions` - for order items
   - `users` - for user profiles

7. Build and run the project in Xcode

#### Admin Access

To access the admin panel, you need to set the admin user ID in `ShopApp.swift`:

```swift
if user.uid == "YOUR_ADMIN_USER_ID" {
    AdminOrdersView()
}
```

### 📝 Usage

1. **Register/Login**: Create an account or sign in
2. **Browse Products**: View available products in the catalog
3. **Add to Cart**: Select products and add them to your cart
4. **Place Order**: Review your cart and place an order
5. **Track Orders**: View order history in your profile

### 🔒 Security Notes

- The admin user ID is currently hardcoded. For production, implement proper role-based access control
- Ensure Firestore security rules are properly configured
- Never commit `GoogleService-Info.plist` with sensitive data to public repositories
