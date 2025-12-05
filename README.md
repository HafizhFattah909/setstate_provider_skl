# setstate_provider_skl

SETSTATE_PROVIDER_SKL

## Getting Started

# 🛒 Shopping Cart & Authentication App

![Flutter](https://img.shields.io/badge/Flutter-3.0+-blue.svg)
![Dart](https://img.shields.io/badge/Dart-3.0+-blue.svg)
![License](https://img.shields.io/badge/License-Academic-green.svg)

**Latihan Tugas - Mobile Programming**  
Implementasi setState(tidak kalkulator), Provider, dan Shopping Cart Management

---

## 📋 Informasi Project

| Detail | Keterangan |
|--------|------------|
| **Nama Project** | Shopping Cart & Auth App |
| **Topik** | setState(tidak kalkulator), Provider, Cart Management |
| **Mata Kuliah** | Mobile Programming |
| **Nama Mahasiswa** | Muhammad Hafizh Fattah |
| **NIM** | 221080200086 |
| **Kelas** | 7A1 |

---

## 🎯 Deskripsi Project

Aplikasi e-commerce lengkap dengan fitur:
- ✅ **Authentication (Login Simulation)**
- ✅ **Product Listing dengan Grid**
- ✅ **Shopping Cart Management**
- ✅ **Add/Remove/Update Quantity**
- ✅ **Real-time Cart Counter**
- ✅ **Checkout Simulation**
- ✅ **Responsive Design**

---

### 2️⃣ **Provider Implementation (Simplified)**
```dart
// Buat aplikasi sederhana
class AppState {
  static User? currentUser;
  static List<CartItem> cart = [];
  
  // Login form (simulasi)
  static void login(User user) {
    currentUser = user;
  }
  
  // Jika user menekan login → simpan nama user ke Provider
  static void addToCart(Product product) {
    cart.add(CartItem(product: product));
  }
  
  // Tampilkan nama user di halaman Home
  Text('Hello, ${AppState.currentUser?.name}!')
  
  // Tambahkan button "Logout" yang membersihkan state
  static void logout() {
    currentUser = null;
    cart.clear();
  }
}
```

### 3️⃣ **Studi Kasus Lanjutan**

#### **Buat aplikasi keranjang belanja:**

#### **List barang:**
```dart
static List<Product> products = [
  Product(id: 1, name: 'Headphone', price: 299000),
  Product(id: 2, name: 'Smart Watch', price: 1500000),
  Product(id: 3, name: 'Laptop Gaming', price: 15000000),
  // ... 6 products total
];
```

#### **Tombol "Tambah ke Cart":**
```dart
ElevatedButton(
  onPressed: () {
    setState(() {
      AppState.addToCart(product);
    });
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(content: Text('${product.name} added to cart')),
    );
  },
  child: Icon(Icons.add),
)
```

#### **Jumlah cart tampil di AppBar:**
```dart
Stack(
  children: [
    IconButton(
      icon: Icon(Icons.shopping_cart),
      onPressed: () => Navigator.push(...),
    ),
    if (AppState.getCartCount() > 0)
      Positioned(
        right: 8, top: 8,
        child: Container(
          padding: EdgeInsets.all(4),
          decoration: BoxDecoration(
            color: Colors.red,
            shape: BoxShape.circle,
          ),
          child: Text('${AppState.getCartCount()}'),
        ),
      ),
  ],
)
```

#### **Gunakan Provider:**
```dart
// Simplified state management
class AppState {
  static void addToCart(Product product) {
    final existingIndex = cart.indexWhere((item) => 
      item.product.id == product.id
    );
    if (existingIndex >= 0) {
      cart[existingIndex].quantity++;
    } else {
      cart.add(CartItem(product: product));
    }
  }
  
  static int getCartCount() {
    return cart.fold(0, (sum, item) => sum + item.quantity);
  }
  
  static double getTotal() {
    return cart.fold(0, (sum, item) => 
      sum + (item.product.price * item.quantity)
    );
  }
}
```
---

## 📦 Widget yang Digunakan

### **Authentication & State Management (25 Widgets):**

1. **StatefulWidget** - Login, Home, Cart screens
2. **TextFormField** - Input nama dan email
3. **Form** - Form validation
4. **GlobalKey<FormState>** - Form state management
5. **TextEditingController** - Input controller
6. **setState()** - Update UI reactively
7. **Navigator.push()** - Navigate forward
8. **Navigator.pop()** - Navigate back
9. **Navigator.pushReplacement()** - Replace route
10. **Navigator.pushAndRemoveUntil()** - Clear stack

### **Layout & UI (15 Widgets):**

11. **Scaffold** - Page structure
12. **AppBar** - Top bar
13. **SafeArea** - Avoid notch
14. **SingleChildScrollView** - Scrollable content
15. **Column** - Vertical layout
16. **Row** - Horizontal layout
17. **Expanded** - Fill space
18. **GridView.builder** - Product grid
19. **ListView.builder** - Cart list
20. **Stack** - Overlay widgets
21. **Positioned** - Absolute positioning
22. **Container** - Box with styling
23. **Padding** - Add spacing
24. **SizedBox** - Fixed spacing
25. **ClipRRect** - Rounded corners

### **Input & Interaction (10 Widgets):**

26. **ElevatedButton** - Primary buttons
27. **IconButton** - Icon buttons
28. **InkWell** - Tap detection
29. **GestureDetector** - Gesture handling
30. **TextButton** - Text buttons
31. **FloatingActionButton** - FAB (if needed)
32. **SnackBar** - Feedback messages
33. **AlertDialog** - Confirmation dialogs
34. **showDialog()** - Show dialogs
35. **ScaffoldMessenger** - Show snackbars

### **Display & Content (5 Widgets):**

36. **Text** - Display text
37. **Icon** - Display icons
38. **Image.network** - Network images
39. **FittedBox** - Resize content
40. **CircleAvatar** - Circular image

---

## 🎨 State Management Implementation

### **Simple State Management:**

```dart
class AppState {
  // User state
  static User? currentUser;
  
  // Cart state
  static List<CartItem> cart = [];
  
  // Products data
  static List<Product> products = [...];
  
  // Cart operations
  static void addToCart(Product product) { }
  static void removeFromCart(int productId) { }
  static void updateQuantity(int productId, int quantity) { }
  static void clearCart() { }
  
  // User operations
  static void logout() {
    currentUser = null;
    clearCart();
  }
  
  // Getters
  static int getCartCount() { }
  static double getTotal() { }
}
```

### **setState Usage:**

```dart
// Add to cart
setState(() {
  AppState.addToCart(product);
});

// Update quantity
setState(() {
  AppState.updateQuantity(productId, newQuantity);
});

// Remove from cart
setState(() {
  AppState.removeFromCart(productId);
});

// Logout
setState(() {
  AppState.logout();
});
```

---