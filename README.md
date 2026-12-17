# Review Paper & Repo: EduChat (AI untuk Smart Education)

## 1. Deskripsi Permasalahan
Penerapan *Large Language Models* (LLM) umum seperti ChatGPT dalam konteks *smart education* (pendidikan cerdas) masih menghadapi dua tantangan utama:
1. **Kesenjangan dengan pakar dan konteks pendidikan:** LLM umum dilatih pada data internet secara luas sehingga kurang selaras dengan kebutuhan spesifik pendidikan, seperti penilaian esai yang mendetail, metode pengajaran *Socratic* (membimbing siswa berpikir kritis), dan dukungan emosional/psikologis siswa.
2. **Pengetahuan yang tidak mutakhir dan risiko halusinasi:** Mekanisme pelatihan statis membuat LLM sulit menyerap pengetahuan atau kurikulum terbaru secara langsung, serta rentan menghasilkan jawaban yang meyakinkan tetapi tidak akurat (halusinasi).

## 2. Ringkasan Metode ML/DL
Sistem **EduChat** menggunakan pendekatan **Deep Learning berbasis Large Language Model (LLM)** yang dikombinasikan dengan **Retrieval-Augmented Generation (RAG)**:
- **Domain-Specific Pre-training & Fine-tuning:** Model bahasa besar dilatih lanjutan menggunakan korpus teks pendidikan (seperti buku psikologi, literatur pendidikan, dll.) serta diselaraskan (*supervised fine-tuning*) menggunakan data instruksi khusus pendidikan hasil kurasi guru dan pakar psikologi.
- **Retrieval-Augmented Generation (RAG):** Menghubungkan model dengan mesin pencari eksternal secara *real-time* agar model dapat mengambil referensi terbaru, menilai relevansi sumber, dan menekan risiko halusinasi.
- **System Prompts & Tool Control:** Menggunakan instruksi sistem terstruktur untuk mengaktifkan empat fungsi utama: *Retrieval-Augmented Open QA*, penilaian esai mendetail (*fine-grained essay assessment*), pengajaran *Socratic* (*Socratic teaching*), dan dukungan emosional berbasis teori psikologi (REBT & teori ABC).

## 3. Alur Proses (Pra-pemrosesan → Pemodelan → Evaluasi)
1. **Pra-pemrosesan Data:**
   - Mengumpulkan buku/materi pendidikan, ~4 juta instruksi umum (untuk *pre-training*), dan ~500 ribu instruksi khusus pendidikan (untuk *fine-tuning*).
   - Melakukan pembersihan data (*data cleaning*), pemformatan dialog/instruksi sesuai skenario tugas (QA, esai, Socratic, konseling), dan tokenisasi teks.
2. **Pemodelan:**
   - Melakukan *pre-training* dasar pada domain pendidikan untuk membangun pemahaman konteks kependidikan.
   - Melakukan *fine-tuning* berbasis instruksi untuk menyelaraskan respons model dengan standar pedagogi dan psikologi.
   - Mengintegrasikan modul *retrieval* (RAG): `Input Pengguna → Pencarian Sumber Eksternal → Penyaringan Relevansi → Generasi Jawaban oleh LLM`.
3. **Evaluasi:**
   - Menguji kualitas jawaban model pada tugas *open-domain QA*, ketepatan umpan balik esai, serta kesesuaian dialog *Socratic* dan dukungan emosional dibandingkan dengan LLM umum.

## 4. Kelebihan dan Keterbatasan
**Kelebihan:**
- **Selaras dengan pedagogi dan psikologi:** Mendorong kemampuan berpikir kritis siswa melalui metode *Socratic* dan memberi dukungan emosional berbasis teori psikologi.
- **Mengurangi halusinasi:** Mekanisme RAG memungkinkan akses ke informasi terbaru sehingga akurasi jawaban lebih terjaga.
- **Open-source lengkap:** Kode, bobot model, dan panduan implementasi tersedia secara terbuka di GitHub sehingga mendukung reproduksibilitas dan pengembangan lanjutan.
- **Multifungsi:** Mendukung kebutuhan siswa, guru, dan orang tua dalam satu kerangka sistem.

**Keterbatasan:**
- **Kebutuhan komputasi tinggi:** Menjalankan atau melatih ulang LLM skala besar membutuhkan GPU dengan VRAM besar dan biaya komputasi yang tidak ringan dibandingkan metode ML klasik.
- **Keterbatasan bahasa:** Fokus korpus utama masih pada bahasa Mandarin dan Inggris. Berdasarkan uji coba langsung, meskipun mampu merespons bahasa Indonesia, gaya bahasanya terkadang masih terasa kaku.
- **Sifat *black box* & ketergantungan *retrieval*:** Seperti model *deep learning* skala besar pada umumnya, interpretabilitas internal model rendah dan kualitas jawaban sangat bergantung pada akurasi sumber eksternal yang diambil.

## 5. Insight yang Diperoleh
- Dalam membangun AI untuk *smart education*, **akurasi bahasa saja tidak cukup**; sistem harus dirancang mengikuti prinsip pedagogi (misalnya membimbing lewat pertanyaan bertahap).
- Dibandingkan pendekatan ML klasik yang lebih ringan, pendekatan *deep learning* (LLM + RAG) unggul dalam memahami konteks bahasa yang kompleks dan fleksibel, tetapi menuntut kompromi (*trade-off*) berupa kebutuhan komputasi GPU yang tinggi.
- Penambahan mekanisme *retrieval* (RAG) menjadi strategi praktis untuk menjaga relevansi informasi tanpa harus terus-menerus melatih ulang model dari nol.

## 6. Uji Coba di Google Colab

### A. Uji Coba Menggunakan Prompt Bahasa Mandarin (Default Repo)
![Screenshot Uji Coba Bahasa Mandarin](Screenshot%202026-12-17%20203635.png)

> **Terjemahan Jawaban EduChat:** *"Maaf, saya tidak dapat merekomendasikan buku secara langsung. Jika Anda ingin mengetahui informasi terkait psikologi, saya dapat memberikan beberapa sumber buku terkait seperti **Psychology and Life** (*《心理学与生活》*), **Introduction to Psychology** (*《心理学导论》*), dan lainnya. Jika Anda membutuhkan panduan lebih rinci, beri tahu saya konten atau topik spesifik yang ingin Anda ketahui."*

### B. Uji Coba Menggunakan Prompt Bahasa Indonesia
![Screenshot Uji Coba Bahasa Indonesia](Screenshot%202026-12-17%20204416.png)

Model berhasil memahami pertanyaan dalam bahasa Indonesia dan memberikan 7 rekomendasi buku terkait psikologi dan pengembangan diri (*The Power of Habit*, *How to Change*, *The 7 Habits of Highly Effective People*, dll.).

### Langkah yang Dicoba di Google Colab
1. Mengaktifkan GPU T4 (*Runtime → Change runtime type → T4 GPU*).
2. Mengkloning repositori acuan: `git clone https://github.com/icalk-nlp/EduChat.git`
3. Menginstal library (`transformers`, `accelerate`, `huggingface_hub`).
4. Mengunduh model ringan `ecnu-icalk/educhat-sft-002-1.8b-qwen1.5` serta file tokenizer yang kurang (`merges.txt` dan `tokenizer.json` dari `Qwen/Qwen1.5-1.8B-Chat`).
5. Menjalankan *inference* dengan *system prompt* dalam bahasa Mandarin dan bahasa Indonesia, lalu merapikan tampilan output menggunakan `textwrap.fill()`.

### Catatan Error & Troubleshooting
- **Kendala 1 (Versi Library):** Notebook asli mengunci versi lama (`tokenizers==0.19.1`, `sentencepiece==0.2.0`, `tiktoken==0.7.0`) yang gagal di-*build* di Python versi terbaru Colab. **Solusi:** Instalasi `transformers`, `accelerate`, dan `huggingface_hub` terbaru tanpa mengunci versi lama.
- **Kendala 2 (File Tokenizer):** Muncul `ValueError: vocab and merges must be both be from memory or both filenames`. **Solusi:** Mengunduh manual `merges.txt` dan `tokenizer.json` dari repositori `Qwen/Qwen1.5-1.8B-Chat`.

**Hasil Akhir:**
Model `EduChat 1.8B Qwen1.5` berhasil dimuat ke GPU T4 (291/291 *weights* termuat) dan menghasilkan respons yang sesuai konteks baik dalam bahasa Mandarin maupun bahasa Indonesia.

## 7. Sumber
- **Judul Paper:** *EduChat: A Large-Scale Language Model-based Chatbot System for Intelligent Education* (Yuhao Dan, Zhikai Lei, Yiyang Gu, Yong Li, Jianghao Yin, dkk., 2023)
- **Link Paper (arXiv):** https://arxiv.org/abs/2308.02773
- **Link Repositori GitHub Acuan:** https://github.com/icalk-nlp/EduChat

- **Link colab saya coba ini :** https://colab.research.google.com/drive/1PyCj2nM8MAsQwp2A3CoAYRYnbYeMfpWg?usp=sharing
