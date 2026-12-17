# Review Paper dan GitHub: Chatbot Cerdas untuk Pendidikan (EduChat)

**Nama:** Ahmad Qusyairi  
**NPM:** 1052600060  
**Mata kuliah:** Implementasi AI – Pertemuan 11

---

## 1. Permasalahan

Model bahasa besar (*Large Language Models* / LLM) umum seperti ChatGPT sering kali belum optimal saat diterapkan secara langsung untuk kebutuhan *smart education* (pendidikan cerdas). Ada dua kendala utama yang dihadapi:
1. **Kesenjangan dengan pakar pendidikan:** LLM umum dilatih pada korpus internet secara luas sehingga kurang selaras dengan kebutuhan spesifik pendidikan, seperti penilaian esai mendalam, metode pengajaran *Socratic* (membimbing siswa berpikir kritis), dan dukungan emosional/psikologis siswa.
2. **Pengetahuan tidak mutakhir & risiko halusinasi:** Mekanisme pelatihan statis membuat LLM sulit langsung menyerap informasi atau kebijakan pendidikan terbaru serta rentan menghasilkan jawaban yang kurang akurat.

**Jenis data:** teks

## 2. Referensi

| | |
|---|---|
| **Judul paper** | EduChat: A Large-Scale Language Model-based Chatbot System for Intelligent Education |
| **Penulis & tahun** | Yuhao Dan, Zhikai Lei, Yiyang Gu, Yong Li, Jianghao Yin, dkk. (2023) |
| **Jurnal / konferensi** | arXiv preprint (arXiv:2308.02773) |
| **DOI / link paper** | https://arxiv.org/abs/2308.02773 |
| **Repositori GitHub** | https://github.com/icalk-nlp/EduChat |

## 3. Metode

Paper ini memakai **Deep Learning**, yaitu **Large Language Model (LLM)** yang dikombinasikan dengan **Retrieval-Augmented Generation (RAG)**. Pendekatan ini dipilih karena mampu memahami konteks bahasa dan dialog pendidikan yang kompleks secara fleksibel, sekaligus menghubungkan model dengan pencarian informasi eksternal secara *real-time* untuk menekan risiko halusinasi dibandingkan metode Machine Learning klasik.

## 4. Alur Proses

1. **Data:** mengumpulkan buku/materi pendidikan (psikologi, literatur pendidikan, dll.), sekitar 4 juta instruksi umum untuk *pre-training*, dan sekitar 500 ribu instruksi khusus pendidikan hasil kurasi guru serta pakar psikologi untuk *fine-tuning*.
2. **Pra-pemrosesan:** pembersihan data (*cleaning*), pemformatan dialog/instruksi sesuai skenario tugas (QA terbuka, penilaian esai, pengajaran *Socratic*, dan dukungan emosional), serta tokenisasi teks.
3. **Pemodelan:** melakukan *pre-training* domain pendidikan → *fine-tuning* berbasis instruksi untuk menyelaraskan fungsi pedagogi & psikologi → integrasi modul *retrieval* (RAG) dan *system prompts*.
4. **Evaluasi:** menguji performa model pada tugas tanya jawab terbuka (*open-domain QA*), kualitas umpan balik esai, serta kesesuaian dialog *Socratic* dan dukungan emosional dibandingkan LLM umum.

## 5. Kelebihan

- Selaras dengan prinsip pedagogi dan psikologi pendidikan (menggunakan metode *Socratic* serta teori psikologi REBT/ABC untuk dukungan emosional).
- Mengintegrasikan teknologi *retrieval-augmented* (RAG) sehingga dapat mengakses informasi terbaru dan mengurangi halusinasi.
- Bersifat *open-source* lengkap (kode, panduan, dan bobot model tersedia di GitHub dan Hugging Face) sehingga mudah dipelajari dan diuji ulang.
- Multifungsi untuk melayani kebutuhan siswa, guru, dan orang tua dalam satu sistem.

## 6. Keterbatasan

- Kebutuhan komputasi tinggi: melatih dan menjalankan LLM skala besar memerlukan GPU dengan VRAM besar.
- Korpus pelatihan utamanya berfokus pada bahasa Mandarin dan Inggris. Berdasarkan uji coba langsung, model mampu merespons bahasa Indonesia, tetapi gaya bahasanya terkadang masih terasa kaku.
- Sebagai model *deep learning* skala besar, interpretabilitas internalnya rendah (*black box*) dan kualitas jawaban RAG bergantung pada akurasi sumber eksternal yang diambil.

## 7. Insight

Dalam membangun solusi AI untuk *smart education*, kecerdasan bahasa saja tidak cukup. Model perlu dirancang agar selaras dengan metode pedagogi (misalnya membimbing siswa berpikir kritis lewat pertanyaan bertahap, bukan sekadar memberi kunci jawaban) dan dilengkapi mekanisme *retrieval* (RAG) agar informasi tetap relevan tanpa harus melatih ulang model dari nol.

## 8. Uji Coba di Google Colab

### A. Percobaan Langsung Menggunakan Notebook Bawaan (Error)
Saat mencoba menjalankan langsung notebook bawaan repositori (`TryEduchat-qwen.ipynb`) di Google Colab, proses pemuatan model gagal dan memunculkan pesan error `ValueError` karena file `config.json` / `model_type` tidak dikenali:

![Screenshot Error Notebook Bawaan di Google Colab](Screenshot%202026-12-17%20215210.png)

> **Pesan error:** `ValueError: Unrecognized model in /content/sample_data/educhat-sft-1.8b-qwen1.5. Should have a 'model_type' key in its config.json.`  
> **Analisis & Tanggapan:** Error ini terjadi karena dependensi versi lama di notebook bawaan gagal terpasang di Python versi terbaru Colab serta proses unduh file model melalui CLI tidak lengkap. Oleh karena itu, saya **membuat notebook Google Colab sendiri** untuk memperbaiki alur instalasi, mengunduh ulang model secara penuh menggunakan `huggingface_hub.snapshot_download()`, serta melengkapi file tokenizer yang kurang (`merges.txt` dan `tokenizer.json` dari `Qwen/Qwen1.5-1.8B-Chat`).

### B. Hasil Perbaikan di Notebook Colab Sendiri (Berhasil)
**Model yang digunakan:** `ecnu-icalk/educhat-sft-002-1.8b-qwen1.5` di GPU T4 Google Colab.

#### 1. Uji Coba Prompt Bahasa Mandarin (Default Repo)
![Screenshot Uji Coba Bahasa Mandarin](Screenshot%202026-12-17%20203635.png)

> **Terjemahan Jawaban EduChat:** *"Maaf, saya tidak dapat merekomendasikan buku secara langsung. Jika Anda ingin mengetahui informasi terkait psikologi, saya dapat memberikan beberapa sumber buku terkait seperti **Psychology and Life** (*《心理学与生活》*), **Introduction to Psychology** (*《心理学导论》*), dan lainnya. Jika Anda membutuhkan panduan lebih rinci, beri tahu saya konten atau topik spesifik yang ingin Anda ketahui."*

#### 2. Uji Coba Prompt Bahasa Indonesia
![Screenshot Uji Coba Bahasa Indonesia](Screenshot%202026-12-17%20204416.png)

Model berhasil memahami pertanyaan dalam bahasa Indonesia dan memberikan 7 rekomendasi buku terkait psikologi dan pengembangan diri (*The Power of Habit*, *How to Change*, *The 7 Habits of Highly Effective People*, *Daring Greatly*, *The Lean Startup*, *Influence*, dan *The Art of Possibility*).

### Ringkasan Troubleshooting
1. **Error versi library lama:** Instalasi dari notebook asli (`tokenizers==0.19.1`, `sentencepiece==0.2.0`, `tiktoken==0.7.0`) gagal di-*build* di Python versi terbaru Colab (`ERROR: Failed building wheel`).  
   **Solusi:** Menginstal versi terbaru tanpa mengunci versi lama (`!pip install -q --upgrade transformers accelerate huggingface_hub`).
2. **Error `config.json` / `model_type` tidak dikenali:** Muncul saat memuat model dari notebook bawaan.  
   **Solusi:** Membuat notebook Colab sendiri dan mengunduh ulang seluruh bobot model beserta `config.json` menggunakan `snapshot_download()`.
3. **Error file tokenizer kurang:** Muncul `ValueError: vocab and merges must be both be from memory or both filenames`.  
   **Solusi:** Mengunduh file `merges.txt` dan `tokenizer.json` langsung dari repositori `Qwen/Qwen1.5-1.8B-Chat`.
4. **Hasil akhir:** Model berhasil dimuat penuh ke GPU T4 (291/291 *weights* termuat) dan output dirapikan menggunakan `textwrap.fill()` agar teks tidak terpotong ke kanan.


## 9. Sumber

1. Dan, Y., Lei, Z., Gu, Y., Li, Y., Yin, J., dkk. (2023). EduChat: A Large-Scale Language Model-based Chatbot System for Intelligent Education. *arXiv preprint arXiv:2308.02773*. https://arxiv.org/abs/2308.02773
2. Repositori GitHub EduChat: https://github.com/icalk-nlp/EduChat

## 10. Catatan:
**Link colab saya coba ini :** https://colab.research.google.com/drive/1PyCj2nM8MAsQwp2A3CoAYRYnbYeMfpWg?usp=sharing
