# 07 — Neovim untuk coding di Arch Linux ARM64

## Lingkungan

- Sistem: Arch Linux ARM64 di PRoot-Distro.
- Neovim: `0.13.0-1`.
- Konfigurasi utama: `~/.config/nvim/init.lua`.
- Plugin manager: lazy.nvim.
- Direktori plugin: `~/.local/share/nvim/lazy/`.
- Tema: Dracula.

## 1. Paket pengembangan yang terpasang

Paket yang pernah diverifikasi:
- `neovim` — editor.
- `python-lsp-server` — Python Language Server, executable `/usr/sbin/pylsp`.
- `python-pyflakes` — diagnostik Python.
- `python-black` — formatter Python.
- `lazygit` — antarmuka Git terminal.

Versi yang pernah terlihat:
- Neovim 0.13.0-1.
- python-lsp-server 1.15.0.
- Black 26.12.0.
- LazyGit v0.68.0.

Paket-paket ini dipasang di **Arch**, bukan dengan `pkg` Termux.

## 2. Plugin yang digunakan

- `folke/lazy.nvim` — plugin manager.
- `nvim-telescope/telescope.nvim` — pencarian file dan teks.
- `nvim-lua/plenary.nvim` — dependency Telescope/LazyGit.
- `nvim-tree/nvim-tree.lua` — file explorer.
- `nvim-tree/nvim-web-devicons` — ikon file.
- `Mofiqul/dracula.nvim` — tema.
- `hrsh7th/nvim-cmp` — completion.
- `hrsh7th/cmp-buffer` — completion dari buffer.
- `hrsh7th/cmp-nvim-lsp` — completion dari LSP.
- `hrsh7th/cmp-path` — completion path.
- `neovim/nvim-lspconfig` — konfigurasi LSP.
- `mason-org/mason.nvim` dan `mason-org/mason-lspconfig.nvim` — pengelolaan server.
- `stevearc/conform.nvim` — formatter.
- `lewis6991/gitsigns.nvim` — perubahan Git di gutter.
- `kdheepak/lazygit.nvim` — LazyGit dari Neovim.

Sinkronisasi plugin pernah dijalankan dan berhasil:

```sh
nvim --headless "+Lazy! sync" +qa
```

## 3. Pengaturan dasar editor

Konfigurasi menggunakan opsi berikut:
- nomor baris dan nomor relatif.
- cursorline.
- tabstop dan shiftwidth 4.
- expandtab dan smartindent.
- termguicolors dan dark mode.
- mouse dan clipboard.
- wrap dimatikan.
- signcolumn selalu tampil.
- scrolloff dan sidescrolloff.
- ignorecase dan smartcase.
- splitright dan splitbelow.

Leader key disetel ke spasi dan diletakkan di bagian awal `init.lua`, sebelum konfigurasi plugin yang memakai leader.

## 4. Tombol pintas

Semua shortcut leader dimulai dengan menekan spasi.

| Shortcut | Fungsi |
|---|---|
| `Space w` | Simpan file |
| `Space q` | Keluar |
| `Esc` | Hapus highlight pencarian |
| `Space ff` | Cari file (Telescope) |
| `Space fg` | Cari teks (Telescope) |
| `Space fb` | Daftar buffer |
| `Space fh` | Bantuan Telescope |
| `Space e` | Buka/tutup NvimTree |
| `Space f` | Format file |
| `Space gg` | Buka LazyGit |

## 5. Python LSP dan Pyflakes

Server Python yang digunakan adalah `pylsp`. Konfigurasi yang pernah diterapkan:

```lua
vim.lsp.config("pylsp", {
    capabilities = require("cmp_nvim_lsp").default_capabilities(),
})
vim.lsp.enable("pylsp")

vim.lsp.config("pylsp", {
    settings = {
        pylsp = {
            plugins = {
                pyflakes = {
                    enabled = true,
                },
            },
        },
    },
})
```

Diagnostik Neovim diatur agar virtual text, tanda gutter, underline, dan pengurutan severity aktif. Pengujian berhasil mendeteksi nama variabel yang belum didefinisikan.

Catatan: pada konfigurasi ini perintah `:LspInfo` dan `:LspStart` pernah menghasilkan E492/tidak dikenali. Jangan menganggap kedua perintah itu tersedia. Server `pylsp` dan diagnostik sudah pernah dibuktikan bekerja.

## 6. Completion

Plugin `nvim-cmp` dipasang bersama sumber:
- cmp-buffer
- cmp-nvim-lsp
- cmp-path

Ini menyediakan saran dari buffer, LSP, dan path. Detail keymap completion yang persis tidak disalin ke dokumen ini karena konfigurasi lengkap terakhir belum diambil ulang dari file aktif.

## 7. Black dan Conform

Black adalah formatter Python; Conform menjalankannya dari Neovim.

Konfigurasi Conform yang digunakan:

```lua
{
    "stevearc/conform.nvim",
    config = function()
        require("conform").setup({
            formatters_by_ft = {
                python = { "black" },
            },
            format_on_save = {
                timeout_ms = 500,
                lsp_format = "fallback",
            },
        })
        vim.keymap.set("n", "<leader>f", function()
            require("conform").format({ async = true })
        end)
    end,
},
```

Black pernah lambat dan timeout saat penyimpanan otomatis. Ketika perlu menyimpan tanpa menjalankan autocommand formatter, pengguna berhasil memakai perintah dari command-line Neovim:

```vim
:noautocmd w
```

Perintah tersebut menyimpan file tanpa menjalankan autocommand; gunakan sebagai jalan keluar sementara, bukan untuk mengabaikan masalah formatter selamanya.

## 8. Gitsigns

Gitsigns menampilkan perubahan Git di sisi nomor baris. Tanda yang disetel:
- tambah: `+`
- ubah: `~`
- hapus: `_`
- topdelete: `‾`
- changedelete: `~`

Perintah yang pernah diuji:
```vim
:lua require("gitsigns").preview_hunk()
:lua require("gitsigns").stage_hunk()
```

Letakkan kursor pada baris yang berubah sebelum preview/stage hunk. Setelah stage, `git status` menunjukkan perubahan masuk ke area staged.

## 9. LazyGit

Shortcut:
```
Space gg
```

Membuka LazyGit dari Neovim. Versi terminal yang pernah diverifikasi adalah v0.68.0. Pengguna sudah melihat panel status, commit, dan diff. Panel nomor 1 dan 4 pernah digunakan untuk berpindah tampilan.

## 10. Pemeriksaan konfigurasi

Dari shell Arch:

```sh
nvim --headless "+qa"
```

Perintah ini pernah digunakan untuk memeriksa bahwa konfigurasi dapat dimuat tanpa error.

Sinkronisasi plugin:
```sh
nvim --headless "+Lazy! sync" +qa
```

## 11. Catatan penting

- Jangan menimpa `~/.config/nvim/init.lua` tanpa memeriksa konfigurasi yang sedang aktif.
- Jika plugin gagal dimuat, periksa pesan error dan status Lazy sebelum menghapus folder plugin.
- Formatter Black pernah timeout; simpan file dengan `:noautocmd w` bila perlu.
- Bagian yang masih perlu diambil dari file aktif: isi lengkap `init.lua`, keymap completion, dan konfigurasi diagnostik lengkap.

## Status

- [x] Neovim dan lazy.nvim.
- [x] Telescope, NvimTree, Dracula.
- [x] nvim-cmp.
- [x] pylsp dan Pyflakes.
- [x] Conform dan Black.
- [x] Gitsigns.
- [x] LazyGit.
- [ ] Salin konfigurasi lengkap yang sedang aktif agar dokumentasi benar-benar reproduktif.
