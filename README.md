# Coding Vibe Backend

Backend API berbasis NestJS dengan PostgreSQL, Prisma, dan Argon2.

## Requirement

- Node.js
- npm
- PostgreSQL lokal atau database PostgreSQL yang bisa diakses

## Setup

```bash
npm install
cp prisma/.env.example prisma/.env
npm run prisma:generate
```

Isi `DATABASE_URL` di `prisma/.env` sesuai database PostgreSQL yang digunakan.

## Menjalankan Aplikasi

```bash
npm run start:dev
```

## Prisma

Generate Prisma Client:

```bash
npm run prisma:generate
```

Menjalankan migration saat schema sudah dibuat:

```bash
npm run prisma:migrate
```

## Testing

```bash
npm run test
```

## Catatan Scope

Project ini baru menyiapkan fondasi backend. Fitur autentikasi seperti register, login, role, dan authorization belum dibuat karena belum masuk scope issue awal.
