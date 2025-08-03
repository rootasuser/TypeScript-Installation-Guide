Secure TypeScript + MySQL Backend – Full Setup Guide

✅ Overview:
This guide walks you through creating a secure and minimal backend using TypeScript and MySQL, without using a full framework like Express. Perfect for learning, prototyping, or low-level services.

🛠️ 1. Prerequisites:
* Node.js
* MySQL server installed (locally or remotely)
* Basic knowledge of TypeScript, SQL, and Node.js
2. Project Setup
 * mkdir ts-mysql-safe
 * cd ts-mysql-safe
 * npm init -y

Install required packages:
npm install mysql2 dotenv
npm install typescript ts-node-dev @types/node --save-dev

Initialize TypeScript config:
npx tsc --init


Update your tsconfig.json with:{
  "target": "ES6",
  "module": "CommonJS",
  "outDir": "./dist",
  "rootDir": "./src",
  "strict": true,
  "esModuleInterop": true
}
3. File Structure 
ts-mysql-safe/
├── src/
│   ├── db.ts
│   ├── server.ts
│   └── queries/
│       └── user.ts
├── .env
├── tsconfig.json
├── package.json


 4. Environment Variables (.env)
DB_HOST=localhost
DB_USER=youruser
DB_PASSWORD=yourpassword
DB_NAME=yourdb


⚠️ Important: Add .env to your .gitignore file.

5. Database Connection (src/db.ts)

import mysql from 'mysql2/promise';
import dotenv from 'dotenv';

dotenv.config();

export const db = mysql.createPool({
  host: process.env.DB_HOST,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME,
  connectionLimit: 10
});


6. Secure Query Example (src/queries/user.ts)

import { db } from '../db';

export async function getUserByEmail(email: string) {
  const [rows] = await db.execute(
    'SELECT id, name, email FROM users WHERE email = ?',
    [email]
  );
  return rows;
}


✅ Uses parameterized queries to prevent SQL injection.

  7. Simple CLI App (src/server.ts)

import readline from 'readline';
import { getUserByEmail } from './queries/user';

const rl = readline.createInterface({
  input: process.stdin,
  output: process.stdout
});

rl.question('Enter email to search: ', async (email) => {
  const result = await getUserByEmail(email);
  console.log(result);
  rl.close();
});


8. package.json Scripts
"scripts": {
  "dev": "ts-node-dev src/server.ts",
  "build": "tsc",
  "start": "node dist/server.js"
}


9. Security Best Practices
✅ Use .env for credentials
✅ Prevent SQL injection using ? placeholders
✅ Limit DB user permissions (never use root)
✅ Validate and sanitize all inputs
✅ Keep dependencies up to date


10. Next Steps (Recommended Enhancements)
🔐 a. Password Hashing with bcrypt
Install:

npm install bcrypt
npm install @types/bcrypt --save-dev

Usage:
import bcrypt from 'bcrypt';

const hashed = await bcrypt.hash(password, 12);
const match = await bcrypt.compare(inputPassword, hashed);


 b. Authentication with JWT
Install:
npm install jsonwebtoken
npm install @types/jsonwebtoken --save-dev


Usage:
import jwt from 'jsonwebtoken';

const token = jwt.sign({ userId: 123 }, process.env.JWT_SECRET!, { expiresIn: '1h' });
const decoded = jwt.verify(token, process.env.JWT_SECRET!);

Add JWT_SECRET to your .env.
🧼 c. Input Validation
Install:
npm install zod

Usage:
import { z } from 'zod';

const schema = z.object({
  email: z.string().email(),
  password: z.string().min(6)
});

const result = schema.safeParse(req.body);


d. REST API (Optional)
Once ready to expand from CLI to an API: Add Express.js Or transition to NestJS


11. Running the App
npm run dev

Then type an email when prompted.



