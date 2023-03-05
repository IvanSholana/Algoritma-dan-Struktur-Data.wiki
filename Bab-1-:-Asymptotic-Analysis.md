Struktur data diimplementasikan guna sebuah algoritma dapat mengoperasikan atau mengolah data secara efisien. Standar efisientitas suatu program bergantung dari kebutuhan program itu sendiri, apakah program tersebut butuh efisien dalam hal waktu (time complexity) atau dalam hal memori (space complexity). Dalam memilih algoritma dan struktur data yang tepat guna memenuhi kebutuhan program, maka diperlukan analisis untuk membandingkan satu algoritma dengan algoritma lainnya sehingga didapatkan algoritma paling efisien untuk diterapkan. 

Contoh dari perlunya analisis struktur data adalah dalam kasus **ARRAY VS LINKED LIST** :

![](https://i1.faceprep.in/Companies-1/difference-between-arrays-and-linked-list.png)

Dalam perbandingan di atas maka keduanya dapat digunakan dalam membentuk sebuah baris data, tetapi manakah yang terbaik? 

Jika keperluan dari program adalah kecepatan dalam hal pengaksesan data maka array adalah yang terbaik, sedangkan jika keperluan program adalah kecepatan dalam melakukan manipulasi data (insert dan delete) maka linked-list yang terbaik. Namun, untuk mengetahui jawaban tersebut diperlukan analisis struktur data sehingga dua atau lebih struktur data dapat dibandingkan sehingga ditemukan struktur data yang terbaik.

Dua hal yang dianalisis dari suatu algoritma dan struktur data adalah kompleksitas waktu dan kompleksitas memori. Untuk melakukan analisis terhadap kompleksitas waktu maka dapat digunakan `Asymptotic Analysis`.

# Asymptotic Analysis
Secara definisis `Asymptotic Analysis` atau `Analisis Asimtotik` adalah analisis performa (time and space complexity) dari suatu algoritma berdasarkan besaran input yang diberikan. Alasan penggunaan besar input untuk mengukur performa algoritma adalah:
1. Jika kita membandingkan algoritma A dan algoritma B, terdapat sebuah kemungkinan jika algoritma A akan lebih baik ketika diberikan suatu input tetapi ketika diberi input lain algoritma yang terbaik berubah menjadi algoritma B.
2. Jika kita membanfingkan algoritma A dan Algoritma B pada suatu mesin, terdapat kemungkinan hasil pengujian akan berbeda ketika kedua algoritma tersebut diuji di mesin lain. 
3. Jika patokan kompleksitas waktu adalah running time dalam bentuk satuan waktu, maka spesifikasi dari suatu mesin akan mempengaruhi kecepatan dari sautu algoritma. Algoritma A akan dapat dikatakan cepat jika dijalankan pada mesin dengan spesifikasi tinggi tetapi akan dapat dikatakan lambat jika dijalankan pada mesin dengan spesifikasi rendah. 

Berdasarkan 3 poin di atas maka running time tidaklah praktikal jika digunakan untuk menentukkan time complexity, untuk itu dapat digunakan `Asymptotic Analysis`.

![](https://www.w3resource.com/w3r_images/java-array-image-exercise-9.png)
