# Muse Skill: AI Stream Clipper

Skill buat AI agent untuk memotong video panjang (podcast, stream, VOD) jadi klip vertikal pendek yang siap posting, tanpa API berbayar.

## Yang dicakup skill ini
- Ambil transkrip video panjang, lalu pilih momen paling kuat: punchline, pengakuan, cerita lucu, atau kalimat yang bikin penasaran
- Nilai tiap momen dan urutkan, jangan asal potong di tengah kalimat
- Potong klip vertikal 1080x1920 dengan latar blur dan video asli di tengah, wajah tidak terpotong
- Hook teks besar di 3 detik pertama, subtitle berkelompok maksimal 4 kata di sepertiga bawah
- QC frame: hook terbaca, subtitle tidak menutupi wajah, audio ada dan sinkron
- Periksa hasil transkrip otomatis, karena nama brand dan istilah asing sering salah dengar dan harus dibetulkan manual sebelum posting

## Cara pakai
Simpan file SKILL.md di folder skill agent kamu. Butuh ffmpeg dan transkripsi lokal seperti faster-whisper, semua gratis dan jalan offline.

## Catatan
Ditulis dari pengalaman memotong podcast beneran: transkrip otomatis mengacaukan nama brand, dan momen terbaik biasanya bukan yang paling ramai, tapi yang ceritanya utuh dalam 30 detik.
