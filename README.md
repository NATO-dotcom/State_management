# GadgetStore

A Flutter-based e-commerce application for browsing and purchasing gadgets, featuring a product catalog, shopping cart, and user-friendly interface.

## Features

- **Product Catalog**: Browse a list of gadgets with images, prices, and descriptions.
- **Shopping Cart**: Add/remove items, view cart totals, and manage quantities.
- **Responsive Design**: Optimized for mobile devices with a clean, modern UI.
- **Dummy Data**: Includes sample product data for demonstration purposes.
- **Theming**: Custom app theme with consistent colors and fonts.
- **Price Formatting**: Utility for displaying prices in a user-friendly format.

## Folder Structure

```
GadgetStore/
├
├── lib/                           # Main Flutter application code
│   ├── main.dart                  # App entry point
│   ├── data/
│   │   └── dummy_products.dart    # Sample product data
│   ├── models/
│   │   ├── cart_item.dart         # Cart item model
│   │   └── products.dart          # Product model
│   ├── screens/
│   │   ├── cart_screen.dart       # Shopping cart screen
│   │   └── home_screen.dart       # Home/product listing screen
│   ├── utils/
│   │   ├── app_theme.dart         # App theming utilities
│   │   └── price_formatter.dart   # Price formatting utility
│   └── widgets/
│       ├── cart_badge_icon.dart   # Cart icon with badge
│       ├── cart_item_row.dart     # Individual cart item widget
│       ├── empty_cart.dart        # Empty cart state widget
│       └── product_card.dart      # Product display card

```

## Getting Started

### Prerequisites

- Flutter SDK (version 3.0 or later recommended)
- Dart SDK
- Android Studio or VS Code with Flutter extensions
- A connected device or emulator for testing

### Installation

1. Clone the repository:
   ```
   git clone <repository-url>
   cd GadgetStore
   ```

2. Install dependencies:
   ```
   flutter pub get
   ```

3. Run the app:
   ```
   flutter run
   ```

### Building for Production

- **Android APK**: `flutter build apk`
- **iOS**: `flutter build ios` (requires macOS and Xcode)
- **Web**: `flutter build web`

## Dependencies

Key packages used (from pubspec.yaml):
- `flutter`: Core Flutter framework
- `cupertino_icons`: iOS-style icons
- `provider`: State management (for cart and app state)

For a full list, see pubspec.yaml.

## Architecture Overview

- **State Management**: Uses the Provider package for managing cart state across screens.
- **Models**: Data classes for products and cart items.
- **Screens**: Separate screens for home (product listing) and cart.
- **Widgets**: Reusable UI components like product cards and cart rows.
- **Utils**: Helper classes for theming and formatting.

The app starts in `main.dart`, which sets up the provider and navigates to the home screen.

## Contributing

1. Fork the repository.
2. Create a feature branch.
3. Make your changes and add tests.
4. Submit a pull request.

## License

This project is licensed under the MIT License - see the LICENSE file for details.

---
