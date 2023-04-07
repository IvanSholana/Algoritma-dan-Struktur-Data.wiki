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
# Assigment dan Akses Atribute Struct
Untuk mengakses atribute struct entah untuk mengambil dan memberikan nilai pada atribute tersebut dapat digunakan tanda (.) kemudian diikuti nama atributenya. Perhatikan contoh berikut:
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

    mahasiswa1.NamaLengkap = "Boruto Raikage";
    mahasiswa1.Umur = 21;
    mahasiswa1.Gender = 'L';
    mahasiswa1.Nilai = 100;
    // Nammun terdapat cara yang lebih simpel yaitu sebagai berikut
    mahasiswa2 = {"Himawari Uzumaki", 10,'P',100};
}
```