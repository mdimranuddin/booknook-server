# 📚 BookNook Server

[![Live API](https://img.shields.io/badge/Live-API-22C55E)](https://booknook-server-one.vercel.app)
![Express](https://img.shields.io/badge/Express.js-API-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?logo=mongodb&logoColor=white)
![JWT](https://img.shields.io/badge/Security-JWT-F59E0B)
![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-000000?logo=vercel&logoColor=white)

> 🔧 The REST API behind **BookNook – A Small Online Library**.
> It stores books and borrows, and protects every write action with a JWT check.

## 🔗 Links

| What | Link |
|---|---|
| 🔧 **Live API** | https://booknook-server-one.vercel.app |
| 🌐 **Live site** | https://booknook-client-rho.vercel.app |
| 💻 **Client repository** | https://github.com/mdimranuddin/booknook-client |

## 🛣 API Routes

| Method | Route | Access | What it does |
|---|---|---|---|
| `GET` | `/books` | 🌍 Public | All books, newest first (`?limit=6` for the Home page) |
| `GET` | `/books/:id` | 🌍 Public | One book |
| `POST` | `/books` | 🔒 JWT | Add a book |
| `PATCH` | `/books/:id` | 🔒 JWT, owner only | Update a book |
| `DELETE` | `/books/:id` | 🔒 JWT, owner only | Delete a book |
| `POST` | `/borrows` | 🔒 JWT | Borrow a book |
| `GET` | `/borrows` | 🔒 JWT | Borrows of the logged in user |
| `DELETE` | `/borrows/:id` | 🔒 JWT | Return a book |

`GET /` returns a short "server is running" message and is used only as a health check.

## 🔑 How Authentication Works

1. The user logs in on the BookNook client, which uses BetterAuth.
2. The client asks BetterAuth for a signed **JWT** and sends it in the `Authorization: Bearer <token>` header.
3. The server's `verifyToken` middleware checks the signature with `jose`, using the public keys at `AUTH_BASE_URL/api/auth/jwks`.
4. If the token is valid, the user's **name and email come from the token**, never from the request body, so nobody can pretend to be another user.

## 📏 Business Rules

| Rule | How it works |
|---|---|
| 📦 Copies | Borrowing uses `$inc: -1` and returning uses `$inc: +1` |
| 🚫 Never below zero | The borrow update only runs when `availableCopies > 0` |
| 🔁 No double borrow | The same user cannot borrow the same book twice at the same time |
| 📅 Return date | 7 days after the borrow date |
| 👑 Ownership | Only the person who added a book can update or delete it |

## 🧪 Example Requests

```bash
# public: the 3 newest books
curl "https://booknook-server-one.vercel.app/books?limit=3"

# public: one book
curl "https://booknook-server-one.vercel.app/books/BOOK_ID"

# protected: borrow a book (needs a valid JWT)
curl -X POST "https://booknook-server-one.vercel.app/borrows" \
  -H "Authorization: Bearer YOUR_JWT" \
  -H "Content-Type: application/json" \
  -d '{"bookId":"BOOK_ID"}'
```

Without a token, protected routes answer `401`.

## 🚦 Status Codes

| Code | Meaning |
|---|---|
| `200` | Success |
| `400` | Invalid id, already borrowed, or no copies available |
| `401` | Missing or invalid token |
| `403` | You can only edit or delete your own books |
| `404` | Book or borrow not found |
| `500` | Server error |

## 💾 Data

📖 **books**

```json
{
  "title": "", "author": "", "category": "", "image": "", "description": "",
  "totalCopies": 3, "availableCopies": 3,
  "addedByName": "", "addedByEmail": "", "createdAt": "date"
}
```

🤝 **borrows**

```json
{
  "bookId": "", "bookTitle": "", "bookImage": "",
  "userName": "", "userEmail": "",
  "borrowDate": "date", "returnDate": "date"
}
```

## 🧰 Tech Stack

| Area | Tools |
|---|---|
| 🔧 **Server** | Express.js, CORS, dotenv |
| 💾 **Database** | MongoDB (official driver) |
| 🔒 **Security** | JWT verification with `jose` and the client's public keys |
| ☁ **Hosting** | Vercel |

## 🔧 Environment Variables

Create a `.env` file. Never commit it.

| Variable | What it is for |
|---|---|
| `MONGODB_URI` | MongoDB connection string |
| `PORT` | Local port, for example `5000` |
| `AUTH_BASE_URL` | Address of the BookNook client, used to find the keys that verify tokens |

## 🚀 Run Locally

```bash
git clone https://github.com/mdimranuddin/booknook-server.git
cd booknook-server
npm install
npm run dev
```

The API runs at `http://localhost:5000`.

## ☁ Deploy

The project is deployed on Vercel. `vercel.json` sends every request to `index.js`. Add `MONGODB_URI` and `AUTH_BASE_URL` in the Vercel project settings, then redeploy.

## 📁 Project Structure

```text
index.js       all routes, the JWT check and the database connection
seed.js        fills the library with real books and covers
vercel.json    Vercel deployment config
```

> ⚠ `node seed.js` **deletes all books and borrows** before adding the sample books. Run it only on a fresh or test database.

## 👤 Author

**Mohammad Imran Uddin**

🐙 [GitHub](https://github.com/mdimranuddin) · 💼 [LinkedIn](https://www.linkedin.com/in/mohammadimranuddin) · 🌐 [Portfolio](https://mdimranuddin.vercel.app)

