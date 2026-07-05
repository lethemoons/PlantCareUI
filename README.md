# PlantCare — AI Plant Leaf Health Detection App

PlantCare adalah aplikasi web untuk mendeteksi kondisi kesehatan daun tanaman (**healthy** / **unhealthy**) menggunakan pendekatan deep learning berbasis patch. Pengguna cukup mengunggah foto daun, dan sistem akan menganalisis kondisi kesehatannya secara otomatis, lengkap dengan visualisasi area sehat/tidak sehat per bagian daun serta tingkat keparahannya (severity).

Proyek ini terdiri atas dua bagian utama:
- **Frontend** — React + TypeScript (Vite), menampilkan antarmuka unggah gambar, hasil deteksi, riwayat scan, dan pustaka informasi tanaman.
- **Backend** — FastAPI (Python) yang menjalankan pipeline inferensi model deep learning secara end-to-end.

## Cara Kerja Pipeline Deteksi

Setiap gambar yang diunggah pengguna diproses melalui tiga tahap berurutan di backend:

1. **Leaf Validation (Gate Check)** — Gambar terlebih dahulu diverifikasi menggunakan model MobileNetV2 untuk memastikan gambar tersebut benar-benar berisi daun tanaman. Jika bukan daun (misalnya foto KTP, selfie, makanan, dll.), proses dihentikan di sini agar tidak membuang komputasi ke tahap berikutnya.
2. **Background Removal** — Jika gambar dinyatakan valid sebagai daun, latar belakang gambar dihapus menggunakan model segmentasi U²-Net (versi ringan/`u2netp`), sehingga hanya objek daun yang tersisa (dengan alpha channel transparan pada bagian background).
3. **Patch-Based Classification** — Gambar daun (tanpa background) dibagi menjadi grid 8×8 (64 patch berukuran 32×32 piksel), setiap patch diklasifikasikan sebagai *healthy* atau *unhealthy* menggunakan model MobileNetV3-Small, kemudian hasilnya diagregasi menjadi persentase area sehat/tidak sehat dan tingkat keparahan (None/Low/Medium/High/Critical).

Ketiga model (leaf validator, background remover, patch classifier) berjalan sebagai ONNX Runtime session di backend, dan dimuat satu kali saat server startup (bukan per-request) agar inferensi lebih cepat.

## Struktur Repository

```
PlantCareUI/
├── src/app/                   # Kode frontend (React + TypeScript)
│   ├── pages/                  # Landing, Detection, Dashboard, History, PlantLibrary, PlantInfo, dll.
│   ├── components/              # Komponen UI (termasuk komponen hasil deteksi)
│   ├── services/                # Pemanggilan API ke backend (detectionApi.ts)
│   ├── config/api.ts             # Konfigurasi base URL backend
│   └── types/                    # Tipe TypeScript untuk hasil deteksi
├── backend/                    # Backend FastAPI
│   ├── main.py                  # Entry point FastAPI + lifecycle model loading
│   ├── routers/predict.py        # Endpoint /api/predict, /api/validate-leaf, /api/remove-background, /api/health
│   ├── schemas.py                 # Skema request/response (Pydantic)
│   └── models/                     # Wrapper inferensi ONNX (leaf_validator, background_remover, patch_classifier)
│       └── weights/                  # Bobot model (.onnx)
├── mobilenetv3_small/           # Model klasifikasi patch (checkpoint, hasil ekspor ONNX, log training)
├── Kode Training/               # Skrip training seluruh model klasifikasi (MobileNetV3-Small, EfficientNet-B0, ShuffleNetV2, SqueezeNet1.1, Small Inception)
├── train_leaf_gate.py           # Skrip training model leaf-gate (MobileNetV2, leaf vs not-leaf)
├── api/index.py                 # Entry point serverless untuk deployment di Vercel
└── vercel.json                  # Konfigurasi deployment Vercel
```

## Cara Menjalankan

### 1. Frontend

Prasyarat: Node.js dan `npm` (atau `pnpm`, karena repo ini menyediakan `pnpm-workspace.yaml`).

```bash
npm i
npm run dev
```

Secara default, frontend akan berjalan di `http://localhost:5173` dan memanggil backend di `http://localhost:8000` (dapat diubah lewat variabel environment, lihat bagian Konfigurasi di bawah).

Untuk build produksi:

```bash
npm run build
```

### 2. Backend

Prasyarat: Python 3.11 (sesuai versi yang tercatat di file cache repo).

```bash
cd backend
pip install -r requirements.txt
python -m uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

Backend akan berjalan di `http://localhost:8000`. Dokumentasi API otomatis (Swagger UI) tersedia di `http://localhost:8000/docs`.

Di Windows, kamu juga bisa langsung menjalankan:

```bash
backend/start.bat
```

## Konfigurasi

Frontend membaca base URL backend dari environment variable `VITE_API_URL`. Salin `.env.example` menjadi `.env` lalu sesuaikan jika backend tidak dijalankan di `localhost:8000`:

```bash
cp .env.example .env
```

```
VITE_API_URL=http://localhost:8000
```

## Endpoint API Utama

| Method | Endpoint | Deskripsi |
|---|---|---|
| `POST` | `/api/predict` | Pipeline lengkap: validasi daun → hapus background → klasifikasi patch → ringkasan hasil deteksi |
| `POST` | `/api/validate-leaf` | Hanya menjalankan tahap validasi apakah gambar berisi daun atau tidak |
| `POST` | `/api/remove-background` | Hanya menjalankan tahap penghapusan background, mengembalikan gambar PNG dengan alpha channel |
| `GET` | `/api/health` | Memeriksa status server dan apakah seluruh model berhasil dimuat |

Contoh pemanggilan `/api/predict`:

```bash
curl -X POST "http://localhost:8000/api/predict" \
  -F "file=@daun_tomat.jpg" \
  -F "plant_name=Tomato"
```

Respons akan berisi status `is_leaf`, persentase area sehat/tidak sehat (`healthy_percentage`, `unhealthy_percentage`), tingkat keparahan (`severity`), rincian status tiap patch (`patches`), serta gambar hasil penghapusan background dalam format base64 (`processed_image_base64`).

## Halaman/Fitur Frontend

- **Landing** — Halaman pengantar aplikasi.
- **Detection** — Halaman utama untuk mengunggah foto daun dan melihat hasil deteksi kesehatan.
- **Dashboard** — Ringkasan aktivitas dan statistik deteksi.
- **History** — Riwayat hasil deteksi yang pernah dilakukan.
- **Plant Library** — Pustaka informasi tanaman.
- **Plant Info** — Detail informasi untuk satu jenis tanaman tertentu.
- **Login / Register / Profile / Settings** — Manajemen akun pengguna.

## Model dan Data Training

Seluruh skrip training model klasifikasi patch (MobileNetV3-Small, EfficientNet-B0, ShuffleNetV2-X1.0, SqueezeNet1.1, dan Small Inception sebagai baseline) tersedia di folder `Kode Training/`, sedangkan skrip training model leaf-gate (MobileNetV2, klasifikasi biner leaf vs not-leaf) tersedia di `train_leaf_gate.py`. Model leaf-gate dilatih menggunakan citra daun dari PlantVillage sebagai kelas positif (*leaf*) dan citra acak dari Tiny-ImageNet-200 sebagai kelas negatif (*not_leaf*).

Model yang digunakan pada backend produksi (`backend/models/`) adalah hasil ekspor ke format ONNX dari model PyTorch yang telah dilatih, agar inferensi lebih ringan dan cepat dijalankan di server tanpa GPU.

## Deployment

Repo ini sudah dikonfigurasi untuk deployment backend sebagai serverless function di **Vercel** melalui `api/index.py` dan `vercel.json`. Frontend (Vite) dapat dideploy sebagai static site pada platform yang sama atau platform hosting statis lainnya.

