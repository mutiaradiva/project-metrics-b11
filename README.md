# project-metrics-b11

## Soal 1

1. Jalankan perintah 
```
docker compose up -d
```

2. Buka browser dan akses Prometheus di `http://localhost:9090`.

3. Navigasikan ke menu **Status** > **Targets** dan pastikan target `gurren-lagann-core` berstatus **UP**.

4. Buka tab baru di browser dan akses Grafana melalui `http://localhost:3000`.

5. Login menggunakan kredensial yang telah diatur pada environment variables: username `simon` dan password `gigadrillbreaker`.

6. Hubungkan Prometheus ke Grafana dengan cara masuk ke menu **Connections** > **Data Sources**, lalu tambahkan **Prometheus** dan isi URL dengan `http://prometheus:9090`, lalu klik **Save & test**.

7. Buat dashboard baru (Klik **Dashboards** > **New** > **New Dashboard**) dan beri judul "**Gurren Lagann Vitals**".

8. 
**Panel 1 (CPU / Spiral Power)**: Tambahkan panel baru, pilih Data Source Prometheus, dan gunakan query PromQL untuk memantau beban CPU.
```
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100)
```

9. 
**Panel 2 (Memory / Core Integrity)**: Tambahkan panel kedua, gunakan query PromQL untuk mengecek ketersediaan Memory.
```
node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes * 100
```

10. Simpan konfigurasi Dashboard tersebut.

### Test

1. Matikan sistem.
```
docker compose down
```

2. Nyalakan kembali sistem.
```
docker compose up -d
```

3. Buka ulang Grafana di `http://localhost:3000` dan pastikan dashboard "**Gurren Lagann Vitals**" beserta grafik datanya masih ada dan tidak hilang, membuktikan bahwa fungsionalitas *volume* berjalan sempurna.