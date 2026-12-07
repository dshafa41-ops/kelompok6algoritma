LAPORAN PERBANDINGAN KINERJA ALGORITMA BUBBLE SORT, SELECTION SORT, DAN QUICK SORT PADA PROGRAM BAHASA C

Kelompok 6

Nama Anggota:
Ayu Kamila
Ammadhita Aurelia Putru
Davina Shafa Malika
Bella Safana Azzahra
Andini Aida Ramadhani
Ghina Tsawab

1. PENDAHULUAN
   Eksperimen ini bertujuan membandingkan kinerja tiga algoritma pengurutan data (sorting) dalam bahasa C yaitu Bubble Sort, Selection Sort, dan Quick Sort pada sistem operasi Linux menggunakan kompiler gcc di Visual Studio Code. Pengujian dilakukan pada dataset yang sama berupa 10 elemen bilangan bulat acak ({7, 1, 3, 9, 0, 2, 4, 5, 8, 6}) untuk mengukur waktu eksekusi murni melalui pustaka <time.h> (clock()) dan penggunaan memori puncak (Maximum Resident Set Size) melalui perintah /usr/bin/time -v.

2. CARA KERJA ALGORITMA
      • Bubble Sort: Menyisir array dari kiri ke kanan sambil membandingkan dua angka yang bersebelahan, lalu menukarnya jika angka kiri lebih besar daripada angka kanan. Algoritma ini dioptimasi dengan mengurangi batas pengecekan di ujung kanan yang sudah terurut serta memakai penanda swapped agar berhenti lebih awal jika tidak ada lagi pertukaran yang terjadi.
• Selection Sort: Membagi array menjadi bagian kiri yang sudah terurut dan bagian kanan yang belum terurut. Pada setiap iterasi, program mencari posisi angka terkecil (min_position) di sisa bagian yang belum terurut, lalu menukarnya langsung ke posisi terdepan pada bagian tersebut.
• Quick Sort: Memilih satu angka patokan (pivot) secara acak (rand()) untuk memisahkan array menjadi dua bagian, yaitu elemen yang lebih kecil atau sama dengan pivot di sebelah kiri dan elemen yang lebih besar di sebelah kanan. Proses pembagian ini kemudian diulang secara rekursif pada kedua sisi hingga seluruh angka terurut.

3. GRAFIK PERBANDINGAN HASIL PENGUJIAN

<img width="1024" height="768" alt="grafik_waktu_eksekusi png" src="https://github.com/user-attachments/assets/bb496d38-53e0-4fac-94ca-a0609a5d7f7d" />

<img width="1024" height="768" alt="grafik_penggunaan_memori png" src="https://github.com/user-attachments/assets/2b4e836e-227b-47e2-8502-6cba2df07616" />
