# Waktu Solatku

Aplikasi Flutter untuk:

- Waktu solat rasmi JAKIM mengikut zon Malaysia
- Arah kiblat berasaskan kompas dan lokasi semasa
- Paparan kalendar Hijrah
- Penjadualan notifikasi azan harian
- Pratonton audio azan pilihan Mekah atau Madinah

## Nota penting

- Data waktu solat diambil daripada API e-Solat JAKIM.
- Pengguna perlu memilih zon JAKIM yang betul untuk kawasan masing-masing.
- Untuk bunyi notifikasi azan tersuai Android, tambah fail audio berikut:
  - `android/app/src/main/res/raw/azan_makkah.mp3`
  - `android/app/src/main/res/raw/azan_madinah.mp3`
- Untuk pratonton audio dalam aplikasi, tambah juga fail yang sama ke:
  - `assets/audio/azan_makkah.mp3`
  - `assets/audio/azan_madinah.mp3`
- Kod semasa menjadualkan notifikasi untuk data hari semasa. Jadual akan dikemas kini setiap kali aplikasi dibuka dan data baharu dimuat turun.
