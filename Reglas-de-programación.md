
## 🐘 PHP Code Style Guide

### **Naming Conventions**

- **Functions and Variables:** use `camelCase` format.  
  Example: `getUserData()`, `userEmail`
- **Classes:** use `PascalCase` format.  
  Example: `UserController`, `EmailService`
- **Constants:** use **ALL_CAPS** with underscores.  
  Example: `MAX_USERS`, `API_KEY`
- **Routes:** should be defined in **lowercase**, with functionalities separated by slashes (`/`).  
  Example: `controller/functionality`, e.g., `item/add`

---

### **Spacing and Indentation**

The project uses **[Laravel Pint](https://laravel.com/docs/master/pint)** as an automatic PHP code styler.  
Laravel Pint ensures proper spacing, indentation, and overall consistency according to the **[PSR-12 Coding Standard](https://www.php-fig.org/psr/psr-12/)**.

Before every commit, you **must** run Laravel Pint to format your PHP files.

To execute Laravel Pint, run the following command in your terminal:

```bash
./vendor/bin/pint
```

---

### **When to Use Laravel Pint**

Laravel Pint should be used **regularly throughout the development process**, ideally **before every commit**, to ensure a consistent and clean code style across the entire project.
