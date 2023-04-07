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
} mahasiswa;

// Deklarasi variabel struct
int main()
{
    mahasiswa mahasiswa1;
    mahasiswa mahasiswa2 = {"Himawari Uzumaki", 10, "P", 100}; // Dideklarasikan secara langsung

    // Dideklarasikan secara terpisah
    strcpy(mahasiswa1.NamaLengkap, "Rudi Tabuti"); // Untuk string dan char memerlukan bantuan strcpy()
    mahasiswa1.Umur = 21;
    mahasiswa1.Gender = 'P';
    mahasiswa1.Nilai = 100;
}
```
Dalam kode di atas seluruh nilai diberikan secara langsung. Kita juga dapat memberikan nilai dengan menggunakan inputan `scanf()` seperti biasanya.
```C
#include <stdio.h>
#include <string.h>

typedef struct
{
    char NamaLengkap[100];
    int Umur;
    char Gender;
    float Nilai;
} mahasiswa;

// Deklarasi variabel struct
int main()
{
    mahasiswa mahasiswa1;
    mahasiswa mahasiswa2 = {"Himawari Uzumaki", 10, "P", 100};

    printf("Tuliskan nama anda : ");
    scanf("%s", mahasiswa1.NamaLengkap);

    printf("Tuliskan umur anda : ");
    scanf("%d", &mahasiswa1.Umur);

    getchar();
    printf("Tuliskan gender anda : ");
    scanf("%c", &mahasiswa1.Gender);

    printf("Tuliskan nilai anda : ");
    scanf("%f", &mahasiswa1.Nilai);
}
```
# Mengakses Nilai Atribute
Untuk mengakses nilai atribute pada struct maka dapat dilakukan dengan memanggil atribute yang diinginkan pada struct dengan menggunakan tanda `(.)`. Adapun contoh dari pemanggilan nilai atribute adalah sebagai berikut:
```C
printf("Nama   : %s\n", mahasiswa1.NamaLengkap);
printf("Umur   : %d\n", mahasiswa1.Umur);
printf("Gender : %c\n", mahasiswa1.Gender);
printf("Nilai  : %.2f\n", mahasiswa1.Nilai);
```
Pada kode program di atas untuk memanggil nilai atribute cukup gunakan `nama_struct.nama_atribute`.