# AI Plant Disease Detection App

Aplikasi deteksi penyakit tanaman berbasis AI yang menggunakan React untuk frontend dan FastAPI untuk backend. Aplikasi ini menggunakan model MobileNetV3-Small untuk klasifikasi kesehatan daun, U2NetP untuk penghapusan latar belakang, dan model validator untuk memastikan gambar yang diunggah adalah daun.

## Persyaratan Sistem

- Node.js (v18 ke atas)
- Python (v3.9 ke atas)
- npm atau pnpm

## Library yang Harus Didownload

### Backend (Python)
Instal dependensi Python berikut:
- fastapi
- uvicorn[standard]
- python-multipart
- pillow
- numpy
- onnxruntime

Cara cepat instalasi:
```bash
pip install -r backend/requirements.txt
```

### Frontend (Node.js)
Instal dependensi Node.js dengan menjalankan:
```bash
npm install
```

## Tata Cara Running Program

### 1. Menjalankan Backend
1. Buka terminal baru.
2. Masuk ke direktori backend:
   ```bash
   cd backend
   ```
3. Jalankan server FastAPI:
   ```bash
   python -m uvicorn main:app --reload --host 0.0.0.0 --port 8000
   ```
   Atau jika Anda di Windows, Anda bisa langsung menjalankan file `start.bat` di dalam folder `backend`.

### 2. Menjalankan Frontend
1. Buka terminal baru lagi.
2. Pastikan Anda berada di direktori root proyek.
3. Jalankan server development Vite:
   ```bash
   npm run dev
   ```
4. Buka browser dan akses alamat yang tertera di terminal (biasanya http://localhost:5173).

## Fitur Utama
- **Validasi Daun**: Memastikan gambar yang diunggah benar-benar merupakan daun.
- **Pembersihan Latar Belakang (U2NetP)**: Menghapus background secara otomatis untuk akurasi deteksi yang lebih baik.
- **Klasifikasi Penyakit (MobileNetV3)**: Menganalisis bagian-bagian daun secara mendetail untuk mendeteksi tanda-tanda penyakit.
