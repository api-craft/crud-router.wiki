
# 🚀 Getting Started with @api-craft/crud-router

Welcome to the official **@api-craft/crud-router** wiki! This guide will walk you through setting up your first CRUD API using Express and Mongoose with zero boilerplate.

---

## 📦 Installation

Install via **npm** or **pnpm**:

```bash
npm install @api-craft/crud-router
```

or

```bash
pnpm add @api-craft/crud-router
```

---

## ⚙️ Basic Setup

Make sure you have `express` and `mongoose` installed:

```bash
npm install express mongoose
```

Then use the plugin like so:

```js
import express from 'express';
import mongoose from 'mongoose';
import createCrud from '@api-craft/crud-router';

const app = express();
app.use(express.json());

mongoose.connect('mongodb://localhost:27017/crud-demo');

// Define a sample schema
const productSchema = new mongoose.Schema({
  name: String,
  price: Number,
  category: String,
});

const Product = mongoose.model('Product', productSchema);

// Generate CRUD routes
const productRouter = createCrud(Product, {
  excluded: ['remove'], // optional: exclude specific routes
});

app.use('/api/products', productRouter);

app.listen(3000, () => {
  console.log('🚀 Server running at http://localhost:3000');
});
```

---

## 🔧 Configuration Options

| Option | Type | Description |
|--------|------|-------------|
| `excluded` | `string[]` | Exclude specific routes (e.g., `["getAll", "remove"]`) |
| `hooks` | `object` | Hook into route lifecycles like `beforeCreate`, `afterUpdate`, etc. |
| `middlewares` | `object` | Apply custom middleware to specific routes |

---

## 🪝 Lifecycle Hooks

You can customize the behavior using lifecycle hooks:

```js
const productRouter = createCrud(Product, {
  hooks: {
    beforeCreate: async (data) => {
      data.category = data.category || 'uncategorized';
      return data;
    },
    afterGetAll: async (results) => {
      console.log('Total products:', results.length);
      return results;
    }
  }
});
```

---

## 🧱 Middleware Example

```js
const productRouter = createCrud(Product, {
  middlewares: {
    delete: [(req, res, next) => {
      if (!req.user?.isAdmin) return res.status(403).send('Forbidden');
      next();
    }]
  }
});
```

---

## 🔍 Advanced Query Support

Use MongoDB-style filters directly in query strings:

```
GET /api/products?price[gt]=100&category=electronics
```

| Operator | Description |
|----------|-------------|
| `gt`     | Greater than |
| `gte`    | Greater than or equal |
| `lt`     | Less than |
| `lte`    | Less than or equal |
| `ne`     | Not equal |
| `in`     | In array |

---

## 📄 Projection & Population

- **Projection**: Only return certain fields  
  ```
  GET /api/products?fields=name,price
  ```

- **Populate**: Automatically populate Mongoose references  
  ```
  GET /api/products?populate=category
  ```

---

## 🔁 Bulk Operations

Supported routes:

- `POST /bulk-create`  
- `PATCH /bulk-update`  
- `DELETE /bulk-delete`

Each accepts an array of objects or IDs as appropriate.

---

## ✅ Example API Routes

| Method | Route | Description |
|--------|-------|-------------|
| `GET` | `/api/products` | Get all with filtering and pagination |
| `GET` | `/api/products/:id` | Get single item |
| `POST` | `/api/products` | Create new item |
| `PATCH` | `/api/products/:id` | Update item |
| `DELETE` | `/api/products/:id` | Delete item |
| `POST` | `/api/products/bulk-create` | Bulk create |
| `PATCH` | `/api/products/bulk-update` | Bulk update |
| `DELETE` | `/api/products/bulk-delete` | Bulk delete |

---

## 📚 Tips

- Add authentication using middleware per route.
- Combine multiple `createCrud()` routers to build large APIs quickly.
- Use `excluded` to hide write operations for read-only resources.

---

## 🧪 Test Your API

Use Postman, Insomnia, or curl to test the endpoints quickly:

```bash
curl http://localhost:3000/api/products?price[gt]=50
```

---

## 🛠 Example Project Repo

A full working demo is available here:  
👉 [https://github.com/your-org/crud-router-demo](#) *(replace with actual link)*
