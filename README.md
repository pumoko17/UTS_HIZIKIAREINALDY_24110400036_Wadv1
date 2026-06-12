# Personal Finance API

Ujian Tengah Semester (UTS)
Web Advanced Development · Personal Finance API

REST API untuk aplikasi personal finance sederhana. Pengguna bisa punya beberapa wallet (dompet/rekening), dan tiap wallet bisa memiliki banyak transaksi.

## Setup Instructions

### Prerequisites
- Node.js (v14 or higher)
- npm

### Installation

1. Install dependencies:
```bash
npm install
```

2. Initialize Prisma and create database:
```bash
npx prisma migrate dev --name init
```

3. Seed the database with initial data:
```bash
npx prisma db seed
```

### Running the Server

Start the server:
```bash
npm start
```

The server will run on port 3000 by default.

## API Endpoints

### Wallet Endpoints

#### GET /wallets
Kembalikan semua wallet, diurutkan dari yang paling baru dibuat.

**Response 200:**
```json
[
  { "id": 2, "name": "Cash", "currency": "IDR", "createdAt": "..." },
  { "id": 1, "name": "BCA Tabungan", "currency": "IDR", "createdAt": "..." }
]
```

#### POST /wallets
Buat wallet baru. Field name wajib ada. currency opsional, default "IDR".

**Request body:**
```json
{ "name": "GoPay", "currency": "IDR" }
```

**Response 201:**
```json
{ "id": 3, "name": "GoPay", "currency": "IDR", "createdAt": "..." }
```

**Response 400:**
```json
{ "error": "name wajib diisi" }
```

#### DELETE /wallets/:id
Hapus wallet beserta seluruh transaksinya.

**Response 204:** (no body)

**Response 404:**
```json
{ "error": "Wallet tidak ditemukan" }
```

### Transaction Endpoints

#### GET /wallets/:id/transactions
Kembalikan semua transaksi milik wallet tertentu, diurutkan dari tanggal transaksi terbaru.

**Response 200:**
```json
[
  { "id": 5, "amount": 500000, "type": "income", "category": "freelance", "note": null, "date": "2025-01-15T00:00:00.000Z", "walletId": 1 }
]
```

**Response 404:**
```json
{ "error": "Wallet tidak ditemukan" }
```

#### POST /wallets/:id/transactions
Tambahkan transaksi baru ke wallet.

**Request body:**
```json
{
  "amount": 75000,
  "type": "expense",
  "category": "food",
  "date": "2025-01-20",
  "note": "Makan siang"
}
```

**Response 201:**
```json
{ "id": 8, "amount": 75000, "type": "expense", ... }
```

**Response 400:**
```json
{ "error": "amount, type, category, dan date wajib diisi" }
```

#### DELETE /transactions/:id
Hapus satu transaksi berdasarkan id.

**Response 200 (Bonus):**
```json
{ "deleted": { "id": 2, "amount": 45000, ..., "wallet": { "name": "BCA Tabungan" } } }
```

**Response 404:**
```json
{ "error": "Transaksi tidak ditemukan" }
```

### Balance & Summary Endpoints

#### GET /wallets/:id/balance
Hitung dan kembalikan saldo wallet berdasarkan seluruh transaksinya.

**Response 200:**
```json
{
  "walletId": 1,
  "walletName": "BCA Tabungan",
  "totalIncome": 5500000,
  "totalExpense": 150000,
  "balance": 5350000
}
```

**Response 404:**
```json
{ "error": "Wallet tidak ditemukan" }
```

#### GET /wallets/:id/summary
Kembalikan ringkasan per kategori transaksi untuk sebuah wallet.

**Response 200:**
```json
{
  "walletId": 1,
  "walletName": "BCA Tabungan",
  "summary": [
    {
      "category": "food",
      "count": 2,
      "totalAmount": 125000,
      "avgAmount": 62500.00,
      "types": { "income": 0, "expense": 2 }
    }
  ]
}
```

**Response 404:**
```json
{ "error": "Wallet tidak ditemukan" }
```

## Database Schema

### Wallet
- id: Int (Primary key, auto-increment)
- name: String
- currency: String (default "IDR")
- createdAt: DateTime

### Transaction
- id: Int (Primary key, auto-increment)
- amount: Float (selalu positif)
- type: String ("income" atau "expense")
- category: String
- note: String? (opsional)
- date: DateTime
- walletId: Int (Foreign key ke Wallet.id)
- createdAt: DateTime
