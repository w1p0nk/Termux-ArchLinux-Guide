# 07 — Neovim untuk coding

## Status
- [x] Neovim 0.13.0-1 terpasang di Arch ARM64.
- [x] lazy.nvim dipakai sebagai plugin manager.
- [x] Dracula colorscheme aktif.
- [x] Telescope dan NvimTree terpasang.
- [x] nvim-cmp autocomplete terpasang.
- [x] Python LSP Server (pylsp) aktif.
- [x] Pyflakes diagnostics berhasil diuji.
- [x] Conform.nvim dan Black formatter bekerja; Black pernah mengalami timeout pada autformat.
- [x] Gitsigns terpasang dan diuji.
- [x] LazyGit terpasang dan dapat dibuka dari Neovim.

## Plugin utama
- `nvim-telescope/telescope.nvim`
- `nvim-tree/nvim-tree.lua`
- `Mofiqul/dracula.nvim`
- `hrsh7th/nvim-cmp` dan sumber completion terkait
- `neovim/nvim-lspconfig`
- `mason-org/mason.nvim`
- `mason-org/mason-lspconfig.nvim`
- `stevearc/conform.nvim`
- `lewis6991/gitsigns.nvim`
- `kdheepak/lazygit.nvim`

## Pemetaan tombol yang digunakan
Leader adalah spasi:
- `Space w`: simpan.
- `Space q`: keluar.
- `Space ff`: cari file.
- `Space fg`: cari teks.
- `Space fb`: buffer.
- `Space fh`: bantuan.
- `Space e`: NvimTree.
- `Space f`: format.
- `Space gg`: LazyGit.

## Python tooling
- `pylsp` dari paket `python-lsp-server`.
- `pyflakes` dari paket `python-pyflakes`.
- `black` dari paket `python-black`.

Pyflakes pernah diuji dengan kode yang menggunakan nama variabel yang belum didefinisikan dan diagnostik berhasil ditampilkan.

## Konfigurasi
File utama:
```text
~/.config/nvim/init.lua
```
Plugin berada di:
```text
~/.local/share/nvim/lazy/
```

## Catatan pemeliharaan
- Validasi konfigurasi dengan `nvim --headless "+qa"`.
- Sinkronkan plugin melalui Lazy.
- Jika Black timeout, gunakan `:noautocmd w` untuk menyimpan sementara dan periksa konfigurasi formatter secara terpisah.
- Jangan menimpa `init.lua` yang sudah berfungsi tanpa membuat salinan cadangan.
