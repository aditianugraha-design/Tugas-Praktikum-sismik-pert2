# Tugas-Praktikum-sismik-pert2
saya merepository ini untuk menyelesaikan tugas pratikum sistem mikrokontroler

Mengapa menggunakan mode input_pullup pada Arduino Uno?
  Mode INPUT_PULLUP digunakan untuk mengaktifkan resistor pull-up internal pada pin Arduino, karena saat tombol tidak ditekan, pin akan terbaca HIGH (1) karena ditarik   ke VCC oleh resistor internal. Kenapa diperlukan?? Karena tanpa PULL_UP atau PULL_DOWN resistor, pin input bisa mengalami kondisi floating, sehingga pembacaan jadi     tidak stabil.

Keuntungan dibandingkan rangkaian biasa (tanpa INPUT_PULLUP)
  - Tidak memerlukan resistor eksternal
  - Rangkaian lebih sederhana
  - Mengurangi noise/floating
  - Lebih rapih saat wiring

Jika salah satu LED segmen tidak menyala, kemungkinan penyebabnya?
  Jadi jawabannya ada beberapa; 
  - LED segmen rusak
  - Kabel jumper putus / longgar
  - Salah sambung pin
  - Resistor rusak atau tidak terpasang
  - Pin arduino rusak
  - Salah jenis 7-segment

Modifikasi : Counter dengan 2 push button (Increment & Decrement)
  - Tombol 1 -> tambah angka (+1)
  - Tombol 2 -> kurangi angka(-1)
  - Menggunakan INPUT_PULLUP
  - Counter dibatasi (misalnya 0-9)
