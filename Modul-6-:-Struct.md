# Definisi Struct
Struct merupakan user defined data type sehingga tidak termasuk ke dalam tipe data bawaan (built-in). Struct memungkinkan kita untuk membuat sebuah data yang terdiri dari beberapa data dan tipe data sekaligus sehingga data tersebut menjadi lebih kompleks. Keanggotaan data di dalam struct dapat disebut fields atau atribute yang mana telah dijelaskan sebelumnya dapat memiliki tipe data yang berbeda-beda. 
# Deklarasi Struct
Terdapat beberapa cara untuk mendeklarasikan struct, yaitu:
1. Tanpa Typedef
```C
struct Nama_Struct
{
    tipe_data nama_atribute/variabel1;
    tipe_data nama_atribute/variabel2;
};

// Deklarasi variabel struct
int main(){
    struct nama_struct nama_variabel;
}
```
Contoh : 
```C
struct mahasiswa
{
    char NamaLengkap[100];
    int Umur;
    char Gender;
    float Nilai;
};

// Deklarasi variabel struct
int main(){
    struct mahasiswa mahasiswa1;
}
```
2. Dengan Typedef

Typedef sendiri digunakan untuk membuat alias dari struct yang dibuat. Dengan menggunakan `typedef` maka tidak perlu menuliskan struct kembali ketika ingin mendeklarasikan variabel struct. 
```C
typedef struct{
   tipe_data atribute/variabel1;
   tipe_data atribute/variabel2;
}nama_struct;

int main(){
   nama_struct nama_variabel;
}
```
Contoh:
```C
typedef struct
{
    char NamaLengkap[100];
    int Umur;
    char Gender;
    float Nilai;
}mahasiswa;

// Deklarasi variabel struct
int main(){
    mahasiswa mahasiswa1;
    mahasiswa mahasiswa2;
}
```
# Assigment Atribute Struct
Untuk memberikan nilai terhadap atribute struct dapat dilakukan dengan beberapa cara seperti contoh berikut ini:
```C
#include <stdio.h>
#include <string.h>

typedef struct
{
    char NamaLengkap[100];
    int Umur;
    char Gender;
    float Nilai;
}mahasiswa;

// Deklarasi variabel struct
int main(){
    // Diberikan nilai secara langsung saat pendeklarasian
    mahasiswa mahasiswa2 = {"Himawari Uzumaki", 10, "P", 100};
    mahasiswa mahasiswa1;
    
    // Diberikan secara terpisah
    // Untuk menginputkan string dan char secara terpisah pada struct maka memerlukan fungsi strcpy pada library <string.h>
    strcpy(mahasiswa1.NamaLengkap, "Boruto Raikage");
    mahasiswa1.Umur = 21;
    strcpy(mahasiswa1.Gender, "L");
    mahasiswa1.Nilai = 100;
}
```