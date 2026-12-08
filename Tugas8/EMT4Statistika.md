# EMT4Statistika
Nama: Rizky Sri Faradina Hariyati


NIM: 25030630002


Kelas: Matematika B 2025


## EMT untuk Statistika

Dalam notebook ini, kami mendemonstrasikan berbagai plot statistik
utama, uji statistik, dan distribusi di Euler.


Mari kita mulai dengan beberapa statistika deskriptif. Ini bukan
pengantar statistika. Jadi, Anda mungkin memerlukan beberapa latar
belakang pengetahuan untuk memahami detailnya.


Misalkan terdapat pengukuran-pengukuran berikut. Kita ingin menghitung
nilai rata-rata dan simpangan baku terukur.


\>M=[1000,1004,998,997,1002,1001,998,1004,998,997]; ...  
\>   median(M), mean(M), dev(M),


    999
    999.9
    2.72641400622

Kita dapat membuat plot kotak-dan-kumis untuk data tersebut. Dalam
kasus kita, tidak terdapat pencilan.


\>aspect(1.75); boxplot(M):


![images/EMT4Statistika-001.png](images/EMT4Statistika-001.png)

Kita menghitung probabilitas bahwa suatu nilai lebih besar dari 1005,
dengan mengasumsikan nilai-nilai terukur berasal dari distribusi
normal.


Semua fungsi untuk distribusi di Euler berakhiran \texttt{...dis} dan
menghitung distribusi probabilitas kumulatif (CPF).


\[\text{normaldis}(x,m,d) = \int_{-\infty}^x
\frac{1}{d\sqrt{2\pi}}e^{-\frac{1}{2}\left(\frac{t-m}{d}\right)^2}\,dt.\]


Kita mencetak hasilnya dalam \% dengan ketelitian 2 angka di belakang
koma menggunakan fungsi \texttt{print}.


\>print((1-normaldis(1005,mean(M),dev(M)))\*100,2,unit=" %")


          3.07 %

Untuk contoh berikutnya, kita mengasumsikan jumlah pria berikut dalam
rentang ukuran yang diberikan.


\>r=155.5:4:187.5; v=[22,71,136,169,139,71,32,8];


Berikut adalah plot dari distribusi tersebut.


\>plot2d(r,v,a=150,b=200,c=0,d=190,bar=1,style="\\/"):


![images/EMT4Statistika-002.png](images/EMT4Statistika-002.png)

Kita dapat memasukkan data mentah tersebut ke dalam sebuah tabel.


Tabel adalah salah satu metode untuk menyimpan data statistik. Tabel
kita harus berisi tiga kolom: awal rentang, akhir rentang, jumlah pria
dalam rentang tersebut.


Tabel dapat dicetak dengan judul kolom. Kita menggunakan vektor string
untuk mengatur judul kolom tersebut.


\>T:=r[1:8]' | r[2:9]' | v'; writetable(T,labc=["BB","BA","Frek"])


            BB        BA      Frek
         155.5     159.5        22
         159.5     163.5        71
         163.5     167.5       136
         167.5     171.5       169
         171.5     175.5       139
         175.5     179.5        71
         179.5     183.5        32
         183.5     187.5         8

Jika kita memerlukan nilai rata-rata dan statistik lainnya dari
ukuran-ukuran tersebut, kita perlu menghitung titik tengah dari setiap
rentang. Kita dapat menggunakan dua kolom pertama dari tabel kita
untuk keperluan ini.


Simbol "|" digunakan untuk memisahkan kolom, fungsi "writetable"
digunakan untuk menulis tabel, dengan opsi "labc" untuk menentukan
judul kolom.


\>(T[,1]+T[,2])/2 // the midpoint of each interval


            157.5 
            161.5 
            165.5 
            169.5 
            173.5 
            177.5 
            181.5 
            185.5 

Namun lebih mudah untuk melipat rentang-rentang tersebut dengan vektor
[1/2,1/2].


\>M=fold(r,[0.5,0.5])


    [157.5,  161.5,  165.5,  169.5,  173.5,  177.5,  181.5,  185.5]

Sekarang kita dapat menghitung rata-rata dan simpangan baku sampel
dengan frekuensi yang diberikan.


\>{m,d}=meandev(M,v); m, d,


    169.901234568
    5.98912964449

Mari kita tambahkan distribusi normal dari nilai-nilai tersebut ke
plot batang di atas. Rumus untuk distribusi normal dengan rata-rata
$m$ dan simpangan baku $d$ adalah:


$$y=\frac{1}{{d}\sqrt{2\pi}}e^{\frac{-(x-{m})^2}{2{d}^2}}$$


Karena nilainya berada di antara 0 dan 1, untuk memplotnya pada plot
batang nilai tersebut harus dikalikan dengan 4 kali jumlah total data.


\>plot2d("qnormal(x,m,d)\*sum(v)\*4", ...  
\>     xmin=min(r),xmax=max(r),thickness=3,add=1):


![images/EMT4Statistika-003.png](images/EMT4Statistika-003.png)

# Tables

Di direktori buku catatan ini, Anda menemukan sebuah berkas berisi
tabel. Data tersebut merepresentasikan hasil sebuah survei. Berikut
adalah empat baris pertama dari berkas tersebut. Data ini berasal dari
buku daring berbahasa Jerman "Einführung in die Statistik mit R" karya
A. Handl.


\>printfile("table.dat",4);


    Person Sex Age Titanic Evaluation Tip Problem
    1 m 30 n . 1.80 n
    2 f 23 y g 1.80 n
    3 f 26 y g 1.80 y

Tabel tersebut berisi 7 kolom angka atau token (string). Kita ingin
membaca tabel tersebut dari berkas. Pertama, kita menggunakan
translasi kita sendiri untuk token-token tersebut.


Untuk ini, kita mendefinisikan himpunan token. Fungsi strtokens()
mengambil vektor string token dari string yang diberikan.


\>mf:=["m","f"]; yn:=["y","n"]; ev:=strtokens("g vg m b vb");


Sekarang kita membaca tabel tersebut dengan translasi-translasi ini.


Argumen `tok2`, `tok4`, dan seterusnya merupakan translasi untuk
kolom-kolom pada tabel. Argumen-argumen ini tidak ada di dalam daftar
parameter `readtable()`, sehingga Anda perlu memberikannya menggunakan
tanda `:=`.


\>{MT,hd}=readtable("table.dat",tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);

\>load over statistics;


Untuk pencetakan, kita perlu menentukan himpunan token yang sama. Kita
hanya mencetak empat baris pertama saja.


\>writetable(MT[1:10],labc=hd,wc=5,tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);


     Person  Sex  Age Titanic Evaluation  Tip Problem
          1    m   30       n          .  1.8       n
          2    f   23       y          g  1.8       n
          3    f   26       y          g  1.8       y
          4    m   33       n          .  2.8       n
          5    m   37       n          .  1.8       n
          6    m   28       y          g  2.8       y
          7    f   31       y         vg  2.8       n
          8    m   23       n          .  0.8       n
          9    f   24       y         vg  1.8       y
         10    m   26       n          .  1.8       n

Tanda titik "." merepresentasikan nilai-nilai yang tidak tersedia.


Jika kita tidak ingin menentukan token untuk translasi terlebih
dahulu, kita hanya perlu menentukan kolom mana saja yang berisi token
dan bukan angka.


\>ctok=[2,4,5,7]; {MT,hd,tok}=readtable("table.dat",ctok=ctok);


Fungsi `readtable()` kini mengembalikan sebuah himpunan token.


\>tok


    m
    n
    f
    y
    g
    vg

Tabel tersebut berisi entri-entri dari berkas dengan token-token yang
telah diterjemahkan menjadi angka.


String khusus `NA="."` diartikan sebagai "Not Available" (tidak
tersedia), dan mendapatkan nilai `NAN` (*not a number*) di dalam
tabel. Translasi ini dapat diubah dengan parameter `NA` dan `NAval`.


\>MT[1]


    [1,  1,  30,  2,  NAN,  1.8,  2]

Berikut adalah isi tabel dengan angka-angka yang belum diterjemahkan.


\>writetable(MT,wc=5)


        1    1   30    2    .  1.8    2
        2    3   23    4    5  1.8    2
        3    3   26    4    5  1.8    4
        4    1   33    2    .  2.8    2
        5    1   37    2    .  1.8    2
        6    1   28    4    5  2.8    4
        7    3   31    4    6  2.8    2
        8    1   23    2    .  0.8    2
        9    3   24    4    6  1.8    4
       10    1   26    2    .  1.8    2
       11    3   23    4    6  1.8    4
       12    1   32    4    5  1.8    2
       13    1   29    4    6  1.8    4
       14    3   25    4    5  1.8    4
       15    3   31    4    5  0.8    2
       16    1   26    4    5  2.8    2
       17    1   37    2    .  3.8    2
       18    1   38    4    5    .    2
       19    3   29    2    .  3.8    2
       20    3   28    4    6  1.8    2
       21    3   28    4    1  2.8    4
       22    3   28    4    6  1.8    4
       23    3   38    4    5  2.8    2
       24    3   27    4    1  1.8    4
       25    1   27    2    .  2.8    4

Demi kemudahan, Anda dapat memasukkan keluaran dari `readtable()` ke
dalam sebuah daftar (*list*).


\>Table={{readtable("table.dat",ctok=ctok)}};


Dengan menggunakan kolom token yang sama dan token yang dibaca dari
berkas, kita dapat mencetak tabel tersebut. Kita dapat menentukan
`ctok`, `tok`, dan sebagainya, atau menggunakan daftar `Table`.


\>writetable(Table,ctok=ctok,wc=5);


     Person  Sex  Age Titanic Evaluation  Tip Problem
          1    m   30       n          .  1.8       n
          2    f   23       y          g  1.8       n
          3    f   26       y          g  1.8       y
          4    m   33       n          .  2.8       n
          5    m   37       n          .  1.8       n
          6    m   28       y          g  2.8       y
          7    f   31       y         vg  2.8       n
          8    m   23       n          .  0.8       n
          9    f   24       y         vg  1.8       y
         10    m   26       n          .  1.8       n
         11    f   23       y         vg  1.8       y
         12    m   32       y          g  1.8       n
         13    m   29       y         vg  1.8       y
         14    f   25       y          g  1.8       y
         15    f   31       y          g  0.8       n
         16    m   26       y          g  2.8       n
         17    m   37       n          .  3.8       n
         18    m   38       y          g    .       n
         19    f   29       n          .  3.8       n
         20    f   28       y         vg  1.8       n
         21    f   28       y          m  2.8       y
         22    f   28       y         vg  1.8       y
         23    f   38       y          g  2.8       n
         24    f   27       y          m  1.8       y
         25    m   27       n          .  2.8       y

Fungsi `tablecol()` mengembalikan nilai-nilai dari kolom-kolom tabel
dengan melewati baris mana pun yang memiliki nilai `NAN` (tanda `"."`
di dalam berkas), serta mengembalikan indeks dari kolom-kolom yang
memuat nilai-nilai tersebut.


\>{c,i}=tablecol(MT,[5,6]);


Kita dapat menggunakan ini untuk mengekstrak kolom-kolom dari tabel
tersebut guna membuat tabel baru.


\>j=[1,5,6]; writetable(MT[i,j],labc=hd[j],ctok=[2],tok=tok)


        Person Evaluation       Tip
             2          g       1.8
             3          g       1.8
             6          g       2.8
             7         vg       2.8
             9         vg       1.8
            11         vg       1.8
            12          g       1.8
            13         vg       1.8
            14          g       1.8
            15          g       0.8
            16          g       2.8
            20         vg       1.8
            21          m       2.8
            22         vg       1.8
            23          g       2.8
            24          m       1.8

Tentu saja, dalam kasus ini kita perlu mengekstrak tabelnya itu
sendiri dari daftar `Table`.


\>MT=Table[1];


Tentu saja, kita juga dapat menggunakannya untuk menentukan nilai
rata-rata dari suatu kolom atau nilai statistik lainnya.


\>mean(tablecol(MT,6))


    2.175

Fungsi `getstatistics()` mengembalikan elemen-elemen di dalam sebuah
vektor beserta jumlah kemunculannya. Kita menerapkannya pada nilai
`"m"` dan `"f"` di kolom kedua pada tabel kita.


\>{xu,count}=getstatistics(tablecol(MT,2)); xu, count,


    [1,  3]
    [12,  13]

Kita dapat mencetak hasilnya ke dalam sebuah tabel baru.


\>writetable(count',labr=tok[xu])


             m        12
             f        13

Fungsi `selecttable()` mengembalikan sebuah tabel baru berisi
nilai-nilai pada satu kolom yang dipilih berdasarkan vektor indeks.
Pertama-tama, kita mencari indeks dari dua nilai kita di dalam tabel
token.


\>v:=indexof(tok,["g","vg"])


    [5,  6]

Sekarang kita dapat memilih baris-baris pada tabel yang memiliki salah
satu nilai di dalam `v` pada baris ke-5 mereka.


\>MT1:=MT[selectrows(MT,5,v)]; i:=sortedrows(MT1,5);


Sekarang kita dapat mencetak tabel tersebut dengan nilai-nilai pada
kolom ke-5 yang telah diekstrak dan diurutkan.


\>writetable(MT1[i],labc=hd,ctok=ctok,tok=tok,wc=7);


     Person    Sex    Age Titanic Evaluation    Tip Problem
          2      f     23       y          g    1.8       n
          3      f     26       y          g    1.8       y
          6      m     28       y          g    2.8       y
         18      m     38       y          g      .       n
         16      m     26       y          g    2.8       n
         15      f     31       y          g    0.8       n
         12      m     32       y          g    1.8       n
         23      f     38       y          g    2.8       n
         14      f     25       y          g    1.8       y
          9      f     24       y         vg    1.8       y
          7      f     31       y         vg    2.8       n
         20      f     28       y         vg    1.8       n
         22      f     28       y         vg    1.8       y
         13      m     29       y         vg    1.8       y
         11      f     23       y         vg    1.8       y

Untuk statistik berikutnya, kita ingin menghubungkan dua kolom dari
tabel. Jadi, kita mengekstrak kolom ke-2 dan ke-4 lalu mengurutkan
tabel tersebut.


\>i=sortedrows(MT,[2,4]);  ...  
\>     writetable(tablecol(MT[i],[2,4])',ctok=[1,2],tok=tok)


             m         n
             m         n
             m         n
             m         n
             m         n
             m         n
             m         n
             m         y
             m         y
             m         y
             m         y
             m         y
             f         n
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y

Dengan getstatistics(), kita juga dapat menghubungkan jumlah
kemunculan pada dua kolom tabel satu sama lain.


\>MT24=tablecol(MT,[2,4]); ...  
\>   {xu1,xu2,count}=getstatistics(MT24[1],MT24[2]); ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2])


                       n         y
             m         7         5
             f         1        12

Sebuah tabel dapat ditulis ke dalam sebuah berkas.


\>filename="test.dat"; ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2],file=filename);


Kemudian kita dapat membaca kembali tabel tersebut dari berkas.


\>{MT2,hd,tok2,hdr}=readtable(filename,\>clabs,\>rlabs); ...  
\>   writetable(MT2,labr=hdr,labc=hd)


                       n         y
             m         7         5
             f         1        12

Dan hapus berkas tersebut.


\>fileremove(filename);


# Distribusi

Dengan plot2d, ada metode yang sangat mudah untuk memplot distribusi
dari data eksperimen.


\>p=normal(1,1000); //1000 random normal-distributed sample p

\>plot2d(p,distribution=20,style="\\/"); // plot the random sample p

\>plot2d("qnormal(x,0,1)",add=1): // add the standard normal distribution plot


![images/EMT4Statistika-004.png](images/EMT4Statistika-004.png)

Harap perhatikan perbedaan antara plot batang (sampel) dan kurva
normal (distribusi sebenarnya). Masukkan kembali ketiga perintah
tersebut untuk melihat hasil *sampling* yang lain.


Berikut adalah perbandingan dari 10 simulasi yang masing-masing
terdiri dari 1000 nilai berdistribusi normal menggunakan apa yang
disebut *box plot*. Plot ini menampilkan median, kuartil 25% dan 75%,
nilai minimum dan maksimum, serta *outlier* (pencilan).


\>p=normal(10,1000); boxplot(p):


![images/EMT4Statistika-005.png](images/EMT4Statistika-005.png)

Untuk menghasilkan bilangan bulat acak, Euler memiliki `intrandom`.
Mari kita simulasikan lemparan dadu dan plot distribusinya.


Kita menggunakan fungsi `getmultiplicities(v,x)`, yang menghitung
seberapa sering elemen-elemen pada `v` muncul di dalam `x`. Kemudian
kita memplot hasilnya menggunakan `columnsplot()`.


\>k=intrandom(1,6000,6);  ...  
\>   columnsplot(getmultiplicities(1:6,k));  ...  
\>   ygrid(1000,color=red):


![images/EMT4Statistika-006.png](images/EMT4Statistika-006.png)

Sementara `intrandom(n,m,k)` mengembalikan bilangan bulat
terdistribusi seragam dari 1 hingga `k`, kita dapat menggunakan
distribusi bilangan bulat lainnya yang diberikan dengan `randpint()`.


Pada contoh berikut, probabilitas untuk 1, 2, dan 3 masing-masing
adalah 0,4, 0,1, dan 0,5.


\>randpint(1,1000,[0.4,0.1,0.5]); getmultiplicities(1:3,%)


    [378,  102,  520]

Euler dapat menghasilkan nilai acak dari lebih banyak distribusi.
Silakan lihat pada referensi.


Misalnya, kita mencoba distribusi eksponensial. Variabel acak kontinu
X dikatakan memiliki distribusi eksponensial jika fungsi kerapatan
peluangnya (PDF) diberikan oleh


$$f_X(x)=\lambda e^{-\lambda x},\quad x>0,\quad \lambda>0,$$dengan parameter


$$\lambda=\frac{1}{\mu},\quad \mu \text{ adalah rata-rata, dan dinotasikan dengan } X \sim \text{Exponential}(\lambda).$$

```[cite: 11, 55]


\>plot2d(randexponential(1,1000,2),\>distribution):


![images/EMT4Statistika-009.png](images/EMT4Statistika-009.png)

Untuk banyak distribusi, Euler dapat menghitung fungsi distribusi dan
inversnya.


\>plot2d("normaldis",-4,4): 


![images/EMT4Statistika-010.png](images/EMT4Statistika-010.png)

Berikut adalah salah satu cara untuk menggambar plot kuantil.


\>plot2d("qnormal(x,1,1.5)",-4,6);  ...  
\>   plot2d("qnormal(x,1,1.5)",a=2,b=5,\>add,\>filled):


![images/EMT4Statistika-011.png](images/EMT4Statistika-011.png)

$$\text{normaldis(x,m,d)}=\int_{-\infty}^x \frac{1}{d\sqrt{2\pi}}e^{-\frac{1}{2}(\frac{t-m}{d})^2}\ dt.$$

Peluang untuk berada di area hijau adalah sebagai berikut.


\>normaldis(5,1,1.5)-normaldis(2,1,1.5)


    0.248662156979

Hal ini dapat dihitung secara numerik dengan integral berikut.


$$\int_2^5 \frac{1}{1.5\sqrt{2\pi}}e^{-\frac{1}{2}(\frac{x-1}{1.5})^2}\ dx.$$\>gauss("qnormal(x,1,1.5)",2,5)


    0.248662156979

Mari kita bandingkan distribusi binomial dengan distribusi normal yang
memiliki rata-rata dan simpangan baku yang sama. Fungsi invbindis()
menyelesaikan interpolasi linear di antara nilai-nilai bilangan
bulat.terpolation between integer values.


\>invbindis(0.95,1000,0.5), invnormaldis(0.95,500,0.5\*sqrt(1000))


    525.516721219
    526.007419394

Fungsi qdis() adalah densitas dari distribusi chi-kuadrat. Seperti
biasa, Euler memetakan vektor ke fungsi ini. Dengan demikian kita
mendapatkan plot dari semua distribusi chi-kuadrat dengan derajat 5
sampai 30 dengan mudah melalui cara berikut.


\>plot2d("qchidis(x,(5:5:50)')",0,50):


![images/EMT4Statistika-014.png](images/EMT4Statistika-014.png)

Euler memiliki fungsi yang akurat untuk mengevaluasi distribusi. Mari
kita periksa chidis() dengan sebuah integral.


Penamaannya diupayakan konsisten. Misalnya,


* 
distribusi chi-kuadrat adalah chidis(),

* 
fungsi inversnya adalah invchidis(),

* 
densitasnya adalah qchidis().


Komplemen dari distribusi (ekor atas) adalah chicdis().


\>chidis(1.5,2), integrate("qchidis(x,2)",0,1.5)


    0.527633447259
    0.527633447259

# Distribusi Diskrit

Untuk mendefinisikan distribusi diskrit Anda sendiri, Anda dapat
menggunakan metode berikut.


Pertama kita atur fungsi distribusinya.


\>wd = 0|((1:6)+[-0.01,0.01,0,0,0,0])/6


    [0,  0.165,  0.335,  0.5,  0.666667,  0.833333,  1]

Artinya adalah dengan peluang wd[i+1]-wd[i] kita menghasilkan nilai
acak i.


Hal ini hampir menyerupai distribusi seragam. Mari kita definisikan
pembangkit bilangan acak untuk hal ini. Fungsi find(v,x) mencari nilai
x di dalam vektor v. Fungsi ini juga berlaku untuk vektor x.


\>function wrongdice (n,m) := find(wd,random(n,m))


Galatnya begitu halus sehingga kita baru melihatnya dengan sangat
banyak iterasi.


\>columnsplot(getmultiplicities(1:6,wrongdice(1,1000000))):


![images/EMT4Statistika-015.png](images/EMT4Statistika-015.png)

Berikut adalah fungsi sederhana untuk memeriksa distribusi seragam
dari nilai-nilai 1...K di dalam v. Kita menerima hasilnya jika untuk
semua frekuensi


$$\left|f_i-\frac{1}{K}\right| < \frac{\delta}{\sqrt{n}}.$$\>function checkrandom (v, delta=1) ...


      K=max(v); n=cols(v);
      fr=getfrequencies(v,1:K);
      return max(fr/n-1/K)<delta/sqrt(n);
      endfunction
</pre>
Memang benar fungsi tersebut menolak distribusi seragam.


\>checkrandom(wrongdice(1,1000000))


    0

Dan fungsi tersebut menerima pembangkit bilangan acak bawaan.


\>checkrandom(intrandom(1,1000000,6))


    1

Kita dapat menghitung distribusi binomial. Pertama terdapat
binomialsum(), yang mengembalikan peluang terjadinya i keberhasilan
atau kurang dari n percobaan.


\>bindis(410,1000,0.4)


    0.751401349654

Fungsi invers Beta digunakan untuk menghitung selang kepercayaan
Clopper-Pearson bagi parameter p. Tingkat bawaannya adalah alpha.


Arti dari selang ini adalah jika p berada di luar selang tersebut,
hasil yang teramati sebesar 410 dari 1000 merupakan kejadian yang
jarang.


\>clopperpearson(410,1000)


    [0.37932,  0.441212]

Perintah-perintah berikut adalah cara langsung untuk mendapatkan hasil
di atas. Namun untuk n yang besar, penjumlahan langsung tidak akurat
dan lambat.


\>p=0.4; i=0:410; n=1000; sum(bin(n,i)\*p^i\*(1-p)^(n-i))


    0.751401349655

Omong-omong, invbinsum() menghitung invers dari binomialsum().


\>invbindis(0.75,1000,0.4)


    409.932733047

Dalam permainan Bridge, kita mengasumsikan terdapat 5 kartu tersisa
(dari 52 kartu) di dalam dua tangan (26 kartu). Mari kita hitung
peluang terjadinya pembagian yang lebih buruk daripada 3:2 (misalnya
0:5, 1:4, 4:1, atau 5:0).


\>2\*hypergeomsum(1,5,13,26)


    0.321739130435

Terdapat juga simulasi dari distribusi multinomial.


\>randmultinomial(10,1000,[0.4,0.1,0.5])


              381           100           519 
              376            91           533 
              417            80           503 
              440            94           466 
              406           112           482 
              408            94           498 
              395           107           498 
              399            96           505 
              428            87           485 
              400            99           501 

# Plotting Data

Untuk memplot data, kita mencoba hasil pemilihan umum Jerman sejak
tahun 1990, yang diukur berdasarkan jumlah kursi.


\>BW := [ ...  
\>   1990,662,319,239,79,8,17; ...  
\>   1994,672,294,252,47,49,30; ...  
\>   1998,669,245,298,43,47,36; ...  
\>   2002,603,248,251,47,55,2; ...  
\>   2005,614,226,222,61,51,54; ...  
\>   2009,622,239,146,93,68,76; ...  
\>   2013,631,311,193,0,63,64];


Untuk partai-partai tersebut, kita menggunakan untaian nama.


\>P:=["CDU/CSU","SPD","FDP","Gr","Li"];


Mari kita cetak persentasenya dengan rapi.


Pertama kita mengekstrak kolom-kolom yang diperlukan. Kolom 3 hingga 7
adalah kursi masing-masing partai, dan kolom 2 adalah jumlah total
kursi. Kolom 1 adalah tahun pemilihan umum.


\>BT:=BW[,3:7]; BT:=BT/sum(BT); YT:=BW[,1]';


Kemudian kita mencetak statistik tersebut dalam bentuk tabel. Kita
menggunakan nama-nama sebagai judul kolom, dan tahun-tahun sebagai
judul baris. Lebar bawaan untuk kolom adalah `wc=10`, tetapi kita
lebih memilih keluaran yang lebih padat. Kolom-kolom akan diperlebar
untuk menyesuaikan label kolom, jika diperlukan.


\>writetable(BT\*100,wc=6,dc=0,\>fixed,labc=P,labr=YT)


           CDU/CSU   SPD   FDP    Gr    Li
      1990      48    36    12     1     3
      1994      44    38     7     7     4
      1998      37    45     6     7     5
      2002      41    42     8     9     0
      2005      37    36    10     8     9
      2009      38    23    15    11    12
      2013      49    31     0    10    10

Perkalian matriks berikut mengekstrak jumlah persentase dari dua
partai besar, yang menunjukkan bahwa partai-partai kecil telah
memperoleh pijakan di parlemen hingga tahun 2009.


\>BT1:=(BT.[1;1;0;0;0])'\*100


    [84.29,  81.25,  81.1659,  82.7529,  72.9642,  61.8971,  79.8732]

Terdapat juga plot statistik sederhana. Kita menggunakannya untuk
menampilkan garis dan titik secara bersamaan. Alternatifnya adalah
memanggil plot2d dua kali dengan &gt;add.


\>statplot(YT,BT1,"b"):


![images/EMT4Statistika-017.png](images/EMT4Statistika-017.png)

Definisikan beberapa warna untuk setiap partai.


\>CP:=[rgb(0.5,0.5,0.5),red,yellow,green,rgb(0.8,0,0)];


Sekarang kita dapat memplot hasil pemilihan umum tahun 2009 dan
perubahannya ke dalam satu plot menggunakan `figure`. Kita dapat
menambahkan vektor kolom ke setiap plot.


\>figure(2,1);  ...  
\>   figure(1); columnsplot(BW[6,3:7],P,color=CP); ...  
\>   figure(2); columnsplot(BW[6,3:7]-BW[5,3:7],P,color=CP);  ...  
\>   figure(0):


![images/EMT4Statistika-018.png](images/EMT4Statistika-018.png)

Plot data menggabungkan baris-baris dari data statistik ke dalam satu
plot.


\>J:=BW[,1]'; DP:=BW[,3:7]'; ...  
\>   dataplot(YT,BT',color=CP);  ...  
\>   labelbox(P,colors=CP,styles="[]",\>points,w=0.2,x=0.3,y=0.4):


![images/EMT4Statistika-019.png](images/EMT4Statistika-019.png)

Plot kolom 3D menampilkan baris-baris dari data statistik dalam bentuk
kolom. Kita memberikan label untuk baris dan kolom. `angle` adalah
sudut pandang.


\>columnsplot3d(BT,scols=P,srows=YT, ...  
\>     angle=30°,ccols=CP):


![images/EMT4Statistika-020.png](images/EMT4Statistika-020.png)

Representasi lainnya adalah plot mosaik. Perhatikan bahwa kolom-kolom
pada plot mewakili kolom-kolom dari matriks di sini. Karena panjang
label CDU/CSU, kita mengambil jendela yang lebih kecil dari biasanya.


\>shrinkwindow(\>smaller);  ...  
\>   mosaicplot(BT',srows=YT,scols=P,color=CP,style="#"); ...  
\>   shrinkwindow():


![images/EMT4Statistika-021.png](images/EMT4Statistika-021.png)

Kita juga dapat membuat diagram lingkaran. Karena warna hitam dan
kuning membentuk koalisi, kita menyusun ulang elemen-elemennya.


\>i=[1,3,5,4,2]; piechart(BW[6,3:7][i],color=CP[i],lab=P[i]):


![images/EMT4Statistika-022.png](images/EMT4Statistika-022.png)

Berikut adalah jenis plot lainnya.


\>starplot(normal(1,10)+4,lab=1:10,\>rays):


![images/EMT4Statistika-023.png](images/EMT4Statistika-023.png)

Beberapa plot pada `plot2d` sangat baik untuk statistika. Berikut
adalah plot impuls dari data acak, yang berdistribusi seragam pada
`[0,1]`.


\>plot2d(makeimpulse(1:10,random(1,10)),\>bar):


![images/EMT4Statistika-024.png](images/EMT4Statistika-024.png)

Namun untuk data yang berdistribusi eksponensial, kita mungkin
memerlukan plot logaritmik.


\>logimpulseplot(1:10,-log(random(1,10))\*10):


![images/EMT4Statistika-025.png](images/EMT4Statistika-025.png)

Fungsi `columnsplot()` lebih mudah digunakan, karena hanya memerlukan
sebuah vektor nilai. Selain itu, fungsi ini dapat mengatur labelnya
sesuai keinginan kita, seperti yang sudah kita demonstrasikan
sebelumnya dalam tutorial ini.


Berikut adalah aplikasi lainnya, di mana kita menghitung jumlah
karakter dalam sebuah kalimat dan memplot statistiknya.


\>v=strtochar("the quick brown fox jumps over the lazy dog"); ...  
\>   w=ascii("a"):ascii("z"); x=getmultiplicities(w,v); ...  
\>   cw=[]; for k=w; cw=cw|char(k); end; ...  
\>   columnsplot(x,lab=cw,width=0.05):


![images/EMT4Statistika-026.png](images/EMT4Statistika-026.png)

Kita juga dapat mengatur sumbu secara manual.


\>n=10; p=0.4; i=0:n; x=bin(n,i)\*p^i\*(1-p)^(n-i); ...  
\>   columnsplot(x,lab=i,width=0.05,<frame,<grid); ...  
\>   yaxis(0,0:0.1:1,style="-\>",\>left); xaxis(0,style="."); ...  
\>   label("p",0,0.25), label("i",11,0); ...  
\>   textbox(["Binomial distribution","with p=0.4"]):


![images/EMT4Statistika-027.png](images/EMT4Statistika-027.png)

Berikut adalah salah satu cara untuk memplot frekuensi angka-angka di
dalam sebuah vektor.


Kita membuat sebuah vektor berisi bilangan bulat acak dari 1 hingga 6.


\>v:=intrandom(1,10,10)


    [8,  5,  8,  8,  6,  8,  8,  3,  5,  5]

Kemudian ekstrak angka-angka unik di dalam `v`.


\>vu:=unique(v)


    [3,  5,  6,  8]

Dan plot frekuensi tersebut dalam sebuah plot kolom.


\>columnsplot(getmultiplicities(vu,v),lab=vu,style="/"):


![images/EMT4Statistika-028.png](images/EMT4Statistika-028.png)

Kita ingin mendemonstrasikan fungsi-fungsi untuk distribusi empiris
dari nilai-nilai.


\>x=normal(1,20);


Fungsi empdist(x,vs) memerlukan larik nilai yang sudah terurut. Jadi
kita harus mengurutkan x sebelum dapat menggunakannya.


\>xs=sort(x);


Kemudian kita memplot distribusi empiris dan beberapa batang densitas
ke dalam satu plot. Alih-alih plot batang untuk distribusinya, kali
ini kita menggunakan plot gigi gergaji.


\>figure(2,1); ...  
\>   figure(1); plot2d("empdist",-4,4;xs); ...  
\>   figure(2); plot2d(histo(x,v=-4:0.2:4,<bar));  ...  
\>   figure(0):


![images/EMT4Statistika-029.png](images/EMT4Statistika-029.png)

Plot sebar mudah dibuat di Euler dengan plot titik yang biasa. Grafik
berikut menunjukkan bahwa X dan X+Y jelas berkorelasi positif.


\>x=normal(1,100); plot2d(x,x+rotright(x),\>points,style=".."):


![images/EMT4Statistika-030.png](images/EMT4Statistika-030.png)

Sering kali, kita ingin membandingkan dua sampel dari distribusi yang
berbeda. Hal ini dapat dilakukan dengan plot kuantil-kuantil.


Sebagai uji coba, kita mencoba distribusi student-t dan distribusi
eksponensial.


\>x=randt(1,1000,5); y=randnormal(1,1000,mean(x),dev(x)); ...  
\>   plot2d("x",r=6,style="--",yl="normal",xl="student-t",\>vertical); ...  
\>   plot2d(sort(x),sort(y),\>points,color=red,style="x",\>add):


![images/EMT4Statistika-031.png](images/EMT4Statistika-031.png)

Plot tersebut dengan jelas menunjukkan bahwa nilai-nilai yang
berdistribusi normal cenderung lebih kecil di ujung-ujung ekstrem.


Jika kita memiliki dua distribusi dengan ukuran yang berbeda, kita
dapat memperluas yang lebih kecil atau memperkecil yang lebih besar.
Fungsi berikut cocok untuk keduanya. Fungsi ini mengambil nilai-nilai
median dengan persentase antara 0 dan 1.


\>function medianexpand (x,n) := median(x,p=linspace(0,1,n-1));


Mari kita bandingkan dua distribusi yang sama.


\>x=random(1000); y=random(400); ...  
\>   plot2d("x",0,1,style="--"); ...  
\>   plot2d(sort(medianexpand(x,400)),sort(y),\>points,color=red,style="x",\>add):


![images/EMT4Statistika-032.png](images/EMT4Statistika-032.png)

# Regresi dan Korelasi

Regresi linier dapat dilakukan dengan fungsi polyfit() atau berbagai
fungsi fit lainnya.


Sebagai permulaan, kita mencari garis regresi untuk data univariat
dengan polyfit(x,y,1).


\>x=1:10; y=[2,3,1,5,6,3,7,8,9,8]; writetable(x'|y',labc=["x","y"])


             x         y
             1         2
             2         3
             3         1
             4         5
             5         6
             6         3
             7         7
             8         8
             9         9
            10         8

Kita ingin membandingkan fit tak-terbobot dan terbobot. Pertama,
koefisien dari fit linier.


\>p=polyfit(x,y,1)


    [0.733333,  0.812121]

Sekarang koefisien dengan bobot yang menekankan nilai-nilai terakhir.


\>w &= "exp(-(x-10)^2/10)"; pw=polyfit(x,y,1,w=w(x))


    [4.71566,  0.38319]

Kita menggabungkan semuanya ke dalam satu plot untuk titik-titik data
dan garis-garis regresi, serta untuk bobot yang digunakan.


\>figure(2,1);  ...  
\>   figure(1); statplot(x,y,"b",xl="Regression"); ...  
\>     plot2d("evalpoly(x,p)",\>add,color=blue,style="--"); ...  
\>     plot2d("evalpoly(x,pw)",5,10,\>add,color=red,style="--"); ...  
\>   figure(2); plot2d(w,1,10,\>filled,style="/",fillcolor=red,xl=w); ...  
\>   figure(0):


![images/EMT4Statistika-033.png](images/EMT4Statistika-033.png)

Untuk contoh lainnya, kita membaca survei siswa—usia mereka, usia
orang tua mereka, dan jumlah saudara kandung—dari sebuah berkas.


Tabel ini memuat "m" dan "f" di kolom kedua. Kita menggunakan variabel
tok2 untuk mengatur padanan terjemahan yang tepat alih-alih membiarkan
readtable() mengumpulkan terjemahannya sendiri.


\>{MS,hd}:=readtable("table1.dat",tok2:=["m","f"]);  ...  
\>   writetable(MS,labc=hd,tok2:=["m","f"]);


        Person       Sex       Age    Mother    Father  Siblings
             1         m        29        58        61         1
             2         f        26        53        54         2
             3         m        24        49        55         1
             4         f        25        56        63         3
             5         f        25        49        53         0
             6         f        23        55        55         2
             7         m        23        48        54         2
             8         m        27        56        58         1
             9         m        25        57        59         1
            10         m        24        50        54         1
            11         f        26        61        65         1
            12         m        24        50        52         1
            13         m        29        54        56         1
            14         m        28        48        51         2
            15         f        23        52        52         1
            16         m        24        45        57         1
            17         f        24        59        63         0
            18         f        23        52        55         1
            19         m        24        54        61         2
            20         f        23        54        55         1

How do the ages depend on each other? A first impression comes from a pairwise scatterplot.


\>scatterplots(tablecol(MS,3:5),hd[3:5]):


![images/EMT4Statistika-034.png](images/EMT4Statistika-034.png)

Sudah jelas bahwa usia ayah dan usia ibu saling bergantung satu sama
lain. Mari kita tentukan dan plot garis regresinya.


\>cs:=MS[,4:5]'; ps:=polyfit(cs[1],cs[2],1)


    [17.3789,  0.740964]

Ini jelas merupakan model yang salah. Garis regresinya seharusnya
s=17+0.74t, dengan t adalah usia ibu dan s adalah usia ayah. Selisih
usia mungkin sedikit bergantung pada usia, tetapi tidak sebanyak itu.


Sebaliknya, kita menduga ada fungsi seperti s=a+t. Maka a adalah
rata-rata dari s-t. Itu adalah rata-rata selisih usia antara ayah dan
ibu.


\>da:=mean(cs[2]-cs[1])


    3.65

Mari kita plotkan ini ke dalam satu plot sebar.


\>plot2d(cs[1],cs[2],\>points);  ...  
\>   plot2d("evalpoly(x,ps)",color=red,style=".",\>add);  ...  
\>   plot2d("x+da",color=blue,\>add):


![images/EMT4Statistika-035.png](images/EMT4Statistika-035.png)

Berikut adalah plot kotak dari kedua usia tersebut. Ini hanya
menunjukkan bahwa kedua usia tersebut berbeda.


\>boxplot(cs,["mothers","fathers"]):


![images/EMT4Statistika-036.png](images/EMT4Statistika-036.png)

Menariknya, selisih pada median tidak sebesar selisih pada rata-rata.


\>median(cs[2])-median(cs[1])


    1.5

Koefisien korelasi menunjukkan adanya korelasi positif.


\>correl(cs[1],cs[2])


    0.7588307236

Korelasi peringkat merupakan ukuran kesamaan urutan pada kedua vektor.
Nilainya juga cukup positif.


\>rankcorrel(cs[1],cs[2])


    0.758925292358

# Membuat Fungsi Baru

Tentu saja, bahasa EMT dapat digunakan untuk memprogram fungsi-fungsi
baru. Misalnya, kita mendefinisikan fungsi kemencengan (skewness).


$$\text{sk}(x) = \dfrac{\sqrt{n} \sum_i (x_i-m)^3}{\left(\sum_i (x_i-m)^2\right)^{3/2}}$$dengan m adalah rata-rata dari x.


\>function skew (x:vector) ...


    m=mean(x);
    return sqrt(cols(x))*sum((x-m)^3)/(sum((x-m)^2))^(3/2);
    endfunction
</pre>
Seperti yang terlihat, kita dapat dengan mudah menggunakan bahasa
matriks untuk mendapatkan implementasi yang sangat singkat dan
efisien. Mari kita coba fungsi ini.


\>data=normal(20); skew(normal(10))


    -0.198710316203

Berikut adalah fungsi lainnya, yang disebut koefisien kemencengan
Pearson.


\>function skew1 (x) := 3\*(mean(x)-median(x))/dev(x)

\>skew1(data)


    -0.0801873249135

# Simulasi Monte Carlo

Euler dapat digunakan untuk mensimulasikan kejadian acak. Kita sudah
melihat contoh-contoh sederhana di atas. Berikut adalah contoh
lainnya, yang mensimulasikan 1000 kali lemparan 3 dadu, lalu
menanyakan distribusi dari jumlahnya.


\>ds:=sum(intrandom(1000,3,6))';  fs=getmultiplicities(3:18,ds)


    [5,  17,  35,  44,  75,  97,  114,  116,  143,  116,  104,  53,  40,
    22,  13,  6]

Kita sekarang dapat memplotkan ini.


\>columnsplot(fs,lab=3:18):


![images/EMT4Statistika-038.png](images/EMT4Statistika-038.png)

Menentukan distribusi yang diharapkan tidaklah begitu mudah. Kita
menggunakan rekursi tingkat lanjut untuk keperluan ini.


Fungsi berikut menghitung banyaknya cara bilangan $k$ dapat
direpresentasikan sebagai jumlah dari $n$ bilangan dalam rentang $1$
hingga $m$. Fungsi ini bekerja secara rekursif dengan cara yang jelas.


\>function map countways (k; n, m) ...


      if n==1 then return k>=1 && k<=m
      else
        sum=0; 
        loop 1 to m; sum=sum+countways(k-#,n-1,m); end;
        return sum;
      end;
    endfunction
</pre>
Berikut adalah hasilnya untuk tiga kali lemparan dadu.


\>countways(5:25,5,5)


    [1,  5,  15,  35,  70,  121,  185,  255,  320,  365,  381,  365,  320,
    255,  185,  121,  70,  35,  15,  5,  1]

\>cw=countways(3:18,3,6)


    [1,  3,  6,  10,  15,  21,  25,  27,  27,  25,  21,  15,  10,  6,  3,
    1]

Kita menambahkan nilai harapan ke dalam plot.


\>plot2d(cw/6^3\*1000,\>add); plot2d(cw/6^3\*1000,\>points,\>add):


![images/EMT4Statistika-039.png](images/EMT4Statistika-039.png)

Untuk simulasi lainnya, simpangan dari nilai rata-rata dari n variabel
acak berdistribusi normal 0-1 adalah 1/sqrt(n).


\>longformat; 1/sqrt(10)


    0.316227766017

Mari kita periksa hal ini dengan sebuah simulasi. Kita membangkitkan
10000 kali 10 vektor acak.


\>M=normal(10000,10); dev(mean(M)')


    0.319493614817

\>plot2d(mean(M)',\>distribution):


![images/EMT4Statistika-040.png](images/EMT4Statistika-040.png)

Median dari 10 bilangan acak berdistribusi normal 0-1 memiliki
simpangan yang lebih besar.


\>dev(median(M)')


    0.374460271535

Karena kita dapat dengan mudah membangkitkan jalan acak (random
walks), kita dapat mensimulasikan proses Wiener. Kita mengambil 1000
langkah dari 1000 proses. Kita kemudian memplotkan simpangan baku dan
rata-rata dari langkah ke-n dari proses-proses ini bersama dengan
nilai harapannya berwarna merah.


\>n=1000; m=1000; M=cumsum(normal(n,m)/sqrt(m)); ...  
\>   t=(1:n)/n; figure(2,1); ...  
\>   figure(1); plot2d(t,mean(M')'); plot2d(t,0,color=red,\>add); ...  
\>   figure(2); plot2d(t,dev(M')'); plot2d(t,sqrt(t),color=red,\>add); ...  
\>   figure(0):


![images/EMT4Statistika-041.png](images/EMT4Statistika-041.png)

# Uji Statistik (Tests)

Uji statistik merupakan alat yang penting dalam statistika. Di dalam
Euler, banyak uji yang sudah diimplementasikan. Semua uji ini
mengembalikan galat (error) yang kita terima jika kita menolak
hipotesis nol.


Sebagai contoh, kita menguji lemparan dadu terhadap distribusi seragam
(uniform distribution). Pada 600 lemparan, kita memperoleh nilai-nilai
berikut, yang kita masukkan ke dalam uji chi-kuadrat (chi-square
test).


\>chitest([90,103,114,101,103,89],dup(100,6)')


    0.498830517952

Uji chi-kuadrat juga memiliki mode yang menggunakan simulasi Monte
Carlo untuk menguji statistiknya. Hasilnya seharusnya hampir sama.
Parameter &gt;p menginterpretasikan vektor y sebagai vektor probabilitas.


\>chitest([90,103,114,101,103,89],dup(1/6,6)',\>p,\>montecarlo)


    0.526

Galat ini terlalu besar. Jadi kita tidak dapat menolak distribusi
seragam. Hal ini tidak membuktikan bahwa dadu kita adil. Namun, kita
tidak dapat menolak hipotesis kita.


Selanjutnya kita membangkitkan 1000 lemparan dadu menggunakan
pembangkit bilangan acak, dan melakukan uji yang sama.


\>n=1000; t=random([1,n\*6]); chitest(count(t\*6,6),dup(n,6)')


    0.528028118442

Mari kita uji untuk nilai rata-rata 100 dengan uji-t (t-test).


\>s=200+normal([1,100])\*10; ...  
\>   ttest(mean(s),dev(s),100,200)


    0.0218365848476

Fungsi ttest() membutuhkan nilai rata-rata, simpangan, jumlah data,
serta nilai rata-rata yang akan diuji.


Sekarang mari kita periksa dua pengukuran untuk rata-rata yang sama.
Kita menolak hipotesis bahwa keduanya memiliki rata-rata yang sama
jika hasilnya kurang dari 0,05.


\>tcomparedata(normal(1,10),normal(1,10))


    0.38722000942

Jika kita menambahkan bias ke salah satu distribusi, kita akan
mendapatkan lebih banyak penolakan. Ulangi simulasi ini beberapa kali
untuk melihat efeknya.


\>tcomparedata(normal(1,10),normal(1,10)+2)


    5.60009101758e-07

Pada contoh berikutnya, kita membangkitkan 20 lemparan dadu acak
sebanyak 100 kali dan menghitung banyaknya angka satu di dalamnya.
Rata-rata harus ada 20/6=3,3 angka satu.


\>R=random(100,20); R=sum(R\*6<=1)'; mean(R)


    3.28

Sekarang kita membandingkan banyaknya angka satu dengan distribusi
binomial. Pertama, kita memplotkan distribusi dari banyaknya angka
satu.


\>plot2d(R,distribution=max(R)+1,even=1,style="\\/"):


![images/EMT4Statistika-042.png](images/EMT4Statistika-042.png)

\>t=count(R,21);


Kemudian kita menghitung nilai-nilai harapannya.


\>n=0:20; b=bin(20,n)\*(1/6)^n\*(5/6)^(20-n)\*100;


Kita harus mengumpulkan beberapa angka untuk mendapatkan
kategori-kategori yang cukup besar.


\>t1=sum(t[1:2])|t[3:7]|sum(t[8:21]); ...  
\>   b1=sum(b[1:2])|b[3:7]|sum(b[8:21]);


Uji chi-kuadrat menolak hipotesis bahwa distribusi kita merupakan
distribusi binomial, jika hasilnya kurang dari 0,05.


\>chitest(t1,b1)


    0.53921579764

Contoh berikut memuat hasil dari dua kelompok orang (misalnya
laki-laki dan perempuan) yang memilih salah satu dari enam partai.


\>A=[23,37,43,52,64,74;27,39,41,49,63,76];  ...  
\>     writetable(A,wc=6,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m    23    37    43    52    64    74
         f    27    39    41    49    63    76

Kita ingin menguji independensi (kebebasan) pilihan suara terhadap
jenis kelamin. Uji tabel chi-kuadrat melakukan hal ini. Hasilnya jauh
terlalu besar untuk menolak independensi. Jadi, dari data ini kita
tidak dapat mengatakan apakah pilihan suara bergantung pada jenis
kelamin.


\>tabletest(A)


    0.990701632326

Berikut adalah tabel harapan, jika kita mengasumsikan frekuensi
pilihan suara yang teramati.


\>writetable(expectedtable(A),wc=6,dc=1,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m  24.9  37.9  41.9  50.3  63.3  74.7
         f  25.1  38.1  42.1  50.7  63.7  75.3

Kita dapat menghitung koefisien kontingensi terkoreksi (corrected
contingency coefficient). Karena nilainya sangat dekat dengan 0, kita
menyimpulkan bahwa pilihan suara tidak bergantung pada jenis kelamin.


\>contingency(A)


    0.0427225484717

# Beberapa Uji Tambahan (Some More Tests)

Selanjutnya kita menggunakan analisis varians (uji-F / F-test) untuk
menguji tiga sampel data yang berdistribusi normal apakah memiliki
nilai rata-rata yang sama. Metode ini disebut ANOVA (analysis of
variance). Di dalam Euler, fungsi varanalysis() digunakan.


\>x1=[109,111,98,119,91,118,109,99,115,109,94]; mean(x1),


    106.545454545

\>x2=[120,124,115,139,114,110,113,120,117]; mean(x2),


    119.111111111

\>x3=[120,112,115,110,105,134,105,130,121,111]; mean(x3)


    116.3

\>varanalysis(x1,x2,x3)


    0.0138048221371

Ini berarti kita menolak hipotesis bahwa nilai rata-rata ketiganya
sama. Kita melakukannya dengan peluang galat sebesar 1,3%.


Terdapat pula uji median (median test), yang menolak sampel data
dengan distribusi rata-rata yang berbeda dengan menguji median dari
sampel gabungan.


\>a=[56,66,68,49,61,53,45,58,54];

\>b=[72,81,51,73,69,78,59,67,65,71,68,71];

\>mediantest(a,b)


    0.0241724220052

Uji lain untuk kesamaan adalah uji peringkat (rank test). Uji ini jauh
lebih tajam daripada uji median.


\>ranktest(a,b)


    0.00199969612469

Pada contoh berikut, kedua distribusi memiliki rata-rata yang sama.


\>ranktest(random(1,100),random(1,50)\*3-1)


    0.129608141484

Sekarang mari kita coba mensimulasikan dua perlakuan a dan b yang
diterapkan pada orang-orang yang berbeda.


\>a=[8.0,7.4,5.9,9.4,8.6,8.2,7.6,8.1,6.2,8.9];

\>b=[6.8,7.1,6.8,8.3,7.9,7.2,7.4,6.8,6.8,8.1];


Uji tanda menentukan apakah a lebih baik daripada b.


\>signtest(a,b)


    0.0546875

Galat ini terlalu besar. Kita tidak dapat menolak bahwa a sama baiknya
dengan b.


Uji Wilcoxon lebih tajam daripada uji ini, tetapi bergantung pada
nilai kuantitatif dari selisihnya.


\>wilcoxon(a,b)


    0.0296680599405

Mari kita coba dua uji lagi menggunakan deret yang dibangkitkan.


\>wilcoxon(normal(1,20),normal(1,20)-1)


    0.0068706451766

\>wilcoxon(normal(1,20),normal(1,20))


    0.275145971064

# Bilangan Acak

Berikut adalah pengujian untuk pembangkit bilangan acak. Euler
menggunakan pembangkit yang sangat baik, sehingga kita tidak perlu
memperkirakan adanya masalah.


Pertama, kita membangkitkan sepuluh juta bilangan acak pada selang
[0,1].


\>n:=10000000; r:=random(1,n);


Next we count the distances between two numbers less than 0.05.


\>a:=0.05; d:=differences(nonzeros(r<a));


Akhirnya, kita memplot banyaknya kemunculan tiap jarak, lalu
membandingkannya dengan nilai harapan.


\>m=getmultiplicities(1:100,d); plot2d(m); ...  
\>     plot2d("n\*(1-a)^(x-1)\*a^2",color=red,\>add):


![images/EMT4Statistika-043.png](images/EMT4Statistika-043.png)

Bersihkan data tersebut.


\>remvalue n;


# Pengantar bagi Pengguna Proyek R

Jelaslah bahwa EMT tidak bersaing dengan R sebagai paket statistik.
Namun, terdapat banyak prosedur dan fungsi statistik yang juga
tersedia di EMT. Jadi, EMT dapat memenuhi kebutuhan dasar. Lagipula,
EMT dilengkapi dengan paket numerik dan sistem aljabar komputer.


Buku catatan (notebook) ini ditujukan bagi Anda yang sudah familiar
dengan R, tetapi perlu mengetahui perbedaan sintaksis antara EMT dan
R. Kami berupaya memberikan gambaran mengenai hal-hal yang jelas
maupun yang kurang jelas yang perlu Anda ketahui.


Selain itu, kita juga melihat berbagai cara untuk bertukar data di
antara kedua sistem tersebut.


Note that this is a work in progress.


# Sintaksis Dasar

Hal pertama yang Anda pelajari di R adalah membuat vektor. Di EMT,
perbedaan utamanya adalah operator : dapat menerima ukuran langkah
(step size). Selain itu, operator ini memiliki daya ikat yang rendah.


\>n=10; 0:n/20:n-1


    [0,  0.5,  1,  1.5,  2,  2.5,  3,  3.5,  4,  4.5,  5,  5.5,  6,  6.5,
    7,  7.5,  8,  8.5,  9]

Fungsi c() tidak ada. Vektor dapat digunakan untuk menggabungkan
berbagai hal.


Contoh berikut, seperti banyak contoh lainnya, berasal dari "An
Introduction to R" yang disertakan bersama proyek R. Jika Anda membaca
PDF ini, Anda akan menemukan bahwa saya mengikuti alurnya dalam
tutorial ini.


\>x=[10.4, 5.6, 3.1, 6.4, 21.7]; [x,0,x]


    [10.4,  5.6,  3.1,  6.4,  21.7,  0,  10.4,  5.6,  3.1,  6.4,  21.7]

Operator titik dua dengan ukuran langkah pada EMT digantikan oleh
fungsi seq() di R. Kita dapat menulis fungsi ini di EMT.


\>function seq(a,b,c) := a:b:c; ...  
\>   seq(0,-0.1,-1)


    [0,  -0.1,  -0.2,  -0.3,  -0.4,  -0.5,  -0.6,  -0.7,  -0.8,  -0.9,  -1]

Fungsi rep() dari R tidak terdapat di EMT. Untuk masukan berupa
vektor, fungsi tersebut dapat ditulis sebagai berikut.


\>function rep(x:vector,n:index) := flatten(dup(x,n)); ...  
\>   rep(x,2)


    [10.4,  5.6,  3.1,  6.4,  21.7,  10.4,  5.6,  3.1,  6.4,  21.7]

Perhatikan bahwa "=" atau ":=" digunakan untuk penugasan (assignment).
Operator "-&gt;" digunakan untuk satuan di EMT.


\>125km -\> " miles"


    77.6713990297 miles

Operator "&lt;-" untuk penugasan memang menyesatkan, dan bukan ide yang
bagus dari R. Perintah berikut akan membandingkan a dan -4 di EMT.


\>a=2; a<-4


    0

Di R, "a&lt;-4&lt;3" berfungsi, tetapi "a&lt;-4&lt;-3" tidak. Saya juga mengalami
ambiguitas serupa di EMT, tetapi berusaha menghilangkannya sedikit
demi sedikit.


EMT dan R memiliki vektor bertipe boolean. Namun di EMT, angka 0 dan 1
digunakan untuk merepresentasikan salah dan benar. Di R, nilai benar
dan salah tetap dapat digunakan dalam aritmetika biasa sama seperti di
EMT.


\>x<5, %\*x


    [0,  0,  1,  0,  0]
    [0,  0,  3.1,  0,  0]

EMT memunculkan galat (error) atau menghasilkan NAN bergantung pada
tanda (flag) "errors".


\>errors off; 0/0, isNAN(sqrt(-1)), errors on;


    NAN
    1

String sama di R dan EMT. Keduanya berada dalam lokal (*locale*) saat
ini, bukan dalam Unicode.


Di R terdapat paket-paket untuk Unicode. Di EMT, sebuah string dapat
berupa string Unicode. String Unicode dapat diterjemahkan ke pengodean
lokal maupun sebaliknya. Selain itu, `u"..."` dapat memuat entitas
HTML.


\>u"&#169; Ren&eacut; Grothmann"


    Â© RenÃ© Grothmann

Berikut ini mungkin tampil atau tidak tampil dengan benar pada sistem
Anda sebagai huruf A dengan titik dan garis di atasnya. Hal ini
bergantung pada fon yang Anda gunakan.


\>chartoutf([480])


    Ç 

Penggabungan string dilakukan menggunakan "+" atau "|". Hal ini dapat
menyertakan angka, yang akan dicetak sesuai format saat ini.


\>"pi = "+pi


    pi = 3.14159265359

# Pengindeksan

Sebagian besar waktu, hal ini akan bekerja seperti di R.


Namun, EMT akan menafsirkan indeks negatif dari bagian belakang
vektor, sedangkan R menafsirkan `x[-n]` (atau `x[n]` dengan tanda
minus) sebagai `x` tanpa elemen ke-n.


\>x, x[1:3], x[-2]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [10.4,  5.6,  3.1]
    6.4

Perilaku seperti R tersebut dapat dicapai di EMT dengan menggunakan
drop().


\>drop(x,2)


    [10.4,  3.1,  6.4,  21.7]

Vektor logika tidak diperlakukan secara berbeda sebagai indeks di EMT,
berbeda dengan R. Anda perlu mengekstrak elemen yang bukan nol
terlebih dahulu di EMT.


\>x, x\>5, x[nonzeros(x\>5)]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [1,  1,  0,  1,  1]
    [10.4,  5.6,  6.4,  21.7]

Sama seperti di R, vektor indeks dapat memuat pengulangan.


\>x[[1,2,2,1]]


    [10.4,  5.6,  5.6,  10.4]

Namun, nama untuk indeks tidak dimungkinkan di EMT. Untuk paket
statistik, hal ini sering kali diperlukan agar akses ke elemen vektor
menjadi lebih mudah.


Untuk meniru perilaku ini, kita dapat mendefinisikan sebuah fungsi
seperti berikut ini.


\>function sel (v,i,s) := v[indexof(s,i)]; ...  
\>   s=["first","second","third","fourth"]; sel(x,["first","third"],s)


    
    Trying to overwrite protected function sel!
    Error in:
    function sel (v,i,s) := v[indexof(s,i)]; ... ...
                 ^
    
    Trying to overwrite protected function sel!
    Error in:
    function sel (v,i,s) := v[indexof(s,i)]; ... ...
                 ^
    [10.4,  3.1]

# Tipe Data

EMT memiliki tipe data yang lebih tetap dibandingkan R. Jelas saja, di
R terdapat vektor yang dapat tumbuh (*growing vectors*). Anda dapat
membuat vektor numerik kosong `v` lalu menetapkan nilai pada elemen
`v[17]`. Hal ini tidak dimungkinkan di EMT.


Cara berikut ini agak kurang efisien.


\>v=[]; for i=1 to 10000; v=v|i; end;


EMT kini akan menyusun sebuah vektor dengan `v` dan `i` yang
ditambahkan pada *stack*, lalu menyalin vektor tersebut kembali ke
variabel global `v`.


Cara yang lebih efisien adalah dengan melakukan pra-definisi
(*pre-define*) vektor tersebut terlebih dahulu.


\>v=zeros(10000); for i=1 to 10000; v[i]=i; end;


Untuk mengubah tipe data di EMT, Anda dapat menggunakan fungsi seperti
`complex()`.


\>complex(1:4)


    [ 1+0i ,  2+0i ,  3+0i ,  4+0i  ]

Konversi ke string hanya dimungkinkan untuk tipe data elementer.
Format saat ini digunakan untuk penggabungan string sederhana. Namun,
terdapat fungsi seperti `print()` atau `frac()`.


Untuk vektor, Anda dapat dengan mudah menulis fungsi Anda sendiri.


\>function tostr (v) ...


    s="[";
    loop 1 to length(v);
       s=s+print(v[#],2,0);
       if #<length(v) then s=s+","; endif;
    end;
    return s+"]";
    endfunction
</pre>
\>tostr(linspace(0,1,10))


    [0.00,0.10,0.20,0.30,0.40,0.50,0.60,0.70,0.80,0.90,1.00]

Untuk berkomunikasi dengan Maxima, terdapat fungsi `convertmxm()`,
yang juga dapat digunakan untuk memformat sebuah vektor agar siap
ditampilkan.


\>convertmxm(1:10)


    [1,2,3,4,5,6,7,8,9,10]

Untuk LaTeX, perintah `tex` dapat digunakan untuk menghasilkan kode
atau perintah LaTeX.


\>tex(&[1,2,3])


    \left[ 1 , 2 , 3 \right] 

# Faktor dan Tabel

Dalam pengantar R, terdapat contoh yang menggunakan apa yang disebut
faktor (*factors*).


Berikut ini adalah daftar wilayah (*territories*) dari 30 negara
bagian.


\>austates = ["tas", "sa", "qld", "nsw", "nsw", "nt", "wa", "wa", ...  
\>   "qld", "vic", "nsw", "vic", "qld", "qld", "sa", "tas", ...  
\>   "sa", "nt", "wa", "vic", "qld", "nsw", "nsw", "wa", ...  
\>   "sa", "act", "nsw", "vic", "vic", "act"];


Misalkan, kita memiliki data pendapatan (*incomes*) yang sesuai untuk
masing-masing negara bagian tersebut.


\>incomes = [60, 49, 40, 61, 64, 60, 59, 54, 62, 69, 70, 42, 56, ...  
\>   61, 61, 61, 58, 51, 48, 65, 49, 49, 41, 48, 52, 46, ...  
\>   59, 46, 58, 43];


Sekarang, kita ingin menghitung rata-rata pendapatan di masing-masing
wilayah. Sebagai program statistik, R memiliki `factor()` dan
`tapply()` untuk keperluan ini.


EMT dapat melakukan hal ini dengan mencari indeks dari wilayah-wilayah
tersebut di dalam daftar wilayah yang unik.


\>auterr=sort(unique(austates)); f=indexofsorted(auterr,austates)


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

Pada titik tersebut, kita dapat menulis fungsi perulangan (*loop
function*) sendiri untuk melakukan operasi hanya pada satu faktor.


Atau, kita dapat meniru fungsi `tapply()` dengan cara berikut ini.


\>function map tappl (i; f$:call, cat, x) ...


    u=sort(unique(cat));
    f=indexof(u,cat);
    return f$(x[nonzeros(f==indexof(u,i))]);
    endfunction
</pre>
Cara tersebut memang agak kurang efisien karena menghitung daftar
wilayah unik untuk setiap nilai i, tetapi cara itu tetap berjalan.


\>tappl(auterr,"mean",austates,incomes)


    [44.5,  57.3333333333,  55.5,  53.6,  55,  60.5,  56,  52.25]

Perlu dicatat bahwa cara tersebut berlaku untuk setiap vektor wilayah.


\>tappl(["act","nsw"],"mean",austates,incomes)


    [44.5,  57.3333333333]

Kini, paket statistik di EMT mendefinisikan tabel sama seperti di R.
Fungsi `readtable()` dan `writetable()` dapat digunakan untuk input
dan output.


Dengan demikian, kita dapat menampilkan rata-rata pendapatan negara
bagian di tiap wilayah dengan cara yang ramah dan mudah dibaca.


\>writetable(tappl(auterr,"mean",austates,incomes),labc=auterr,wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

Kita juga dapat mencoba meniru perilaku R secara lengkap.


Faktor-faktor tersebut sebaiknya disimpan secara jelas dalam sebuah
koleksi yang memuat tipe dan kategorinya (negara bagian dan wilayah
dalam contoh kita). Untuk EMT, kita menambahkan indeks yang sudah
dihitung terlebih dahulu.


\>function makef (t) ...


    ## Factor data
    ## Returns a collection with data t, unique data, indices.
    ## See: tapply
    u=sort(unique(t));
    return {{t,u,indexofsorted(u,t)}};
    endfunction
</pre>
\>statef=makef(austates);


Kini elemen ketiga dari koleksi tersebut akan berisi indeks-indeksnya.


\>statef[3]


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

Kini kita dapat meniru `tapply()` dengan cara berikut. Fungsi ini akan
mengembalikan sebuah tabel berupa koleksi berisi data tabel dan judul
kolom.


\>function tapply (t:vector,tf,f$:call) ...


    ## Makes a table of data and factors
    ## tf : output of makef()
    ## See: makef
    uf=tf[2]; f=tf[3]; x=zeros(length(uf));
    for i=1 to length(uf);
       ind=nonzeros(f==i);
       if length(ind)==0 then x[i]=NAN;
       else x[i]=f$(t[ind]);
       endif;
    end;
    return {{x,uf}};
    endfunction
</pre>
Kita belum menambahkan banyak pemeriksaan tipe data di sini.
Satu-satunya tindakan pencegahan berkaitan dengan kategori (faktor)
yang tidak memiliki data. Namun, panjang dari `t` dan ketepatan
koleksi `tf` sebaiknya diperiksa.


Tabel ini dapat dicetak sebagai tabel menggunakan `writetable()`.


\>writetable(tapply(incomes,statef,"mean"),wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

# Array

EMT hanya memiliki dua dimensi untuk array. Tipe datanya disebut
matriks (*matrix*). Namun, akan mudah untuk menulis fungsi bagi
dimensi yang lebih tinggi atau membuat pustaka C untuk keperluan ini.


R memiliki lebih dari dua dimensi. Di R, array adalah vektor dengan
atribut dimensi.


Di EMT, vektor adalah matriks dengan satu baris. Vektor dapat diubah
menjadi matriks menggunakan `redim()`.


\>shortformat; X=redim(1:20,4,5)


            1         2         3         4         5 
            6         7         8         9        10 
           11        12        13        14        15 
           16        17        18        19        20 

Ekstraksi baris dan kolom, atau sub-matriks, sangat mirip dengan di R.


\>X[,2:3]


            2         3 
            7         8 
           12        13 
           17        18 

Namun, di R kita dapat menetapkan sebuah daftar indeks tertentu dari
vektor ke suatu nilai. Di EMT, hal yang sama hanya dapat dilakukan
dengan sebuah perulangan.


\>function setmatrixvalue (M, i, j, v) ...


    loop 1 to max(length(i),length(j),length(v))
       M[i{#},j{#}] = v{#};
    end;
    endfunction
</pre>
Kita mendemonstrasikan hal ini untuk menunjukkan bahwa matriks
dilewatkan secara referensi (*by reference*) di EMT. Jika Anda tidak
ingin mengubah matriks asli `M`, Anda perlu menyalinnya di dalam
fungsi.


\>setmatrixvalue(X,1:3,3:-1:1,0); X,


            1         2         0         4         5 
            6         0         8         9        10 
            0        12        13        14        15 
           16        17        18        19        20 

Produk luar (*outer product*) di EMT hanya dapat dilakukan
antarvektor. Proses ini terjadi secara otomatis karena bahasa matriks
yang digunakannya. Salah satu vektor harus berupa vektor kolom dan
vektor lainnya berupa vektor baris.


\>(1:5)\*(1:5)'


            1         2         3         4         5 
            2         4         6         8        10 
            3         6         9        12        15 
            4         8        12        16        20 
            5        10        15        20        25 

Di dalam PDF pengantar untuk R terdapat sebuah contoh yang menghitung
distribusi dari `ab - cd` untuk `a`, `b`, `c`, `d` yang dipilih secara
acak dari `0` hingga `n`. Solusi di R adalah membentuk matriks
berdimensi 4 dan menjalankan `table()` di atasnya.


Tentu saja, hal ini dapat dicapai dengan perulangan. Namun, perulangan
tidak efektif di EMT maupun R. Di EMT, kita bisa menulis perulangan
tersebut di C dan itu akan menjadi solusi tercepat.


Akan tetapi, kita ingin meniru perilaku R. Untuk itu, kita perlu
meratakan (*flatten*) hasil perkalian `ab` dan membuat matriks dari
`ab - cd`.


\>a=0:6; b=a'; p=flatten(a\*b); q=flatten(p-p'); ...  
\>   u=sort(unique(q)); f=getmultiplicities(u,q); ...  
\>   statplot(u,f,"h"):


![images/EMT4Statistika-044.png](images/EMT4Statistika-044.png)

Selain multiplisitas persisnya, EMT dapat menghitung frekuensi di
dalam vektor.


\>getfrequencies(q,-50:10:50)


    [0,  23,  132,  316,  602,  801,  333,  141,  53,  0]

Cara yang paling mudah untuk memplot hal ini sebagai distribusi adalah
sebagai berikut.


\>plot2d(q,distribution=11):


![images/EMT4Statistika-045.png](images/EMT4Statistika-045.png)

Namun, kita juga dapat menghitung jumlah data pada interval yang
dipilih terlebih dahulu. Tentu saja, cara berikut ini menggunakan
`getfrequencies()` secara internal.


Karena fungsi `histo()` mengembalikan frekuensi, kita perlu
menskalakannya agar integral di bawah grafik batang bernilai 1.


\>{x,y}=histo(q,v=-55:10:55); y=y/sum(y)/differences(x); ...  
\>   plot2d(x,y,\>bar,style="/"):


![images/EMT4Statistika-046.png](images/EMT4Statistika-046.png)

# Lists

EMT memiliki dua jenis daftar. Satu adalah daftar global yang dapat
diubah (mutable), dan jenis daftar lainnya adalah tipe daftar yang
tidak dapat diubah (immutable). Kita tidak peduli tentang daftar
global di sini.


Tipe daftar yang tidak dapat diubah disebut koleksi (collection) di
EMT. Ia berperilaku seperti struktur (struct) di C, tetapi
elemen-elemennya hanya dinomori dan tidak dinamai.


\>L={{"Fred","Flintstone",40,[1990,1992]}}


    Fred
    Flintstone
    40
    [1990,  1992]

Saat ini elemen-elemennya tidak memiliki nama, meskipun nama dapat
diatur untuk tujuan khusus. Elemen-elemen tersebut diakses menggunakan
angka.


\>(L[4])[2]


    1992

# Input dan Output Berkas (Membaca dan Menulis Data)

Anda sering kali ingin mengimpor matriks data dari sumber lain ke EMT.
Tutorial ini menjelaskan berbagai cara untuk melakukannya. Fungsi yang
sederhana adalah `writematrix()` dan `readmatrix()`.


Mari kita tunjukkan cara membaca dan menulis vektor bilangan riil ke
sebuah berkas.


\>a=random(1,100); mean(a), dev(a),


    0.49815
    0.28037

Untuk menulis data ke sebuah berkas, kita menggunakan fungsi
`writematrix()`.


Karena pengantar ini kemungkinan besar berada di direktori tempat
pengguna tidak memiliki akses tulis, kita menulis data tersebut ke
direktori *home* pengguna. Untuk *notebook* milik sendiri, hal ini
tidak diperlukan karena berkas data akan ditulis ke direktori yang
sama.


\>filename="test.dat";


Sekarang kita menulis vektor kolom `a'` ke berkas tersebut. Hal ini
menghasilkan satu angka di setiap baris berkas.


\>writematrix(a',filename);


Untuk membaca data tersebut, kita menggunakan `readmatrix()`.


\>a=readmatrix(filename)';


Dan hapus berkas tersebut.


\>fileremove(filename);


And remove the file.


\>mean(a), dev(a),


    0.49815
    0.28037

Fungsi `writematrix()` atau `writetable()` dapat dikonfigurasi untuk
bahasa lain.


Misalnya, jika Anda menggunakan sistem Indonesia (tanda desimal berupa
koma), Excel Anda membutuhkan nilai dengan koma desimal yang
dipisahkan oleh titik koma (`;`) di dalam berkas csv (standarnya
adalah nilai yang dipisahkan koma / *comma separated values*). Berkas
`"test.csv"` berikut seharusnya muncul di folder Anda saat ini.


\>filename="test.csv"; ...  
\>   writematrix(random(5,3),file=filename,separator=",");


Anda sekarang dapat membuka berkas ini langsung menggunakan Excel
versi bahasa Indonesia.


\>fileremove(filename);


Terkadang kita memiliki string dengan token seperti berikut.


\>s1:="f m m f m m m f f f m m f";  ...  
\>   s2:="f f f m m f f";


Untuk memecahnya menjadi token, kita mendefinisikan vektor token.


\>tok:=["f","m"]


    f
    m

Kemudian kita dapat menghitung berapa kali setiap token muncul di
dalam string tersebut, dan memasukkan hasilnya ke dalam sebuah tabel.


\>M:=getmultiplicities(tok,strtokens(s1))\_ ...  
\>     getmultiplicities(tok,strtokens(s2));


Tuliskan tabel dengan header token-nya.


\>writetable(M,labc=tok,labr=1:2,wc=8)


                   f       m
           1       6       7
           2       5       2

Untuk keperluan statistik, EMT dapat membaca dan menulis tabel.


\>file="test.dat"; open(file,"w"); ...  
\>   writeln("A,B,C"); writematrix(random(3,3)); ...  
\>   close();


Berkas tersebut terlihat seperti ini.


\>printfile(file)


    A,B,C
    0.7003664386138074,0.1875530821001213,0.3262339279660414
    0.5926249243193858,0.1522927283984059,0.368140583062521
    0.8065535209872989,0.7265910840408142,0.7332619844597152
    

Fungsi `readtable()` dalam bentuknya yang paling sederhana dapat
membaca hal ini dan mengembalikan koleksi nilai serta baris header.


\>L=readtable(file,\>list);


Koleksi ini dapat dicetak dengan writetable() ke notebook, atau ke
sebuah berkas.


\>writetable(L,wc=10,dc=5)


             A         B         C
       0.70037   0.18755   0.32623
       0.59262   0.15229   0.36814
       0.80655   0.72659   0.73326

Matriks nilainya adalah elemen pertama dari `L`. Perlu diingat bahwa
`mean()` di EMT menghitung nilai rata-rata dari **baris-baris** sebuah
matriks.


\>mean(L[1])


      0.40472 
      0.37102 
      0.75547 

# Berkas CSV

Pertama, mari kita tulis sebuah matriks ke dalam sebuah berkas. Untuk
keluarannya, kita membuat sebuah berkas di direktori kerja saat ini.


\>file="test.csv";  ...  
\>   M=random(3,3); writematrix(M,file);


Berikut adalah isi dari berkas ini.


\>printfile(file)


    0.8221197733097619,0.821531098722547,0.7771240608094004
    0.8482947121863489,0.3237767724883862,0.6501422353377985
    0.1482301827518109,0.3297459716109594,0.6261901074210923
    

Berkas CSV ini dapat dibuka di Excel pada sistem berbahasa Inggris
dengan klik ganda. Jika Anda mendapatkan berkas seperti itu pada
sistem berbahasa Jerman, Anda perlu mengimpor data tersebut ke Excel
dengan memperhatikan tanda titik desimal.


Namun, titik desimal juga merupakan format bawaan untuk EMT. Anda
dapat membaca sebuah matriks dari sebuah berkas dengan readmatrix().


\>readmatrix(file)


      0.82212   0.82153   0.77712 
      0.84829   0.32378   0.65014 
      0.14823   0.32975   0.62619 

Beberapa matriks dapat ditulis ke dalam satu berkas. Perintah open()
dapat membuka sebuah berkas untuk ditulis menggunakan parameter "w".
Nilai bawaannya adalah "r" untuk membaca.


\>open(file,"w"); writematrix(M); writematrix(M'); close();


Matriks-matriks tersebut dipisahkan oleh satu baris kosong. Untuk
membaca matriks-matriks tersebut, buka berkas dan panggil readmatrix()
beberapa kali.


\>open(file); A=readmatrix(); B=readmatrix(); A==B, close();


            1         0         0 
            0         1         0 
            0         0         1 

Di Excel atau perangkat lunak *spreadsheet* serupa, Anda dapat
mengekspor sebuah matriks sebagai CSV (*comma separated values*). Di
Excel 2007, gunakan "save as" lalu "other formats", kemudian pilih
"CSV". Pastikan tabel yang aktif hanya berisi data yang ingin Anda
ekspor.


Berikut adalah sebuah contoh.


\>printfile("excel-data.csv")


    0;1000;1000
    1;1051,271096;1072,508181
    2;1105,170918;1150,273799
    3;1161,834243;1233,67806
    4;1221,402758;1323,129812
    5;1284,025417;1419,067549
    6;1349,858808;1521,961556
    7;1419,067549;1632,31622
    8;1491,824698;1750,6725
    9;1568,312185;1877,610579
    10;1648,721271;2013,752707

Seperti yang Anda lihat, sistem Jerman saya menggunakan titik koma
sebagai pemisah dan koma desimal. Anda dapat mengubahnya di pengaturan
sistem atau di Excel, tetapi hal itu tidak diperlukan untuk membaca
matriks ke dalam EMT.


Cara termudah untuk membaca ini ke dalam Euler adalah dengan
readmatrix(). Semua koma diganti dengan titik menggunakan parameter
&gt;comma. Untuk CSV bahasa Inggris, cukup hilangkan parameter ini.


\>M=readmatrix("excel-data.csv",\>comma)


            0      1000      1000 
            1    1051.3    1072.5 
            2    1105.2    1150.3 
            3    1161.8    1233.7 
            4    1221.4    1323.1 
            5      1284    1419.1 
            6    1349.9      1522 
            7    1419.1    1632.3 
            8    1491.8    1750.7 
            9    1568.3    1877.6 
           10    1648.7    2013.8 

Mari kita plot ini.


\>plot2d(M'[1],M'[2:3],\>points,color=[red,green]'):


![images/EMT4Statistika-047.png](images/EMT4Statistika-047.png)

Ada cara yang lebih mendasar untuk membaca data dari sebuah berkas.
Anda dapat membuka berkas tersebut dan membaca angka-angkanya baris
demi baris. Fungsi getvectorline() akan membaca angka dari satu baris
data. Secara bawaan, fungsi ini mengharapkan titik desimal. Namun,
fungsi ini juga dapat menggunakan koma desimal jika Anda memanggil
setdecimaldot(",") sebelum menggunakan fungsi ini.


Fungsi berikut adalah contoh untuk hal ini. Fungsi ini akan berhenti
di akhir berkas atau pada baris kosong.


\>function myload (file) ...


    open(file);
    M=[];
    repeat
       until eof();
       v=getvectorline(3);
       if length(v)>0 then M=M_v; else break; endif;
    end;
    return M;
    close(file);
    endfunction
</pre>
\>myload(file)


      0.82212   0.82153   0.77712 
      0.84829   0.32378   0.65014 
      0.14823   0.32975   0.62619 

Kita juga bisa membaca semua angka di dalam berkas tersebut dengan
getvector().


\>open(file); v=getvector(10000); close(); redim(v[1:9],3,3)


      0.82212   0.82153   0.77712 
      0.84829   0.32378   0.65014 
      0.14823   0.32975   0.62619 

Dengan demikian, sangat mudah untuk menyimpan sebuah vektor nilai—satu
nilai di setiap baris—dan membaca kembali vektor tersebut.


\>v=random(1000); mean(v)


    0.50303

\>writematrix(v',file); mean(readmatrix(file)')


    0.50303

# Menggunakan Tabel

Tabel dapat digunakan untuk membaca atau menulis data numerik. Sebagai
contoh, kita menulis sebuah tabel dengan *header* baris dan kolom ke
sebuah berkas.


\>file="test.tab"; M=random(3,3);  ...  
\>   open(file,"w");  ...  
\>   writetable(M,separator=",",labc=["one","two","three"]);  ...  
\>   close(); ...  
\>   printfile(file)


    one,two,three
          0.09,      0.39,      0.86
          0.39,      0.86,      0.71
           0.2,      0.02,      0.83

Ini dapat diimpor ke Excel.


Untuk membaca berkas tersebut di EMT, kita menggunakan readtable().


\>{M,headings}=readtable(file,\>clabs); ...  
\>   writetable(M,labc=headings)


           one       two     three
          0.09      0.39      0.86
          0.39      0.86      0.71
           0.2      0.02      0.83

# Menganalisis Satu Baris

Anda bahkan bisa mengevaluasi setiap baris secara manual. Misalkan,
kita memiliki sebuah baris dengan format berikut.


\>line="2020-11-03,Tue,1'114.05"


    2020-11-03,Tue,1'114.05

Pertama, kita dapat melakukan tokenisasi pada baris tersebut.


\>vt=strtokens(line)


    2020-11-03
    Tue
    1'114.05

Kemudian, kita dapat mengevaluasi setiap elemen dari baris tersebut
menggunakan evaluasi yang sesuai.


\>day(vt[1]),  ...  
\>   indexof(["mon","tue","wed","thu","fri","sat","sun"],tolower(vt[2])),  ...  
\>   strrepl(vt[3],"'","")()


    7.3816e+05
    2
    1114

Dengan ekspresi reguler (*regular expressions*), kita dapat
mengekstrak hampir segala informasi dari satu baris data.


Misalkan kita memiliki baris berikut pada sebuah dokumen HTML.


\>line="<tr\><td\>1145.45</td\><td\>5.6</td\><td\>-4.5</td\><tr\>"


    &lt;tr&gt;&lt;td&gt;1145.45&lt;/td&gt;&lt;td&gt;5.6&lt;/td&gt;&lt;td&gt;-4.5&lt;/td&gt;&lt;tr&gt;

To extract this, we use a regular expression, which searches for


Untuk mengekstraknya, kita menggunakan ekspresi reguler yang mencari:


* 
tanda kurung tutup &gt;,

* 
sembarang *string* yang tidak mengandung tanda kurung dengan
* sub-kecocokan "(...)",

* 
tanda kurung buka dan tutup menggunakan solusi terpendek,

* 
kembali sembarang *string* yang tidak mengandung tanda kurung,

* 
dan tanda kurung buka &lt;.


Ekspresi reguler memang agak sulit dipelajari, tetapi sangat
*powerful*.


\>{pos,s,vt}=strxfind(line,"\>([^<\>]+)<.+?\>([^<\>]+)<");


Hasilnya adalah posisi kecocokan, *string* yang cocok, dan sebuah
vektor *string* untuk sub-kecocokan.


\>for k=1:length(vt); vt[k](), end;


    1145.5
    5.6

Berikut adalah fungsi yang membaca seluruh item numerik di antara tag
&lt;td&gt; dan &lt;/td&gt;


\>function readtd (line) ...


    v=[]; cp=0;
    repeat
       {pos,s,vt}=strxfind(line,"<td.*?>(.+?)</td>",cp);
       until pos==0;
       if length(vt)>0 then v=v|vt[1]; endif;
       cp=pos+strlen(s);
    end;
    return v;
    endfunction
</pre>
\>readtd(line+"<td\>non-numerical</td\>")


    1145.45
    5.6
    -4.5
    non-numerical

# Membaca dari Web

Sebuah situs web atau berkas dengan URL dapat dibuka di EMT dan dibaca
baris demi baris.


Pada contoh tersebut, kita membaca versi terbaru dari situs EMT. Kita
menggunakan ekspresi reguler untuk memindai "Version ..." di dalam
sebuah heading.


\>function readversion () ...


    urlopen("http://www.euler-math-toolbox.de/Programs/Changes.html");
    repeat
      until urleof();
      s=urlgetline();
      k=strfind(s,"Version ",1);
      if k>0 then substring(s,k,strfind(s,"<",k)-1), break; endif;
    end;
    urlclose();
    endfunction
</pre>
\>readversion


    Version 2024-01-12

# Input dan Output Variabel

Anda dapat menulis sebuah variabel dalam bentuk definisi Euler ke
sebuah berkas atau ke baris perintah.


\>writevar(pi,"mypi");


    mypi = 3.141592653589793;

Untuk pengujian, kita membuat sebuah berkas Euler di direktori kerja
(work directory) Euler Math Toolbox (EMT).


\>file="test.e"; ...  
\>   writevar(random(2,2),"M",file); ...  
\>   printfile(file,3)


    M = [ ..
    0.5991820585590205, 0.7960280262224293;
    0.5167243983231363, 0.2996684599070898];

Sekarang kita dapat memuat berkas tersebut. Berkas tersebut akan
mendefinisikan matriks M.


\>load(file); show M,


    M = 
      0.59918   0.79603 
      0.51672   0.29967 

Jika writevar() digunakan pada sebuah variabel di Euler Math Toolbox
(EMT), fungsi ini akan mencetak definisi variabel tersebut lengkap
dengan nama variabelnya.


\>writevar(M); writevar(inch$)


    M = [ ..
    0.5991820585590205, 0.7960280262224293;
    0.5167243983231363, 0.2996684599070898];
    inch$ = 0.0254;

Menambahkan data ke berkas yang sudah ada (append) di Euler Math
Toolbox (EMT) memungkinkan Anda menambah definisi variabel baru atau
catatan hasil tanpa menimpa isi berkas sebelumnya.d to the previously
generated file.


\>open(file,"a"); ...  
\>   writevar(random(2,2),"M1"); ...  
\>   writevar(random(3,1),"M2"); ...  
\>   close();

\>load(file); show M1; show M2;


    M1 = 
      0.30287   0.15372 
       0.7504   0.75401 
    M2 = 
      0.27213 
     0.053211 
      0.70249 

Untuk menghapus berkas apa pun, gunakan `fileremove()`.


\>fileremove(file);


Sebuah vektor baris di dalam berkas tidak memerlukan koma jika setiap
angka berada di baris baru. Mari kita buat berkas semacam itu dengan
menulis setiap baris satu per satu menggunakan `writeln()`.


\>open(file,"w"); writeln("M = ["); ...  
\>   for i=1 to 5; writeln(""+random()); end; ...  
\>   writeln("];"); close(); ...  
\>   printfile(file)


    M = [
    0.344851384551
    0.0807510017715
    0.876519562911
    0.754157709472
    0.688392638934
    ];

\>load(file); M


    [0.34485,  0.080751,  0.87652,  0.75416,  0.68839]

\>X = [78, 85, 90, 72, 88; 81, 79, 92, 76, 84; 75, 88, 86, 80, 82]


           78        85        90        72        88 
           81        79        92        76        84 
           75        88        86        80        82 

\>rows(X), cols(X)


    3
    5

\> X = [78, 85, 90, 72, 88; 81, 79, 92, 76, 84; 75, 88, 86, 80, 82]


           78        85        90        72        88 
           81        79        92        76        84 
           75        88        86        80        82 

\> rows(X), cols(X)


    3
    5

\>n = 1000;

\>x\_norm = normal(1, n, 70, 10);       // Normal(mu=70, sigma=10)


    Function norm needs at least one argument!
    Use: norm (A: numerical {, p: nonnegative real}) 
    Error in:
    x_norm = normal(1, n, 70, 10);       // Normal(mu=70, sigma=10 ...
           ^

\>x\_exp  = exponential(1, n, 0.2);      // Eksponensial(lambda=0.2)


    Variable exp not found!
    Error in:
    x_exp  = exponential(1, n, 0.2);      // Eksponensial(lambda=0 ...
           ^

\>x\_bin  = rand(1, n) < 0.35;           // Simulasi Bernoulli/Binomial(p=0.35)


    Variable bin not found!
    Error in:
    x_bin  = rand(1, n) &lt; 0.35;           // Simulasi Bernoulli/Bi ...
           ^

\> // Membaca berkas lokal di folder kerja yang sama dengan notebook EMT:

\> data\_csv = readtable("data\_nilai.csv", commas=true);


    Variable csv not found!
    Error in:
     data_csv = readtable("data_nilai.csv", commas=true); ...
              ^

\> // Membaca data teks/numerik dari URL (pastikan koneksi internet aktif):

\> // url\_data = readdata("https://contoh-situs/data\_angka.txt");


\>nilai = [65, 70, 72, 75, 78, 80, 80, 82, 85, 88, 90, 92, 68, 74, 79, 84, 86, 77, 81, 95];

\>mean(nilai), median(nilai), dev(nilai), var(nilai), quantile(nilai, [0.25, 0.5, 0.75])


    80.05
    80
    8.0228
    Function var not found.
    Try list ... to find functions!
    Error in:
    ... ean(nilai), median(nilai), dev(nilai), var(nilai), quantile(ni ...
                                                         ^

\>[h, x] = hist(nilai, 5);


    Variable h not found!
    Error in:
    [h, x] = hist(nilai, 5); ...
      ^

\>[x', h']


    Variable h not found!
    Error in:
    [x', h'] ...
           ^

\>figure(1, 2);

\>figure(1); boxplot(nilai); title("Diagram Kotak Nilai");

\>figure(2); columnsplot(h, string(x)); title("Diagram Batang Frekuensi");


    Variable or function h not found.
    Error in:
    figure(2); columnsplot(h, string(x)); title("Diagram Batang Fr ...
                            ^

\>figure(0);

\>// Kurva fungsi kerapatan probabilitas (PDF) & distribusi kumulatif (CDF) Normal:

\>plot2d("normalpdf(x, 70, 10)", 40, 100); title("PDF Normal");


    Function normalpdf not found.
    Try list ... to find functions!
    Error in expression: normalpdf(x, 70, 10)
    %ploteval:
        y0=f$(x[1],args());
    adaptiveevalone:
        s=%ploteval(g$,t;args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n,auto;args());

\>mhs = ["Ani", "Budi", "Citra", "Dodi", "Eka"];

\>skor = [88, 74, 92, 69, 81];

\>printtable([skor'], rows=mhs, head=["Skor"])


    Function printtable not found.
    Try list ... to find functions!
    Error in:
    printtable([skor'], rows=mhs, head=["Skor"]) ...
                                                ^

\>M=[1000,1004,998,997,1002,1001,998,1004,998,997];

\>mean(M), median(M), dev(M)


    999.9
    999
    2.7264

\>aspect(1.75); boxplot(M):


![images/EMT4Statistika-048.png](images/EMT4Statistika-048.png)

\>k=intrandom(1,6000,6);

\>columnsplot(getmultiplicities(1:6,k));

\>ygrid(1000,color=red):


![images/EMT4Statistika-049.png](images/EMT4Statistika-049.png)

\>k=intrandom(1,6000,6);

\>columnsplot(getmultiplicities(1:6,k));

\>ygrid(1000,color=red):


![images/EMT4Statistika-050.png](images/EMT4Statistika-050.png)

\>k=intrandom(1,6000,6);

\>columnsplot(getmultiplicities(1:6,k));

\>ygrid(1000,color=red):


![images/EMT4Statistika-051.png](images/EMT4Statistika-051.png)

\>\>starplot(normal(1,10)+4,lab=1:10,\>rays):


    Syntax error in expression, or unfinished expression!
    Error in:
    &gt;starplot(normal(1,10)+4,lab=1:10,&gt;rays): ...
    ^

\>\>logimpulseplot(1:10,-log(random(1,10))\*10):


    Syntax error in expression, or unfinished expression!
    Error in:
    &gt;logimpulseplot(1:10,-log(random(1,10))*10): ...
    ^

