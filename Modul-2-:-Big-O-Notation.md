Dalam modul sebelumnya telah dibahas `Asymptotic Analysis` yaitu menganalisis suatu performa dari algoritma dan struktur data dengan menggunakan pertumbuhan `f(n)` berdasarkan besar `n` yang berbeda-beda. Namun, metode seperti itu tidak efisien karena perlu menginputkan berbagai nilai dari `n` untuk memastikan hasil yang tepat dan kita tidak mengetahui pada nilai `n` berapa kondisi perbandingan akan berubah atau bahkan tidak. Berakar dari permasalahan tersebut maka terdapat suatu notasi yang disebut dengan `Big O Notation` atau `O(n)`. 

# Big O Notation
Big O notation adalah sebuah notasi yang dapat membantu kita dalam mencari pertumbuhan hasil dari fungsi tanpa harus melakukan input secara berulang terhadap banyak nilai `n`. Dalam penggunaannya, Big O Notation nantinya akan memberikan hasil berupa batas atas dari hasil fungsi sehingga hasil fungsi tidak akan lebih dari hasil dari Big O Notation atau `f(n) <= O(n)`. Oleh karena itu, Big O notation dapat dikatakan adalah kondisi terburuk dari suatu algoritma dan struktur data. 

![](https://cdn-media-1.freecodecamp.org/images/1*KfZYFUT2OKfjekJlCeYvuQ.jpeg)

Selain itu Big O Notation juga membuang ekpresi atau konstanta yang tidak diperlukan dalam sebuah fungsi. Perhatikan contoh berikut:

![image](https://user-images.githubusercontent.com/94579033/223043476-a8ff2239-4a2f-46c7-a6ec-d3395f9bcdaf.png)

Dengan menggunakan Big O Notation kita dapat membuang konstanta atau ekspresi yang tidak diperlukan pada $f(n)$ yaitu 4 tanpa harus menginputkan satu persatu nilai n.
