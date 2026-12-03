# Reviewed: Mesin Pencari Ulasan Film dan Series
UAS Praktikum Penelusuran Informasi, Kelompok 8

## Anggota Kelompok
| No | Nama | NIM |
|----|------|-----|
| 1 | Almira Sadida | 2408107010004 |
| 2 | Inayah Kamila Nurman | 2408107010050 |
| 3 | Iftitah Putri Syahana | 2408107010065 |
| 4 | Shara Sitta Safiruddin | 2408107010066 |

## Deskripsi Project
Sistem penelusuran informasi untuk ulasan film dan series dari lima situs ulasan.

Fitur:
- Crawling, cleaning, dan deduplikasi (URL dan kemiripan TF-IDF > 0,95)
- Custom preprocessing dengan Sastrawi
- Indexing dengan Apache Lucene (PyLucene)
- Model BM25, TF-IDF, dan baseline (BM25 + StandardAnalyzer)
- Query expansion (sinonim) dan relevance feedback Rocchio
- Evaluasi Precision@10, Recall@10, F1, dan MAP
- Antarmuka web dengan Flask

## Dependencies
- Google Colab (runtime CPU)
- JDK 21, build-essential, python3-dev
- JCC dan PyLucene 10.0.0 (dibangun dari kode sumber)
- numpy, pandas, requests, beautifulsoup4, lxml, tqdm, scikit-learn,
  Sastrawi, Flask, Werkzeug, MarkupSafe

Versi pustaka Python tercantum di `requirements.txt`.
Project ini memakai PyLucene, tidak memakai Elasticsearch.

## Instalasi PyLucene
1. Buka `reviewed.ipynb` di Google Colab.
2. Jalankan sel Bagian I secara berurutan:
   - memasang JDK 21 dan alat build
   - mengunduh kode sumber PyLucene 10.0.0
   - membangun dan memasang JCC
   - membangun dan memasang PyLucene (sekitar 10-30 menit)
3. Pastikan sel pengecekan menampilkan versi PyLucene.
4. Jalankan sel instalasi Sastrawi dan Flask, lalu sel impor library.

Opsional: file `.whl` hasil build bisa disimpan ke Google Drive
(Bagian I, 4) agar tidak perlu membangun ulang.

## Menjalankan Search Engine
1. **Bagian II (crawling):** lewati jika sudah punya `review_corpus_clean.csv`.
2. **Bagian III:** unggah `review_corpus_clean.csv`, lalu jalankan preprocessing.
3. **Bagian IV:** buat indeks dan model retrieval.
4. **Bagian V:** query expansion dan Rocchio.
5. **Bagian VI:** unggah `relevance_judgment_terisi.csv` saat diminta.
6. **Bagian VII:** jalankan semua sel, termasuk `ui_start_server(5000)`.
7. Buka tab UI yang muncul (izinkan pop-up jika diblokir).
8. Ketik query, pilih model, lalu klik tombol cari.

Pemakaian lewat kode:

    search_model("tfidf", "film horor indonesia", k=10)
    search_with_expansion("bm25", "akting aktor yang bagus", k=10)

Pilihan model: `bm25`, `tfidf`, `baseline`.

## Contoh Query dan Hasil

### Query: "film horor indonesia" (3 teratas)
| Rank | BM25 | TF-IDF | Baseline |
|---|---|---|---|
| 1 | Hello Ghost (1.7900) | Review Film The Exorcism (2024) (0.8880) | Hello Ghost (1.7980) |
| 2 | Spirit Doll (1.7853) | Review Film Bangsal Isolasi (2024) (0.7733) | Spirit Doll (1.7861) |
| 3 | Review Film The Exorcism (2024) (1.7689) | Review Film Rumah Dinas Bapak (2024) (0.7478) | Review Film The Exorcism (2024) (1.7703) |

### Query Expansion
| Query awal | Setelah preprocessing dan expansion |
|---|---|
| review film horor yang menakutkan | review film horor takut movie horror seram |

### Rocchio (BM25, α=1.0, β=0.75, γ=0.15)
Query: "review film horor yang menegangkan". Hasil teratas setelah feedback:
1. Review Film Jurnal Risa by Risa Saraswati (2024) (2.5533)
2. Review Film Alien: Romulus (2024) (2.0908)
3. Labinak: Mereka Ada di Sini | REVIEW (1.8344)

## Hasil Evaluasi (rata-rata 10 query)
| Model | Precision@10 | Recall@10 | F1 | MAP |
|---|---|---|---|---|
| TF-IDF | 0.6900 | 0.6772 | 0.6748 | 0.5401 |
| BM25 | 0.6500 | 0.6332 | 0.6324 | 0.5013 |
| Baseline | 0.6400 | 0.6232 | 0.6220 | 0.4961 |
