[English](Development) · [Dansk](Development-da) · **Bahasa Melayu**

# Pembangunan

## Susun atur projek

- `src/mypass/`: aplikasi
- `tests/`: ujian pytest
- `docs/`: dokumen projek, ADR dan tangkapan skrin
- `docs/wiki/`: sumber wiki ini

## Jalankan ujian

```bash
python -m pip install -e ".[dev]"
python -m pytest
```

## Integrasi berterusan

Aliran kerja `.gitea/workflows/ci.yml` memasang projek, menyemak pemformatan, lint, jenis dan YAML, dan menjalankan pytest pada setiap push dan pull request.

## Dokumentasi kod sumber

Bina dokumentasi HTML dengan Doxygen; kemudian buka `docs/doxygen/html/index.html`.

```bash
doxygen Doxyfile
```

## Penerbitan wiki

Halaman dalam `docs/wiki/` diterbitkan ke wiki ini apabila perubahan padanya digabungkan ke `main`, oleh aliran kerja berskop yang dihantar oleh hos git kepada repositori (`publish-wiki-pages.yml` daripada `TirSystem/git-workflows`); repositori tidak mempunyai aliran kerja sendiri untuk itu. Sunting fail dalam `docs/wiki/`, bukan halaman dalam antara muka web: halaman yang hanya wujud dalam wiki dikekalkan.

## Keputusan reka bentuk

Papan keratan menggunakan kaedah Tkinter sendiri dan bukan `pyperclip`, jadi tiada apa yang perlu dipasang (ADR-0001 dalam `docs/adr/`).
