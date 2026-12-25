# Prima Abadi Video gratis
1. Upload seluruh isi folder (termasuk .github/workflows) ke repositori publik.
2. Settings > Pages > Deploy from a branch > main / root.
3. Settings > Secrets and variables > Actions > New repository secret: YOUTUBE_API_KEY.
4. Actions > Perbarui video > Run workflow. Otomatis dijadwalkan tiga kali sehari (waktu tidak dijamin).
5. Tambahkan unduhan resmi melalui downloads.json, contoh: [{"title":"Video milik saya","url":"https://contoh.com/video.mp4"}].
YouTube API memiliki kuota gratis terbatas; jika gagal, data sebelumnya dipertahankan. Pencarian hanya pada daftar yang sudah diperbarui, bukan seluruh YouTube.
