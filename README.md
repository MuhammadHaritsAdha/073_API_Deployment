## Dokumentasi & Pengujian Endpoint (Postman)

### 1. Register User
Mendaftarkan akun baru ke dalam sistem.

- **Endpoint:** `POST https://073-api-deployment.vercel.app/api/register`
- **Request Body (`application/json`):**


- **Screenshot Pengujian:**

<img width="723" height="646" alt="image" src="https://github.com/user-attachments/assets/208b2b20-e723-4c39-8fce-f82d66a41e3e" />

---

### 2. Login User
Autentikasi akun untuk mendapatkan token akses JWT.

- **Endpoint:** `POST https://073-api-deployment.vercel.app/api/login`
- **Request Body (`application/json`):**

- **Screenshot Pengujian:**

<img width="715" height="646" alt="image" src="https://github.com/user-attachments/assets/ef535965-26ed-4027-b477-713cec149028" />

---

### 3. Tambah Data Komik (Create)
Menambahkan data komik baru (memerlukan Bearer Token).

- **Endpoint:** `POST https://073-api-deployment.vercel.app/api/komik`
- **Headers:** `Authorization: Bearer <token>`
- **Request Body (`application/json`):**

- **Screenshot Pengujian:**

<img width="712" height="649" alt="image" src="https://github.com/user-attachments/assets/8e2380c4-1998-4c04-aa30-c4cfcbb4c127" />

---

### 4. Ubah Data Komik (Update)
Memperbarui data komik berdasarkan ID (memerlukan Bearer Token).

- **Endpoint:** `PUT https://073-api-deployment.vercel.app/api/komik/1`
- **Headers:** `Authorization: Bearer <token>`
- **Request Body (`application/json`):**

- **Screenshot Pengujian:**

<img width="717" height="645" alt="image" src="https://github.com/user-attachments/assets/627f165d-aa5a-4a03-96aa-c139d4dd7b20" />

---

### 5. Hapus Data Komik (Delete)
Menghapus data komik berdasarkan ID (memerlukan Bearer Token).

- **Endpoint:** `DELETE https://073-api-deployment.vercel.app/api/komik/1`
- **Headers:** `Authorization: Bearer <token>`
- **Response (`200 OK`):**


- **Screenshot Pengujian:**

<img width="709" height="645" alt="image" src="https://github.com/user-attachments/assets/c4648271-987c-490b-8b61-ec2a97435928" />

---
