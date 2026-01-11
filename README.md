# 🚀 Post-Quantum Secure Chat Application

This is a secure real-time messaging application implementing **Hybrid Encryption** (**Post-Quantum Kyber512** + **Classical AES-GCM**).  
It ensures **Forward Secrecy**, **Double Encryption**, and strong protection against **future quantum decryption attacks**.

---

## 📸 Application Screenshots

### 🔐 Authentication Pages

**Login Page**
![Login Page](public/login.jpeg)

**Register Page**
![Register Page](public/register.jpeg)

---

### 💬 Secure Chat Interface

**Alice Side**
![Chat Alice](public/chat_alice.jpeg)

**Bob Side**
![Chat Bob](public/chat_bob.jpeg)

---

## ✨ Features

- 🔐 Post-Quantum Key Exchange  
  Uses liboqs (Kyber512) compiled to WebAssembly via Emscripten.

- 🤝 Hybrid Encryption  
  AES-GCM for message encryption + Kyber512 for encapsulating session keys.

- 🔄 Forward Secrecy  
  Every message uses a fresh shared secret.

- 👁️ Double Encryption  
  Sender encrypts a separate copy so the server cannot read chat history.

- ⚡ Performance Optimized  
  WASM is initialized once (Singleton pattern) and keys remain cached in-memory.

- 🔑 Automatic Key Lifecycle  
  - Registration: Private key auto-downloads to the user's device  
  - Login: User must upload private key to decrypt chat  
  - Logout: Private key is hard-deleted from browser storage  

---

## 🛠️ Project Setup (For Evaluators)

### 1️⃣ Prerequisites
- Node.js v16+
- MongoDB (Atlas or Local)

---

### 2️⃣ Git Clone & Install

    git clone <YOUR_GITHUB_REPO_URL>
    cd <YOUR_PROJECT_FOLDER_NAME>
    npm install

---

### 3️⃣ Environment Configuration

Create a file named .env.local in the project root:

    MONGODB_URI=your_mongodb_connection_string
    NEXTAUTH_SECRET=your_random_secret_string
    NEXTAUTH_URL=http://localhost:3000

---

### 4️⃣ MongoDB Setup

MongoDB Atlas (Recommended):
1. Create a free cluster at https://www.mongodb.com/atlas
2. Create a database user
3. Whitelist IP: 0.0.0.0/0
4. Use the connection string:

    mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/pqc-chat

Local MongoDB alternative:

    mongodb://localhost:27017/pqc-chat

---

### 5️⃣ Running the Application

    npm run dev

Open in browser:

    http://localhost:3000

---

## 🔒 Post-Quantum Compilation (Reference Only)

You DO NOT need to run this command to evaluate the project.  
The generated pqc.wasm and pqc.js are already included.

    emcc pqc_wrapper.c \
      ~/liboqs/build/lib/liboqs.a \
      -I ~/liboqs/build/include \
      -o public/pqc.js \
      -O3 \
      -flto \
      -s WASM=1 \
      -s ALLOW_MEMORY_GROWTH=1 \
      -s MODULARIZE=1 \
      -s EXPORT_NAME="createPqcModule" \
      -s EXPORTED_FUNCTIONS="['_malloc', '_free']" \
      -s EXPORTED_RUNTIME_METHODS="['HEAPU8']" \
      -s NO_EXIT_RUNTIME=1 \
      -s ENVIRONMENT=web

---

## 🧪 How to Verify Security

### 1. Registration & Key Download
1. Go to Register
2. Enter username and password
3. Click Generate Keys & Download
4. A file like username_private_key.txt is downloaded
5. Click Register

---

### 2. Secure Login & Key Import
1. Go to Login
2. Enter credentials
3. Upload private key file
4. Click Login
5. Chat history decrypts correctly

---

### 3. Verify Encryption (Network Tab)
1. Open DevTools → Network → WS
2. Send a message
3. Inspect packets and observe:
   - kem (Kyber ciphertext)
   - iv (AES-GCM IV)
   - text (AES-GCM ciphertext)

---

### 4. Verify Forward Secrecy
Sending the same message twice produces different AES and Kyber ciphertexts.

---

### 5. Verify Private Key Deletion on Logout
After logout, confirm the following key is removed:

    pqc_sk_<username>

---

## 📂 Project Structure

    src/app/chat/page.js
        Main chat UI
        PQC Encapsulate/Decapsulate logic
        Key caching + double encryption

    src/app/page.js
        Login & Register pages
        Key generation and upload

    src/lib/socket-handler.cjs
        Socket.IO backend
        Message routing + DB persistence

    pqc_wrapper.c
        C interface for liboqs (Kyber512)

    public/pqc.wasm
        Post-Quantum engine (WASM)

---

## 🎉 End of README

You're ready to run, test, and evaluate the Post-Quantum Secure Chat system.
