# Laporan Praktikum: Visualisasi Grafik dan Kurva 2D Menggunakan Euler
 Nama : Rizky Sri Faradina Hariyati  
 NIM  : 25030630002  
 Integrasi Materi Algebra &amp; Trigonometry (Stewart et al.), Kalkulus,  

dan Geometri Analitik.


# Menggambar Grafik 2D dengan EMT

Notebook ini menjelaskan tentang cara menggambar berbagaikurva dan
grafik 2D dengan software EMT. EMT menyediakan fungsi plot2d() untuk
menggambar berbagai kurva dan grafik dua dimensi (2D).


## Basic Plots

Ada fungsi-fungsi dasar untuk plot. Ada koordinat layar, yang selalu


berkisar dari 0 sampai 1024 di setiap sumbu, tidak peduli apakah
layarnya persegi atau tidak. Dan ada


koordinat plot, yang bisa diatur dengan setplot(). Pemetaan antara


koordinat tersebut bergantung pada jendela plot yang sedang aktif.
Misalnya, fungsi default shrinkwindow() menyisakan


ruang untuk label sumbu dan judul plot.


Dalam contoh ini, kita hanya menggambar beberapa garis acak dengan
berbagai warna. Untuk detail mengenai


fungsi-fungsi ini, pelajari fungsi-fungsi inti dari EMT.


\>clg; // clear screen

\>window(0,0,1024,1024); // use all of the window

\>setplot(0,1,0,1); // set plot coordinates

\>hold on; // start overwrite mode

\>n=100; X=random(n,2); Y=random(n,2);  // get random points

\>colors=rgb(random(n),random(n),random(n)); // get random colors

\>loop 1 to n; color(colors[#]); plot(X[#],Y[#]); end; // plot

\>hold off; // end overwrite mode

\>insimg; // insert to notebook

\>reset;


Perlu menahan grafik, karena perintah plot() akan menghapus jendela


plot.


Untuk menghapus semua yang kita lakukan, kita menggunakan reset().


Untuk menampilkan gambar hasil plot di layar notebook, perintah
plot2d() dapat diakhiri


dengan titik dua (:). Cara lain adalah perintah plot2d() diakhiri
dengan titik koma (;),


kemudian menggunakan perintah insimg() untuk menampilkan gambar hasil
plot.


Sebagai contoh lain, kita menggambar plot sebagai sisipan di dalam
plot lain. Ini dilakukan dengan


mendefinisikan jendela plot yang lebih kecil. Perhatikan bahwa jendela
ini tidak menyediakan ruang untuk label


sumbu di luar jendela plot. Kita harus menambahkan sedikit margin
untuk ini sesuai kebutuhan. Perhatikan bahwa


kita menyimpan dan memulihkan jendela penuh, serta menahan plot saat
ini sambil kita menggambar sisipan.


\>plot2d("x^3-x");

\>xw=200; yw=100; ww=300; hw=300;

\>ow=window();

\>window(xw,yw,xw+ww,yw+hw);

\>hold on;

\>barclear(xw-50,yw-10,ww+60,ww+60);

\>plot2d("x^4-x",grid=6):

\>hold off;

\>window(ow);


Plot dengan banyak gambar dicapai dengan cara yang sama. Ada fungsi
utilitas figure()


untuk ini.


## Aspek Plot

Plot default menggunakan jendela plot persegi. Anda dapat mengubah ini
dengan fungsi


aspect(). Jangan lupa untuk mengatur ulang aspeknya nanti. Anda juga
dapat mengubah default ini di


menu dengan "Set Aspect" ke rasio aspek tertentu atau ke ukuran
jendela grafik saat ini.


Tetapi Anda juga dapat mengubahnya hanya untuk satu plot. Untuk ini,
ukuran area plot saat ini


diubah, dan jendela diatur agar label memiliki ruang yang cukup.


\>aspect(2); // rasio panjang dan lebar 2:1

\>plot2d(["sin(x)","cos(x)"],0,2pi):

\>aspect();

\>reset;


Fungsi reset() mengembalikan default plot termasuk rasio aspek.


2D Plots in Euler


EMT Math Toolbox memiliki plot dalam 2D, baik untuk data maupun
fungsi. EMT menggunakan fungsi


plot2d. Fungsi ini dapat memplot fungsi dan data.


Dimungkinkan untuk memplot di Maxima menggunakan Gnuplot atau di
Python menggunakan Math Plot Lib.


Euler dapat memplot plot 2D dari


* 
ekspresi

* 
fungsi, variabel, atau kurva berparameter,

* 
vektor nilai x-y,

* 
awan titik di bidang,

* 
kurva implisit dengan level atau wilayah level.

* 
Fungsi kompleks


Gaya plot mencakup berbagai gaya untuk garis dan titik, plot batang
dan plot berarsir.


Plot Ekspresi atau Variabel


Sebuah ekspresi tunggal dalam "x" (misalnya "4*x^2") atau nama suatu
fungsi (misalnya "f") menghasilkan


grafik dari fungsi tersebut.


Berikut adalah contoh paling dasar, yang menggunakan rentang default
dan mengatur rentang y yang sesuai


agar cocok dengan plot fungsi.


Catatan: Jika Anda mengakhiri baris perintah dengan titik dua ":",
plot akan disisipkan ke dalam


jendela teks. Jika tidak, tekan TAB untuk melihat plot jika jendela
plot tertutup.


\>plot2d("x^2"):

\>aspect(1.5); plot2d("x^3-x"):

\>a:=5.6; plot2d("exp(-a\*x^2)/a"); insimg(30); // menampilkan gambar hasil plot setinggi 25 baris


Dari beberapa contoh sebelumnya Anda dapat melihat bahwa aslinya
gambar plot menggunakan sumbu X dengan rentang nilai dari -2 sampai
dengan 2. Untuk mengubah rentang nilai X dan Y, Anda dapat menambahkan
nilai-nilai batas X (dan Y) di belakang ekspresi yang digambar.


Rentang plot diatur dengan parameter berikut yang ditetapkan


* 
a,b: rentang x (default -2,2)

* 
c,d: rentang y (default: diskalakan dengan nilai)

* 
r: sebagai alternatif, jari-jari di sekitar pusat plot

* 
cx,cy: koordinat pusat plot (default 0,0)


\>plot2d("x^3-x",-1,2):

\>plot2d("sin(x)",-2\*pi,2\*pi): // plot sin(x) pada interval [-2pi, 2pi]

\>plot2d("cos(x)","sin(3\*x)",xmin=0,xmax=2pi):


Alternatif untuk titik dua adalah perintah insimg(lines), yang
menyisipkan plot


dengan menempati sejumlah baris teks tertentu.


Dalam opsi, plot dapat diatur agar muncul


* 
di jendela terpisah yang dapat diubah ukurannya,

* 
di jendela notebook.


Lebih banyak gaya dapat dicapai dengan perintah plot khusus.


Bagaimanapun, tekan tombol tabulator untuk melihat plot, jika
tersembunyi.


Untuk membagi jendela menjadi beberapa plot, gunakan perintah
figure(). Dalam contoh, kita


memplot x^1 hingga x^4 ke dalam 4 bagian jendela. figure(0) mengatur
ulang jendela default.


\>reset;

\>figure(2,2); ...  
\>   for n=1 to 4; figure(n); plot2d("x^"+n); end; ...  
\>   figure(0):


In plot2d(), there are alternative styles available with grid=x. For an overview, we
show the various grid styles in one figure (see below for the figure() command). The
style grid=0 is not included. It shows no grid and no frame.


\>figure(3,3); ...  
\>   for k=1:9; figure(k); plot2d("x^3-x",-2,1,grid=k); end; ...  
\>   figure(0):


Jika argumen untuk plot2d() adalah sebuah ekspresi diikuti oleh empat
angka, angka-angka


tersebut adalah rentang x dan y untuk plot.


Sebagai alternatif, a, b, c, d dapat ditentukan sebagai parameter yang
ditetapkan seperti a=... dst.


Dalam contoh berikut, kita mengubah gaya grid, menambahkan label, dan
menggunakan label vertikal


untuk sumbu y.


\>aspect(1.5); plot2d("sin(x)",0,2pi,-1.2,1.2,grid=3,xl="x",yl="sin(x)"):

\>plot2d("sin(x)+cos(2\*x)",0,4pi):


Gambar yang dihasilkan dengan menyisipkan plot ke jendela teks
disimpan di direktori yang sama


dengan notebook, secara default di subdirektori bernama "images".
Gambar tersebut juga


digunakan oleh ekspor HTML.


Anda dapat dengan mudah menandai gambar apa pun dan menyalinnya ke
clipboard dengan Ctrl-C. Tentu saja, Anda


juga dapat mengekspor grafik saat ini dengan fungsi di menu File.


Fungsi atau ekspresi di plot2d dievaluasi secara adaptif. Untuk
kecepatan lebih, nonaktifkan


plot adaptif dengan &lt;adaptive dan tentukan jumlah subinterval dengan
n=... Ini


seharusnya hanya diperlukan dalam kasus yang jarang.


\>plot2d("sign(x)\*exp(-x^2)",-1,1,<adaptive,n=10000):

\>plot2d("x^x",r=1.2,cx=1,cy=1):


Perhatikan bahwa x^x tidak terdefinisi untuk x&lt;=0. Fungsi plot2d
menangkap kesalahan ini, dan


mulai memplot segera setelah fungsi terdefinisi. Ini bekerja untuk
semua fungsi yang


mengembalikan NAN di luar rentang definisinya.


\>plot2d("log(x)",-0.1,2):


Parameter square=true (atau &gt;square) memilih rentang y secara otomatis
sehingga


hasilnya adalah jendela plot persegi. Perhatikan bahwa secara default,
Euler menggunakan ruang persegi di dalam


jendela plot.


\>plot2d("x^3-x",\>square):

\>plot2d(''integrate("sin(x)\*exp(-x^2)",0,x)'',0,2): // plot integral


Jika Anda membutuhkan lebih banyak ruang untuk label-label pada sumbu
\(y\), panggil `shrinkwindow()` dengan parameter `smaller` yang lebih
kecil, atau tetapkan nilai positif untuk `smaller` pada `plot2d()`.


\>plot2d("gamma(x)",1,10,yl="y-values",smaller=6,<vertical):


Ekspresi simbolik juga dapat digunakan, karena ekspresi tersebut
disimpan sebagai ekspresi string sederhana.


\>x=linspace(0,2pi,1000); plot2d(sin(5x),cos(7x)):

\>a:=5.6; expr &= exp(-a\*x^2)/a; // define expression

\>plot2d(expr,-2,2): // plot from -2 to 2

\>plot2d(expr,r=1,thickness=2): // plot in a square around (0,0)

\>plot2d(&diff(expr,x),\>add,style="--",color=red): // add another plot

\>plot2d(&diff(expr,x,2),a=-2,b=2,c=-2,d=1): // plot in rectangle

\>plot2d(&diff(expr,x),a=-2,b=2,\>square): // keep plot square

\>plot2d("x^2",0,1,steps=1,color=red,n=10):

\>plot2d("x^2",\>add,steps=2,color=blue,n=10):


# Fungsi dalam Satu Parameter

Fungsi plotting yang paling penting untuk grafik bidang adalah
`plot2d()`. Fungsi ini diimplementasikan dalam bahasa Euler pada file
`"plot.e"`, yang dimuat pada saat program dijalankan.


Berikut adalah beberapa contoh yang menggunakan sebuah fungsi. Seperti
biasa dalam EMT, untuk fungsi yang bekerja dengan fungsi atau ekspresi
lain, Anda dapat meneruskan parameter tambahan (selain `x`) yang bukan
merupakan variabel global ke dalam fungsi tersebut melalui parameter
titik koma atau menggunakan kumpulan pemanggilan (*call collection*).


\>function f(x,a) := x^2/a+a\*x^2-x; // define a function

\>a=0.3; plot2d("f",0,1;a): // plot with a=0.3

\>plot2d("f",0,1;0.4): // plot with a=0.4

\>plot2d({{"f",0.2}},0,1): // plot with a=0.2

\>plot2d({{"f(x,b)",b=0.1}},0,1): // plot with 0.1

\>function f(x) := x^3-x; ...  
\>   plot2d("f",r=1):


Berikut adalah ringkasan dari fungsi


* 
fungsi yang dapat digunakan

* 
ekspresi atau ekspresi simbolik dalam x

* 
fungsi atau fungsi simbolik berdasarkan nama sebagai "f"


fungsi simbolik cukup dengan nama f


Fungsi plot2d() juga menerima fungsi simbolik. Untuk fungsi simbolik,
nama saja sudah dapat digunakan.


\>function f(x) &= diff(x^x,x)


    
                                x
                               x  (log(x) + 1)
    

\>plot2d(f,0,2):


Tentu saja, untuk expression atau symbolic expression, cukup sebut
nama variabelnya saja untuk memplot-nya.


\>expr &= sin(x)\*exp(-x)


    
                                  - x
                                 E    sin(x)
    

\>plot2d(expr,0,3pi):

\>function f(x) &= x^x;

\>plot2d(f,r=1,cx=1,cy=1,color=blue,thickness=2);

\>plot2d(&diff(f(x),x),\>add,color=red,style="-.-"):


Untuk style garis ada berbagai pilihan.


-style="...". Pilih dari "-", "--", "-.", ".", ".-.", "-.-".


-color: Lihat di bawah untuk warna.


-thickness: Default-nya 1.


warna bisa dipilih dari warna default, atau sebagai warna RGB.


-0..15: indeks warna default.


-konstanta warna: white, black, red, green, blue, cyan, olive,
lightgray, gray, darkgray, orange, lightgreen, turquoise, lightblue,
lightorange, yellow


-rgb(red,green,blue): parameternya bilangan real di [0,1].


\>plot2d("exp(-x^2)",r=2,color=red,thickness=3,style="--"):


Berikut tampilan warna predefined dari EMT.


\>aspect(2); columnsplot(ones(1,16),lab=0:15,grid=0,color=0:15):


Tapi kamu bisa menggunakan warna apa saja.


\>columnsplot(ones(1,16),grid=0,color=rgb(0,0,linspace(0,1,15))):


# Menggambar Beberapa Kurva pada bidang koordinat yang sama

Memplot lebih dari satu fungsi (beberapa fungsi) dalam satu jendela
dapat dilakukan dengan berbagai cara. Salah satu caranya adalah
menggunakan `&gt;add` untuk beberapa pemanggilan `plot2d`, kecuali pada
pemanggilan pertama. Kita telah menggunakan fitur ini pada
contoh-contoh sebelumnya.


\>aspect(); plot2d("cos(x)",r=2,grid=6); plot2d("x",style=".",\>add):

\>aspect(1.5); plot2d("sin(x)",0,2pi); plot2d("cos(x)",color=blue,style="--",\>add):


Salah satu kegunaan &gt;tambah adalah untuk menambahkan titik pada kurva.


\>plot2d("sin(x)",0,pi); plot2d(2,sin(2),\>points,\>add):


Kita menambahkan titik perpotongan dengan sebuah label (pada posisi
"cl" untuk tengah kiri), dan memasukkan hasilnya ke dalam notebook.
Kita juga menambahkan judul pada plot.


\>plot2d(["cos(x)","x"],r=1.1,cx=0.5,cy=0.5, ...  
\>     color=[black,blue],style=["-","."], ...  
\>     grid=1);

\>x0=solve("cos(x)-x",1);  ...  
\>     plot2d(x0,x0,\>points,\>add,title="Intersection Demo");  ...  
\>     label("cos(x) = x",x0,x0,pos="cl",offset=20):


Dalam demonstrasi berikut, kita memplot fungsi `sinc(x)=sin(x)/x`
beserta ekspansi Taylor orde ke-8 dan ke-16. Kita menghitung ekspansi
tersebut menggunakan Maxima melalui ekspresi simbolik.


Plot ini dibuat dalam perintah multi-baris berikut dengan tiga
pemanggilan `plot2d()`. Pemanggilan kedua dan ketiga memiliki flag
`&gt;add`, yang membuat plot menggunakan rentang sebelumnya.


Kita menambahkan kotak label yang menjelaskan fungsi-fungsi tersebut.


\>$taylor(sin(x)/x,x,0,4)

\>plot2d("sinc(x)",0,4pi,color=green,thickness=2); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,8),\>add,color=blue,style="--"); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,16),\>add,color=red,style="-.-"); ...  
\>     labelbox(["sinc","T8","T16"],styles=["-","--","-.-"], ...  
\>       colors=[black,blue,red]):


Dalam contoh berikut, kita menghasilkan Polinomial Bernstein.


\>plot2d("(1-x)^10",0,1); // plot first function

\>for i=1 to 10; plot2d("bin(10,i)\*x^i\*(1-x)^(10-i)",\>add); end;

\>insimg;


Metode kedua menggunakan sepasang matriks nilai `x` dan matriks nilai
`y` dengan ukuran yang sama.


Kita menghasilkan sebuah matriks nilai dengan satu Polinomial
Bernstein pada setiap barisnya. Untuk ini, kita cukup menggunakan
vektor kolom dari `i`. Lihat bagian pengantar tentang bahasa matriks
untuk mempelajari lebih lanjut.


\>x=linspace(0,1,500);

\>n=10; k=(0:n)'; // n is row vector, k is column vector

\>y=bin(n,k)\*x^k\*(1-x)^(n-k); // y is a matrix then

\>plot2d(x,y):


Perhatikan bahwa parameter `color` dapat berupa sebuah vektor. Dengan
demikian, setiap warna digunakan untuk setiap baris pada matriks.


\>x=linspace(0,1,200); y=x^(1:10)'; plot2d(x,y,color=1:10):


Metode lainnya adalah menggunakan sebuah vektor ekspresi (*strings*).
Kemudian, Anda dapat menggunakan array warna, array gaya, dan array
ketebalan dengan panjang yang sama.


\>plot2d(["sin(x)","cos(x)"],0,2pi,color=4:5): 

\>plot2d(["sin(x)","cos(x)"],0,2pi): // plot vector of expressions


Kita dapat memperoleh vektor tersebut dari Maxima menggunakan
`makelist()` dan `mxm2str()`.


\>v &= makelist(binomial(10,i)\*x^i\*(1-x)^(10-i),i,0,10) // make list


    
                   10            9              8  2             7  3
           [(1 - x)  , 10 (1 - x)  x, 45 (1 - x)  x , 120 (1 - x)  x , 
               6  4             5  5             4  6             3  7
    210 (1 - x)  x , 252 (1 - x)  x , 210 (1 - x)  x , 120 (1 - x)  x , 
              2  8              9   10
    45 (1 - x)  x , 10 (1 - x) x , x  ]
    

\>mxm2str(v) // get a vector of strings from the symbolic vector


    (1-x)^10
    10*(1-x)^9*x
    45*(1-x)^8*x^2
    120*(1-x)^7*x^3
    210*(1-x)^6*x^4
    252*(1-x)^5*x^5
    210*(1-x)^4*x^6
    120*(1-x)^3*x^7
    45*(1-x)^2*x^8
    10*(1-x)*x^9
    x^10

\>plot2d(mxm2str(v),0,1): // plot functions


Alternatif lainnya adalah menggunakan bahasa matriks dari Euler.


Jika sebuah ekspresi menghasilkan matriks fungsi, dengan satu fungsi
pada setiap baris, semua fungsi tersebut akan diplot dalam satu plot.


Untuk ini, gunakan vektor parameter dalam bentuk vektor kolom. Jika
sebuah array warna ditambahkan, maka warna tersebut akan digunakan
untuk setiap baris pada plot.


\>n=(1:10)'; plot2d("x^n",0,1,color=1:10):


Ekspresi dan fungsi satu baris dapat menggunakan variabel global.


Jika Anda tidak dapat menggunakan variabel global, Anda perlu
menggunakan fungsi dengan parameter tambahan, dan meneruskan parameter
tersebut sebagai parameter titik koma.


Perhatikan untuk menempatkan semua parameter yang diberi nilai di
bagian akhir perintah `plot2d`. Dalam contoh, kita meneruskan `a=5` ke
fungsi `f`, yang kita plot dari `-10` hingga `10`.


\>function f(x,a) := 1/a\*exp(-x^2/a); ...  
\>   plot2d("f",-10,10;5,thickness=2,title="a=5"):


Sebagai alternatif, gunakan sebuah koleksi yang berisi nama fungsi dan
semua parameter tambahan. Daftar khusus ini disebut *call
collections*, dan merupakan cara yang lebih disarankan untuk
meneruskan argumen ke suatu fungsi yang fungsi tersebut sendiri
diteruskan sebagai argumen ke fungsi lain.


Dalam contoh berikut, kita menggunakan *loop* untuk memplot beberapa
fungsi (lihat tutorial tentang pemrograman *loop*).


\>plot2d({{"f",1}},-10,10); ...  
\>   for a=2:10; plot2d({{"f",a}},\>add); end:


Kita dapat memperoleh hasil yang sama dengan cara berikut menggunakan
bahasa matriks dari EMT. Setiap baris dari matriks `f(x,a)` merupakan
satu fungsi. Selain itu, kita dapat mengatur warna untuk setiap baris
matriks. Klik dua kali pada fungsi `getspectral()` untuk mendapatkan
penjelasan.


\>x=-10:0.01:10; a=(1:10)'; plot2d(x,f(x,a),color=getspectral(a/10)):


## Label Teks

Dekorasi sederhana dapat berupa


- sebuah judul dengan `title="..."`


- label sumbu x dan y dengan `xl="..."`, `yl="..."`


- label teks lainnya dengan `label("...",x,y)`


Perintah `label` akan ditampilkan pada plot saat ini pada koordinat
plot `(x,y)`. Perintah ini juga dapat menerima argumen posisi.


\>plot2d("x^3-x",-1,2,title="y=x^3-x",yl="y",xl="x"):

\>expr := "log(x)/x"; ...  
\>     plot2d(expr,0.5,5,title="y="+expr,xl="x",yl="y"); ...  
\>     label("(1,0)",1,0); label("Max",E,expr(E),pos="lc"):


Terdapat juga fungsi `labelbox()`, yang dapat menampilkan
fungsi-fungsi dan sebuah teks. Fungsi ini menggunakan vektor string
dan warna, dengan satu item untuk setiap fungsi.


\>function f(x) &= x^2\*exp(-x^2);  ...  
\>   plot2d(&f(x),a=-3,b=3,c=-1,d=1);  ...  
\>   plot2d(&diff(f(x),x),\>add,color=blue,style="--"); ...  
\>   labelbox(["function","derivative"],styles=["-","--"], ...  
\>      colors=[black,blue],w=0.4):


Kotak tersebut secara default ditempatkan dengan titik acuan di kanan
atas, tetapi `&gt;left` akan menempatkannya dengan titik acuan di kiri
atas. Anda dapat memindahkannya ke posisi mana pun yang diinginkan.
Posisi titik acuan adalah sudut kanan atas kotak, dan angka-angkanya
merupakan pecahan dari ukuran jendela grafik. Lebarnya ditentukan
secara otomatis.


Untuk plot titik, kotak label juga dapat digunakan. Tambahkan
parameter `&gt;points`, atau sebuah vektor *flags*, satu untuk setiap
label.


Dalam contoh berikut, hanya terdapat satu fungsi. Oleh karena itu,
kita dapat menggunakan string sebagai pengganti vektor string. Pada
contoh ini, kita mengatur warna teks menjadi hitam.


\>n=10; plot2d(0:n,bin(n,0:n),\>addpoints); ...  
\>   labelbox("Binomials",styles="[]",\>points,x=0.1,y=0.1, ...  
\>   tcolor=black,\>left):


Gaya plot ini juga tersedia dalam `statplot()`. Seperti pada
`plot2d()`, warna dapat diatur untuk setiap baris pada plot. Terdapat
lebih banyak plot khusus untuk keperluan statistik (lihat tutorial
tentang statistik).


\>statplot(1:10,random(2,10),color=[red,blue]):


Fitur yang serupa adalah fungsi `textbox()`.


Lebarnya secara default mengikuti lebar maksimum dari baris-baris
teks. Namun, lebarnya juga dapat diatur oleh pengguna.


\>function f(x) &= exp(-x)\*sin(2\*pi\*x); ...  
\>   plot2d("f(x)",0,2pi); ...  
\>   textbox(latex("\\text{Example of a damped oscillation}\\ f(x)=e^{-x}sin(2\\pi x)"),w=0.85):


Label teks, judul, kotak label, dan teks lainnya dapat berisi string
Unicode (lihat sintaks EMT untuk informasi lebih lanjut tentang string
Unicode).


\>plot2d("x^3-x",title=u"x &rarr; x&sup3; - x"):


Label pada sumbu x dan y dapat ditampilkan secara vertikal, begitu
juga dengan sumbunya.


\>plot2d("sinc(x)",0,2pi,xl="x",yl=u"x &rarr; sinc(x)",\>vertical):


## LaTeX

Anda juga dapat memplot rumus LaTeX jika telah menginstal sistem
LaTeX. Saya merekomendasikan MiKTeX. Path menuju file biner `"latex"`
dan `"dvipng"` harus terdapat dalam system path, atau Anda harus
mengatur LaTeX melalui menu opsi.


Perlu diperhatikan bahwa proses parsing LaTeX cukup lambat. Jika Anda
ingin menggunakan LaTeX dalam plot animasi, Anda sebaiknya memanggil
`latex()` satu kali sebelum perulangan dan menggunakan hasilnya
(berupa sebuah gambar dalam matriks RGB).


Pada plot berikut, kita menggunakan LaTeX untuk label sumbu x dan y,
sebuah label, kotak label, serta judul plot.


\>plot2d("exp(-x)\*sin(x)/x",a=0,b=2pi,c=0,d=1,grid=6,color=blue, ...  
\>     title=latex("\\text{Function $\\Phi$}"), ...  
\>     xl=latex("\\phi"),yl=latex("\\Phi(\\phi)")); ...  
\>   textbox( ...  
\>     latex("\\Phi(\\phi) = e^{-\\phi} \\frac{\\sin(\\phi)}{\\phi}"),x=0.8,y=0.5); ...  
\>   label(latex("\\Phi",color=blue),1,0.4):


Sering kali, kita menginginkan jarak yang tidak seragam dan label teks
pada sumbu x. Kita dapat menggunakan `xaxis()` dan `yaxis()` seperti
yang akan ditunjukkan nanti.


Cara paling mudah adalah membuat plot kosong dengan bingkai
menggunakan `grid=4`, kemudian menambahkan garis grid dengan `ygrid()`
dan `xgrid()`. Pada contoh berikut, kita menggunakan tiga string LaTeX
sebagai label pada sumbu x dengan `xtick()`.


\>plot2d("sinc(x)",0,2pi,grid=4,<ticks); ...  
\>   ygrid(-2:0.5:2,grid=6); ...  
\>   xgrid([0:2]\*pi,<ticks,grid=6);  ...  
\>   xtick([0,pi,2pi],["0","\\pi","2\\pi"],\>latex):


Tentu saja, fungsi juga dapat digunakan.


\>function map f(x) ...


    if x>0 then return x^4
    else return x^2
    endif
    endfunction
</pre>
Parameter "map" membantu agar fungsi dapat digunakan untuk vektor.
Untuk plot, hal ini sebenarnya tidak diperlukan. Namun, untuk
menunjukkan bahwa vektorisasi itu berguna, kita menambahkan beberapa
titik utama pada plot di x=-1, x=0, dan x=1.


Pada plot berikut, kita juga memasukkan beberapa kode LaTeX. Kita
menggunakannya untuk dua label dan satu kotak teks. Tentu saja, Anda
hanya dapat menggunakan LaTeX jika LaTeX sudah terinstal dengan benar
di perangkat Anda.


\>plot2d("f",-1,1,xl="x",yl="f(x)",grid=6);  ...  
\>   plot2d([-1,0,1],f([-1,0,1]),\>points,\>add); ...  
\>   label(latex("x^3"),0.72,f(0.72)); ...  
\>   label(latex("x^2"),-0.52,f(-0.52),pos="ll"); ...  
\>   textbox( ...  
\>     latex("f(x)=\\begin{cases} x^3 & x\>0 \\\\ x^2 & x \\le 0\\end{cases}"), ...  
\>     x=0.7,y=0.2):


**Interaksi Pengguna


Saat membuat plot dari sebuah fungsi atau ekspresi, parameter &gt;user
memungkinkan pengguna untuk memperbesar (zoom) dan menggeser plot
menggunakan tombol panah atau mouse. Pengguna dapat:


* 
memperbesar atau memperkecil tampilan dengan tombol + atau -

* 
menggeser plot dengan tombol panah (kursor)

* 
memilih jendela area plot menggunakan mouse

* 
mengatur ulang tampilan dengan tombol spasi

* 
keluar dengan tombol enter (return)


Tombol spasi akan mengembalikan tampilan plot ke jendela plot awal.


Saat membuat plot dari sebuah data, tanda (flag) &gt;user hanya akan
menunggu penekanan tombol apa saja sebelum melanjutkan.


\>plot2d({{"x^3-a\*x",a=1}},\>user,title="Press any key!"):

\>plot2d("exp(x)\*sin(x)",user=true, ...  
\>     title="+/- or cursor keys (return to exit)"):


Berikut ini menunjukkan cara interaksi pengguna tingkat lanjut (lihat
tutorial tentang pemrograman untuk detailnya).


Fungsi bawaan mousedrag() menunggu kejadian (event) dari mouse atau
keyboard. Fungsi ini melaporkan saat tombol mouse ditekan, mouse
digerakkan, tombol mouse dilepas, serta penekanan tombol keyboard.
Fungsi dragpoints() memanfaatkan hal ini, dan memungkinkan pengguna
untuk menggeser titik mana pun di dalam plot.


Kita memerlukan fungsi plot terlebih dahulu. Sebagai contoh, kita
melakukan interpolasi pada 5 titik menggunakan polinomial. Fungsi
tersebut harus memplot ke dalam area plot yang tetap.


\>function plotf(xp,yp,select) ...


      d=interp(xp,yp);
      plot2d("interpval(xp,d,x)";d,xp,r=2);
      plot2d(xp,yp,>points,>add);
      if select>0 then
        plot2d(xp[select],yp[select],color=red,>points,>add);
      endif;
      title("Drag one point, or press space or return!");
    endfunction
</pre>
Perhatikan parameter titik koma pada plot2d (d dan xp), yang
diteruskan ke evaluasi fungsi interp(). Tanpa ini, kita harus menulis
fungsi plotinterp() terlebih dahulu, dengan mengakses nilai-nilainya
secara global.


Sekarang kita menghasilkan beberapa nilai acak, dan membiarkan
pengguna menggeser titik-titiknya. and let the user drag the points.


\>t=-1:0.5:1; dragpoints("plotf",t,random(size(t))-0.5):


Ada juga sebuah fungsi yang memplot fungsi lain berdasarkan vektor
parameter, dan memungkinkan pengguna untuk menyesuaikan
parameter-parameter tersebut.


Pertama-tama, kita memerlukan fungsi plotnya.


\>function plotf([a,b]) := plot2d("exp(a\*x)\*cos(2pi\*b\*x)",0,2pi;a,b);


Kemudian kita memerlukan nama-nama untuk parameter tersebut, nilai
awal, dan matriks rentang berukuran nx2, serta baris judul sebagai
opsional.


Tersedia penggeser (slider) interaktif yang nilainya dapat diatur oleh
pengguna. Fungsi dragvalues() menyediakan fitur ini.


\>dragvalues("plotf",["a","b"],[-1,2],[[-2,2];[1,10]], ...  
\>     heading="Drag these values:",hcolor=black):


Nilai yang digeser (dragged values) dapat dibatasi hanya pada bilangan
bulat (integer). Sebagai contoh, kita menulis sebuah fungsi plot yang
menggambarkan polinomial Taylor berderajat n untuk fungsi kosinus.


\>function plotf(n) ...


    plot2d("cos(x)",0,2pi,>square,grid=6);
    plot2d(&"taylor(cos(x),x,0,@n)",color=blue,>add);
    textbox("Taylor polynomial of degree "+n,0.1,0.02,style="t",>left);
    endfunction
</pre>
Sekarang kita memungkinkan derajat n bervariasi dari 0 hingga 20 dalam
20 tahapan. Hasil dari dragvalues() digunakan untuk memplot sketsa
dengan nilai n ini, dan untuk menyisipkan plot tersebut ke dalam
notebook.


\>nd=dragvalues("plotf","degree",2,[0,20],20,y=0.8, ...  
\>      heading="Drag the value:"); ...  
\>   plotf(nd):


Berikut ini adalah demonstrasi sederhana dari fungsi tersebut.
Pengguna dapat menggambar di atas jendela plot dan meninggalkan jejak
titik-titik.


\>function dragtest ...


      plot2d(none,r=1,title="Drag with the mouse, or press any key!");
      start=0;
      repeat
        {flag,m,time}=mousedrag();
        if flag==0 then return; endif;
        if flag==2 then
          hold on; mark(m[1],m[2]); hold off;
        endif;
      end
    endfunction
</pre>
\>dragtest // lihat hasilnya dan cobalah lakukan!


## Gaya Plot 2D

Secara default, EMT menghitung tanda skala (tick) sumbu secara
otomatis dan menambahkan label pada setiap tanda tersebut. Hal ini
dapat diubah menggunakan parameter grid. Gaya default dari sumbu dan
label juga dapat dimodifikasi. Selain itu, label dan judul dapat
ditambahkan secara manual. Untuk mengembalikan ke gaya default,
gunakan reset().


\>aspect();

\>figure(3,4); ...  
\>    figure(1); plot2d("x^3-x",grid=0); ... // no grid, frame or axis

\> figure(2); plot2d("x^3-x",grid=1); ... // x-y-axis

\> figure(3); plot2d("x^3-x",grid=2); ... // default ticks

\> figure(4); plot2d("x^3-x",grid=3); ... // x-y- axis with labels inside

\> figure(5); plot2d("x^3-x",grid=4); ... // no ticks, only labels

\> figure(6); plot2d("x^3-x",grid=5); ... // default, but no margin

\> figure(7); plot2d("x^3-x",grid=6); ... // axes only

\> figure(8); plot2d("x^3-x",grid=7); ... // axes only, ticks at axis

\> figure(9); plot2d("x^3-x",grid=8); ... // axes only, finer ticks at axis

\> figure(10); plot2d("x^3-x",grid=9); ... // default, small ticks inside

\> figure(11); plot2d("x^3-x",grid=10); ...// no ticks, axes only

\> figure(0):


Parameter &lt;frame berfungsi untuk menonaktifkan bingkai, sedangkan
framecolor=blue mengatur warna bingkai menjadi biru.


Jika Anda ingin membuat tanda skala (tick) sendiri, Anda dapat
menggunakan style=0, lalu menambahkan semuanya secara manual
setelahnya.


\>aspect(1.5); 

\>plot2d("x^3-x",grid=0); // plot

\>frame; xgrid([-1,0,1]); ygrid(0): // add frame and grid


Untuk judul plot dan label sumbu, lihat contoh berikut.


\>plot2d("exp(x)",-1,1);

\>textcolor(black); // set the text color to black

\>title(latex("y=e^x")); // title above the plot

\>xlabel(latex("x")); // "x" for x-axis

\>ylabel(latex("y"),\>vertical); // vertical "y" for y-axis

\>label(latex("(0,1)"),0,1,color=blue): // label a point


Sumbu dapat digambar secara terpisah menggunakan fungsi xaxis() dan
yaxis().


\>plot2d("x^3-x",<grid,<frame);

\>xaxis(0,xx=-2:1,style="-\>"); yaxis(0,yy=-5:5,style="-\>"):


Teks pada plot dapat diatur menggunakan label(). Pada contoh berikut,
"lc" berarti bagian tengah bawah (lower center). Parameter ini
mengatur posisi label relatif terhadap koordinat plot.


\>function f(x) &= x^3-x


    
                                     3
                                    x  - x
    

\>plot2d(f,-1,1,\>square);

\>x0=fmin(f,0,1); // compute point of minimum

\>label("Rel. Min.",x0,f(x0),pos="lc"): // add a label there


Tersedia juga kotak teks (text boxes).


\>plot2d(&f(x),-1,1,-2,2); // function

\>plot2d(&diff(f(x),x),\>add,style="--",color=red); // derivative

\>labelbox(["f","f'"],["-","--"],[black,red]): // label box

\>plot2d(["exp(x)","1+x"],color=[black,blue],style=["-","-.-"]):

\>gridstyle("-\>",color=gray,textcolor=gray,framecolor=gray);  ...  
\>    plot2d("x^3-x",grid=1);   ...  
\>    settitle("y=x^3-x",color=black); ...  
\>    label("x",2,0,pos="bc",color=gray);  ...  
\>    label("y",0,6,pos="cl",color=gray); ...  
\>    reset():


Untuk kendali yang lebih mendetail, sumbu x dan sumbu y dapat diatur
secara manual.


Perintah fullwindow() memperluas jendela plot karena kita tidak lagi
memerlukan ruang untuk label di luar jendela plot. Gunakan
shrinkwindow() atau reset() untuk mengembalikannya ke pengaturan awal
(default).


\>fullwindow; ...  
\>    gridstyle(color=darkgray,textcolor=darkgray); ...  
\>    plot2d(["2^x","1","2^(-x)"],a=-2,b=2,c=0,d=4,<grid,color=4:6,<frame); ...  
\>    xaxis(0,-2:1,style="-\>"); xaxis(0,2,"x",<axis); ...  
\>    yaxis(0,4,"y",style="-\>"); ...  
\>    yaxis(-2,1:4,\>left); ...  
\>    yaxis(2,2^(-2:2),style=".",<left); ...  
\>    labelbox(["2^x","1","2^-x"],colors=4:6,x=0.8,y=0.2); ...  
\>    reset:


Berikut adalah contoh lain yang menggunakan string Unicode dan sumbu
yang berada di luar area plot.


\>aspect(1.5); 

\>plot2d(["sin(x)","cos(x)"],0,2pi,color=[red,green],<grid,<frame); ...  
\>    xaxis(-1.1,(0:2)\*pi,xt=["0",u"&pi;",u"2&pi;"],style="-",\>ticks,\>zero);  ...  
\>    xgrid((0:0.5:2)\*pi,<ticks); ...  
\>    yaxis(-0.1\*pi,-1:0.2:1,style="-",\>zero,\>grid); ...  
\>    labelbox(["sin","cos"],colors=[red,green],x=0.5,y=0.2,\>left); ...  
\>    xlabel(u"&phi;"); ylabel(u"f(&phi;)"):


# Memplot Data 2D

Jika x dan y adalah vektor data, data ini akan digunakan sebagai
koordinat x dan y dari sebuah kurva. Dalam hal ini, nilai a, b, c, dan
d, atau jari-jari r dapat ditentukan, atau jendela plot akan
menyesuaikan secara otomatis dengan data. Sebagai alternatif, &gt;square
dapat diatur untuk mempertahankan rasio aspek persegi.


Memplot sebuah ekspresi hanyalah singkatan untuk plot data. Untuk plot
data, Anda memerlukan satu atau lebih baris nilai x, serta satu atau
lebih baris nilai y. Dari rentang dan nilai x tersebut, fungsi plot2d
akan menghitung data yang akan diplot, secara default dengan evaluasi
adaptif terhadap fungsi. Untuk plot titik gunakan "&gt;points", sedangkan
untuk campuran garis dan titik gunakan "&gt;addpoints".


Namun, Anda juga dapat memasukkan data secara langsung.


* 
Gunakan vektor baris untuk x dan y untuk satu fungsi.

* 
Matriks untuk x dan y akan diplot baris demi baris.


Berikut adalah contoh dengan satu baris untuk x dan y.


\>x=-10:0.1:10; y=exp(-x^2)\*x; plot2d(x,y):


Data juga dapat diplot sebagai titik. Gunakan points=true untuk
melakukan hal ini. Plot ini bekerja seperti poligon, tetapi hanya
menggambar bagian sudut-sudutnya saja.


* 
style="...": Pilih dari "[]", "&lt;&gt;", "o", ".", "..", "+", "*", "[]#",
* "&lt;&gt;#", "o#", "..#", "#", "|".


Untuk memplot sekumpulan titik, gunakan &gt;points. Jika parameter warna
berupa vektor warna, setiap titik akan mendapatkan warna yang berbeda.
Untuk matriks koordinat dan vektor kolom, warna tersebut berlaku pada
baris-baris matriks.


Parameter &gt;addpoints menambahkan titik-titik ke segmen garis pada plot
data.


\>xdata=[1,1.5,2.5,3,4]; ydata=[3,3.1,2.8,2.9,2.7]; // data

\>plot2d(xdata,ydata,a=0.5,b=4.5,c=2.5,d=3.5,style="."); // lines

\>plot2d(xdata,ydata,\>points,\>add,style="o"): // add points

\>p=polyfit(xdata,ydata,1); // get regression line

\>plot2d("polyval(p,x)",\>add,color=red): // add plot of line


# Menggambar Daerah Yang Dibatasi Kurva

Plot data sebenarnya adalah poligon. Kita juga dapat memplot kurva
atau kurva yang terisi warna (filled curves).


* 
filled=true mengisi area plot dengan warna.

* 
style="...": Pilih dari "#", "/", "\", "\/".

* 
fillcolor: Lihat bagian di atas untuk warna yang tersedia.


Warna isian ditentukan oleh argumen "fillcolor", dan parameter
opsional &lt;outline mencegah penggambaran garis tepi (boundary) untuk
semua gaya kecuali gaya default.


\>t=linspace(0,2pi,1000); // parameter for curve

\>x=sin(t)\*exp(t/pi); y=cos(t)\*exp(t/pi); // x(t) and y(t)

\>figure(1,2); aspect(16/9)

\>figure(1); plot2d(x,y,r=10); // plot curve

\>figure(2); plot2d(x,y,r=10,\>filled,style="/",fillcolor=red); // fill curve

\>figure(0):


Pada contoh berikut, kita akan memplot sebuah elips terisi warna dan
dua segi enam (heksagon) terisi warna menggunakan kurva tertutup
dengan 6 titik serta gaya isian (fill style) yang berbeda.


\>x=linspace(0,2pi,1000); plot2d(sin(x),cos(x)\*0.5,r=1,\>filled,style="/"):

\>t=linspace(0,2pi,6); ...  
\>   plot2d(cos(t),sin(t),\>filled,style="/",fillcolor=red,r=1.2):

\>t=linspace(0,2pi,6); plot2d(cos(t),sin(t),\>filled,style="#"):


Contoh lainnya adalah segi tujuh (septagon), yang kita buat
menggunakan 7 titik pada lingkaran satuan.


\>t=linspace(0,2pi,7);  ...  
\>    plot2d(cos(t),sin(t),r=1,\>filled,style="/",fillcolor=red):


Berikut ini adalah himpunan nilai maksimal dari empat kondisi linear
yang kurang dari atau sama dengan 3. Ini dinyatakan sebagai A[k].v&lt;=3
untuk semua baris matriks A. Untuk mendapatkan bentuk sudut yang rapi,
kita menggunakan nilai n yang relatif besar.


\>A=[2,1;1,2;-1,0;0,-1];

\>function f(x,y) := max([x,y].A');

\>plot2d("f",r=4,level=[0;3],color=green,n=111):


Keunggulan utama dari bahasa matriks adalah kemampuannya untuk
menghasilkan tabel fungsi dengan mudah.


\>t=linspace(0,2pi,1000); x=cos(3\*t); y=sin(4\*t);


Sekarang kita memiliki vektor nilai x dan y. Fungsi plot2d() dapat
memplot nilai-nilai ini sebagai kurva yang menghubungkan titik-titik
tersebut. Plot ini juga dapat diisi warna (filled). Dalam kasus ini,
hasil yang diperoleh tampak rapi berkat aturan lilitan (winding rule)
yang digunakan untuk pengisian warna tersebut.


\>plot2d(x,y,<grid,<frame,\>filled):


Sebuah vektor interval diplot terhadap nilai x sebagai area terisi
warna di antara batas bawah dan batas atas interval tersebut.


Hal ini dapat berguna untuk memplot galat (error) komputasi. Selain
itu, cara ini juga dapat digunakan untuk memplot galat statistik.


\>t=0:0.1:1; ...  
\>    plot2d(t,interval(t-random(size(t)),t+random(size(t))),style="|");  ...  
\>    plot2d(t,t,add=true):


Jika x adalah vektor yang terurut, dan y adalah vektor interval, maka
plot2d akan memplot rentang interval yang terisi warna di dalam bidang
tersebut. Gaya isiannya (fill styles) sama dengan gaya pada poligon.


\>t=-1:0.01:1; x=~t-0.01,t+0.01~; y=x^3-x;

\>plot2d(t,y):


Area nilai untuk fungsi tertentu dapat diisi warna (fill). Untuk
melakukannya, parameter level harus berupa matriks berukuran 2xn.
Baris pertama berisi batas bawah dan baris kedua berisi batas atas.


\>expr := "2\*x^2+x\*y+3\*y^4+y"; // define an expression f(x,y)

\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


Kita juga dapat mengisi rentang nilai seperti


\>plot2d("(x^2+y^2)^2-x^2+y^2",r=1.2,level=[-1;0],style="/"):

\>plot2d("cos(x)","sin(x)^3",xmin=0,xmax=2pi,\>filled,style="/"):


# Grafik Fungsi Parametrik

Nilai x tidak perlu diurutkan. Pasangan (x,y) sekadar mendeskripsikan
sebuah kurva. Jika x diurutkan, kurva tersebut merupakan grafik dari
suatu fungsi.


Pada contoh berikut, kita memplot spiral


Kita perlu menggunakan sangat banyak titik untuk menghasilkan tampilan
yang mulus, atau menggunakan fungsi adaptive() untuk mengevaluasi
ekspresi tersebut (lihat fungsi adaptive() untuk detail selengkapnya).


\>t=linspace(0,1,1000); ...  
\>   plot2d(t\*cos(2\*pi\*t),t\*sin(2\*pi\*t),r=1):


Sebagai alternatif, dimungkinkan juga untuk menggunakan dua ekspresi
untuk kurva. Contoh berikut memplot kurva yang sama seperti di atas.


\>plot2d("x\*cos(2\*pi\*x)","x\*sin(2\*pi\*x)",xmin=0,xmax=1,r=1):

\>t=linspace(0,1,1000); r=exp(-t); x=r\*cos(2pi\*t); y=r\*sin(2pi\*t);

\>plot2d(x,y,r=1):


Pada contoh berikutnya, kita memplot kurva


dengan


\>t=linspace(0,2pi,1000); r=1+sin(3\*t)/2; x=r\*cos(t); y=r\*sin(t); ...  
\>   plot2d(x,y,\>filled,fillcolor=red,style="/",r=1.5):


# Menggambar Grafik Bilangan Kompleks

Larik (array) bilangan kompleks juga dapat diplot. Dalam hal ini,
titik-titik kisi (grid) akan saling dihubungkan. Jika jumlah garis
kisi ditentukan (atau menggunakan vektor garis kisi berukuran 1x2)
pada argumen cgrid, maka hanya garis-garis kisi tersebut yang akan
ditampilkan.


Matriks bilangan kompleks akan secara otomatis diplot sebagai kisi di
dalam bidang kompleks.


Pada contoh berikut, kita memplot bayangan lingkaran satuan di bawah
fungsi eksponensial. Parameter cgrid menyembunyikan sebagian kurva
kisi tersebut.


\>aspect(); r=linspace(0,1,50); a=linspace(0,2pi,80)'; z=r\*exp(I\*a);...  
\>   plot2d(z,a=-1.25,b=1.25,c=-1.25,d=1.25,cgrid=10):

\>aspect(1.25); r=linspace(0,1,50); a=linspace(0,2pi,200)'; z=r\*exp(I\*a);

\>plot2d(exp(z),cgrid=[40,10]):

\>r=linspace(0,1,10); a=linspace(0,2pi,40)'; z=r\*exp(I\*a);

\>plot2d(exp(z),\>points,\>add):


Sebuah vektor bilangan kompleks akan secara otomatis diplot sebagai
kurva pada bidang kompleks dengan bagian real dan bagian imajiner.


Pada contoh ini, kita memplot lingkaran satuan dengan


\>t=linspace(0,2pi,1000); ...  
\>   plot2d(exp(I\*t)+exp(4\*I\*t),r=2):


# Plot Statistik

Terdapat banyak fungsi yang dikhususkan untuk membuat plot statistik.
Salah satu plot yang sering digunakan adalah plot kolom (column plot).


Jumlah kumulatif dari nilai-nilai yang berdistribusi normal standar
(0-1-normal) menghasilkan jalan acak (random walk).


\>plot2d(cumsum(randnormal(1,1000))):


Penggunaan dua baris akan menampilkan jalan acak (walk) dalam dua
dimensi.


\>X=cumsum(randnormal(2,1000)); plot2d(X[1],X[2]):

\>columnsplot(cumsum(random(10)),style="/",color=blue):


Plot ini juga dapat menampilkan string sebagai label.


\>months=["Jan","Feb","Mar","Apr","May","Jun", ...  
\>     "Jul","Aug","Sep","Oct","Nov","Dec"];

\>values=[10,12,12,18,22,28,30,26,22,18,12,8];

\>columnsplot(values,lab=months,color=red,style="-");

\>title("Temperature"):

\>k=0:10;

\>plot2d(k,bin(10,k),\>bar):

\>plot2d(k,bin(10,k)); plot2d(k,bin(10,k),\>points,\>add):

\>plot2d(normal(1000),normal(1000),\>points,grid=6,style=".."):

\>plot2d(normal(1,1000),\>distribution,style="O"):

\>plot2d("qnormal",0,5;2.5,0.5,\>filled):


Untuk memplot distribusi statistik eksperimental, Anda dapat
menggunakan parameter distribution=n pada plot2d.


\>w=randexponential(1,1000); // exponential distribution

\>plot2d(w,\>distribution): // or distribution=n with n intervals


Atau Anda dapat menghitung distribusi dari data tersebut dan memplot
hasilnya menggunakan &gt;bar pada plot3d, atau dengan plot kolom (column
plot).


\>w=normal(1000); // 0-1-normal distribution

\>{x,y}=histo(w,10,v=[-6,-4,-2,-1,0,1,2,4,6]); // interval bounds v

\>plot2d(x,y,\>bar):


Fungsi statplot() mengatur gaya (style) tampilan menggunakan string
sederhana.


\>statplot(1:10,cumsum(random(10)),"b"):

\>n=10; i=0:n; ...  
\>   plot2d(i,bin(n,i)/2^n,a=0,b=10,c=0,d=0.3); ...  
\>   plot2d(i,bin(n,i)/2^n,points=true,style="ow",add=true,color=blue):


Selain itu, data juga dapat diplot sebagai diagram batang (bars).
Dalam kasus ini, vektor x harus terurut dan memiliki satu elemen lebih
banyak daripada y. Setiap batang akan membentang dari x[i] hingga
x[i+1] dengan nilai tinggi y[i]. Jika x memiliki ukuran yang sama
dengan y, vektor x akan diperpanjang satu elemen secara otomatis
mengikuti jarak interval terakhir.


Gaya isian (fill styles) dapat digunakan persis seperti penjelasan di
atas.


\>n=10; k=bin(n,0:n); ...  
\>   plot2d(-0.5:n+0.5,k,bar=true,fillcolor=lightgray):


Data untuk diagram batang (bar=1) dan histogram (histogram=1) dapat
diberikan secara eksplisit melalui xv dan yv, atau dihitung dari
distribusi empiris di dalam xv menggunakan &gt;distribution (atau
distribution=n). Histogram dari nilai-nilai xv akan dihitung secara
otomatis menggunakan &gt;histogram. Jika parameter &gt;even ditentukan,
nilai-nilai xv akan dicacah dalam interval bilangan bulat.


\>plot2d(normal(10000),distribution=50):

\>k=0:10; m=bin(10,k); x=(0:11)-0.5; plot2d(x,m,\>bar):

\>columnsplot(m,k):

\>plot2d(random(600)\*6,histogram=6):


Untuk distribusi, tersedia parameter distribution=n yang secara
otomatis mencacah nilai dan menampilkan distribusi relatif dengan n
sub-interval.


\>plot2d(normal(1,1000),distribution=10,style="\\/"):


Dengan parameter even=true, fungsi ini akan menggunakan interval
bilangan bulat.


\>plot2d(intrandom(1,1000,10),distribution=10,even=true):


Perlu dicatat bahwa terdapat banyak jenis plot statistik lain yang
mungkin bermanfaat. Silakan tinjau tutorial mengenai statistika untuk
informasi selengkapnya.


\>columnsplot(getmultiplicities(1:6,intrandom(1,6000,6))):

\>plot2d(normal(1,1000),\>distribution); ...  
\>     plot2d("qnormal(x)",color=red,thickness=2,\>add):


Terdapat juga banyak plot khusus untuk statistika. Diagram kotak garis
(boxplot) menampilkan kuartil dari distribusi ini beserta sejumlah
pencilan (outliers). Berdasarkan definisi, pencilan pada boxplot
adalah data yang nilainya melampaui 1,5 kali rentang 50% tengah dari
plot tersebut.


\>M=normal(5,1000); boxplot(quartiles(M)):


# Fungsi Implisit

Plot implisit menampilkan garis ketinggian (level lines) yang
menyelesaikan persamaan f(x,y)=level, di mana "level" dapat berupa
nilai tunggal atau vektor nilai. Jika level="auto", akan ditampilkan
sebanyak nc garis ketinggian yang tersebar merata di antara nilai
minimum dan maksimum fungsi tersebut. Warna yang lebih gelap atau
lebih terang dapat ditambahkan menggunakan &gt;hue untuk mengindikasikan
nilai dari fungsi. Untuk fungsi implisit, xv harus berupa suatu fungsi
atau ekspresi dari parameter x dan y, atau sebagai alternatif, xv
dapat berupa matriks nilai.


Euler dapat menandai garis ketinggian


dari sembarang fungsi.


Untuk menggambar himpunan f(x,y)=c untuk satu atau lebih konstanta c,
Anda dapat menggunakan plot2d() dengan fitur plot implisitnya pada
bidang datar. Parameter untuk c adalah level=c, di mana c dapat berupa
vektor garis ketinggian. Selain itu, skema warna dapat digambar pada
latar belakang untuk menunjukkan nilai fungsi pada setiap titik di
dalam plot. Parameter "n" menentukan tingkat kehalusan (resolusi)
plot.


\>aspect(1.5); 

\>plot2d("x^2+y^2-x\*y-x",r=1.5,level=0,contourcolor=red):

\>expr := "2\*x^2+x\*y+3\*y^4+y"; // define an expression f(x,y)

\>plot2d(expr,level=0): // Solutions of f(x,y)=0

\>plot2d(expr,level=0:0.5:20,\>hue,contourcolor=white,n=200): // nice

\>plot2d(expr,level=0:0.5:20,\>hue,\>spectral,n=200,grid=4): // nicer


Hal ini juga berlaku untuk plot data. Namun, Anda harus menentukan
rentang nilai untuk label sumbunya.


\>x=-2:0.05:1; y=x'; z=expr(x,y);

\>plot2d(z,level=0,a=-1,b=2,c=-2,d=1,\>hue):

\>plot2d("x^3-y^2",\>contour,\>hue,\>spectral):

\>plot2d("x^3-y^2",level=0,contourwidth=3,\>add,contourcolor=red):

\>z=z+normal(size(z))\*0.2;

\>plot2d(z,level=0.5,a=-1,b=2,c=-2,d=1):

\>plot2d(expr,level=[0:0.2:5;0.05:0.2:5.05],color=lightgray):

\>plot2d("x^2+y^3+x\*y",level=1,r=4,n=100):

\>plot2d("x^2+2\*y^2-x\*y",level=0:0.1:10,n=100,contourcolor=white,\>hue):


Dimungkinkan juga untuk mengisi area himpunan


dengan rentang ketinggian (level range).


Dimungkinkan juga untuk mengisi wilayah nilai bagi suatu fungsi
tertentu. Untuk keperluan ini, parameter level harus berupa matriks
berukuran 2xn. Baris pertama berisi batas bawah dan baris kedua berisi
batas atas.


\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


Plot implisit juga dapat menampilkan rentang ketinggian (ranges of
levels). Dalam hal ini, parameter level harus berupa matriks interval
ketinggian berukuran 2xn, di mana baris pertama berisi nilai awal dan
baris kedua berisi nilai akhir dari setiap interval. Sebagai
alternatif, vektor baris sederhana dapat digunakan untuk parameter
level, dan parameter dl akan memperluas nilai-nilai ketinggian
tersebut menjadi interval.


\>plot2d("x^4+y^4",r=1.5,level=[0;1],color=blue,style="/"):

\>plot2d("x^2+y^3+x\*y",level=[0,2,4;1,3,5],style="/",r=2,n=100):

\>plot2d("x^2+y^3+x\*y",level=-10:20,r=2,style="-",dl=0.1,n=100):

\>plot2d("sin(x)\*cos(y)",r=pi,\>hue,\>levels,n=100):


Dimungkinkan juga untuk menandai suatu wilayah


Hal ini dilakukan dengan menambahkan parameter level yang terdiri dari
dua baris.


\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>     style="#",color=red,<outline, ...  
\>     level=[-2;0],n=100):


Dimungkinkan juga untuk menentukan nilai ketinggian (level) yang
spesifik. Sebagai contoh, kita dapat memplot solusi dari persamaan
seperti


\>plot2d("x^3-x\*y+x^2\*y^2",r=6,level=1,n=100):

\>function starplot1 (v, style="/", color=green, lab=none) ...  
\>  
<pre class="udf">      if !holding() then clg; endif;
      w=window(); window(0,0,1024,1024);
      h=holding(1);
      r=max(abs(v))*1.2;
      setplot(-r,r,-r,r);
      n=cols(v); t=linspace(0,2pi,n);
      v=v|v[1]; c=v*cos(t); s=v*sin(t);
      cl=barcolor(color); st=barstyle(style);
      loop 1 to n
        polygon([0,c[#],c[#+1]],[0,s[#],s[#+1]],1);
        if lab!=none then
          rlab=v[#]+r*0.1;
          {col,row}=toscreen(cos(t[#])*rlab,sin(t[#])*rlab);
          ctext(""+lab[#],col,row-textheight()/2);
        endif;
      end;
      barcolor(cl); barstyle(st);
      holding(h);
      window(w);
    endfunction
</pre>
Tidak ada kisi (grid) maupun tanda skala sumbu (axis ticks) di sini.
Selain itu, kita menggunakan seluruh jendela tampilan untuk plot ini.


Kita memanggil perintah reset sebelum menguji plot ini untuk
memulihkan pengaturan default grafik. Langkah ini tidak diperlukan
jika Anda sudah yakin plot Anda dapat berjalan dengan baik.


\>reset; starplot1(normal(1,10)+5,color=red,lab=1:10):


Terkadang, Anda mungkin ingin memplot sesuatu yang tidak dapat
dilakukan secara langsung oleh plot2d, meskipun hampir mendekati.


Pada fungsi berikut, kita akan membuat plot impuls logaritmik. Fungsi
plot2d memang dapat membuat plot logaritmik, tetapi tidak mendukung
batang impuls (impulse bars).


\>function logimpulseplot1 (x,y) ...


      {x0,y0}=makeimpulse(x,log(y)/log(10));
      plot2d(x0,y0,>bar,grid=0);
      h=holding(1);
      frame();
      xgrid(ticks(x));
      p=plot();
      for i=-10 to 10;
        if i<=p[4] and i>=p[3] then
           ygrid(i,yt="10^"+i);
        endif;
      end;
      holding(h);
    endfunction
</pre>
Mari kita uji dengan nilai-nilai yang terdistribusi secara
eksponensial.


\>aspect(1.5); x=1:10; y=-log(random(size(x)))\*200; ...  
\>   logimpulseplot1(x,y):


Mari kita buat animasi kurva 2D menggunakan plot langsung. Perintah
plot(x,y) secara sederhana akan memplot sebuah kurva ke dalam jendela
plot. Sementara itu, setplot(a,b,c,d) mengatur batas jendela tampilan
tersebut.


Fungsi wait(0) memaksa plot untuk segera muncul pada jendela grafik.
Jika tidak digunakan, proses menggambar ulang (redraw) hanya akan
terjadi dalam interval waktu yang jarang.


\>function animliss (n,m) ...


    t=linspace(0,2pi,500);
    f=0;
    c=framecolor(0);
    l=linewidth(2);
    setplot(-1,1,-1,1);
    repeat
      clg;
      plot(sin(n*t),cos(m*t+f));
      wait(0);
      if testkey() then break; endif;
      f=f+0.02;
    end;
    framecolor(c);
    linewidth(l);
    endfunction
</pre>
Tekan sembarang tombol untuk menghentikan animasi ini.


\>animliss(2,3); // lihat hasilnya, jika sudah puas, tekan ENTER


# Plot Logaritmik

EMT menggunakan parameter "logplot" untuk skala logaritmik.


Plot logaritmik dapat digambar menggunakan skala logaritmik pada sumbu
y dengan logplot=1, skala logaritmik pada sumbu x dan y dengan
logplot=2, atau pada sumbu x dengan logplot=3.


* 
logplot=1: logaritmik pada sumbu y

* 
logplot=2: logaritmik pada sumbu x dan y

* 
logplot=3: logaritmik pada sumbu x


\>plot2d("exp(x^3-x)\*x^2",1,5,logplot=1):

\>plot2d("exp(x+sin(x))",0,100,logplot=1):

\>plot2d("exp(x+sin(x))",10,100,logplot=2):

\>plot2d("gamma(x)",1,10,logplot=1):

\>plot2d("log(x\*(2+sin(x/100)))",10,1000,logplot=3):


Hal ini juga berlaku untuk plot data.


\>x=10^(1:20); y=x^2-x;

\>plot2d(x,y,logplot=2):


# Catatan Praktikum: Menggambar Grafik dan Kurva 2D dengan Euler Math Toolbox (EMT)

Integrasi Materi Algebra &amp; Trigonometry (Stewart et al.), Kalkulus, dan Geometri Analitik.
==============================================================================
BAGIAN 1: KONSEP DASAR VISUALISASI 2D (KOORDINAT, ASPEK, KISI, &amp; MULTI-PLOT)
==============================================================================
Mengatur rasio aspek (aspect), batas sumbu, label sumbu, dan gaya kisi (grid=3).


\>reset; aspect(1.5);

\>plot2d("sin(x)", 0, 2\*pi, -1.2, 1.2, grid=3, xl="x", yl="sin(x)"):


Membagi jendela menjadi 2x2 sub-plot untuk membandingkan keluarga fungsi pangkat.


\>figure(2,2); ...  
\>   for n=1 to 4; figure(n); plot2d("x^"+n, -2, 2); end; ...  
\>   figure(0):


==============================================================================
CONTOH 1 (Aljabar - Fungsi Kuadrat &amp; Translasi Grafik, Stewart Bagian 3.1)
==============================================================================
Soal: Nyatakan fungsi kuadrat berikut ke dalam bentuk standar dan gambarkan
pergeserannya terhadap fungsi dasar f(x) = x^2 pada interval [-2, 5]:


\>reset; aspect(1.5);

\>plot2d("x^2", -2, 5, -4, 10, color=blue, style="--", grid=6, xl="x", yl="y");

\>plot2d("(x-2)^2 - 3", \>add, color=red, thickness=2);

\>plot2d([0, 2], [0, -3], \>points, \>add, color=black);

\>label("Puncak Awal (0,0)", 0, 0, pos="cl", offset=15);

\>label("Puncak Baru (2,-3)", 2, -3, pos="lc", offset=15);

\>labelbox(["f(x) = x^2", "g(x) = (x-2)^2 - 3"], styles=["--", "-"], colors=[blue, red]):


==============================================================================
CONTOH 2 (Aljabar - Fungsi Rasional dan Analisis Asimtot, Stewart Bagian 3.6)
==============================================================================
Soal: Tentukan asimtot tegak, asimtot datar, dan titik potong sumbu dari fungsi:


kemudian gambarkan kurvanya beserta garis-garis asimtotnya.


\>reset; aspect(1.5);

\>plot2d("(2\*x - 1)/(x - 2)", -5, 9, -8, 12, color=blue, thickness=2, grid=6);

\>plot2d("2", \>add, color=darkgreen, style="-.");


    Variable darkgreen not found!
    Error in:
    plot2d("2", &gt;add, color=darkgreen, style="-."); ...
                                     ^

\>xgrid([2], color=red, style="--");


    Argument style not in parameter list of function xgrid.
    
    Parameters:
    xx, f, grid, ticks, color, xt, ylevel, textcolor
    
    Error in:
    xgrid([2], color=red, style="--"); ...
                                     ^

\>plot2d([0.5, 0], [0, 0.5], \>points, \>add, color=orange);

\>label("Titik Potong (0.5, 0)", 0.5, 0, pos="tr", offset=15):


==============================================================================
CONTOH 3 (Aljabar - Fungsi Eksponensial &amp; Logaritma Invers, Stewart Bab 4)
==============================================================================
Soal: Gambarkan fungsi eksponensial dan invers logaritmanya beserta garis y = x:


\>reset; aspect(1);

\>plot2d("exp(x)", -3, 4, -3, 4, color=blue, thickness=2, grid=6);

\>plot2d("log(x)", 0.01, 4, \>add, color=red, thickness=2);

\>plot2d("x", -3, 4, \>add, color=gray, style="--");

\>plot2d([0, 1], [1, 0], \>points, \>add, color=black);

\>labelbox(["y = exp(x)", "y = ln(x)", "y = x"], styles=["-", "-", "--"], colors=[blue, red, gray]):


==============================================================================
CONTOH 4 (Trigonometri - Gelombang Sinusoidal &amp; Fase, Stewart Bagian 6.3)
==============================================================================
Soal: Tentukan amplitudo, periode, dan pergeseran fase dari gelombang berikut:


lalu bandingkan dengan grafik dasar y = sin(x) pada [-pi/2, 2*pi].


\>reset; aspect(1.6);

\>plot2d("sin(x)", -pi/2, 2\*pi, -3.6, 3.6, color=gray, style="--", grid=6);

\>plot2d("3\*sin(2\*(x - pi/4))", \>add, color=teal, thickness=2);


    Variable teal not found!
    Error in:
    plot2d("3*sin(2*(x - pi/4))", &gt;add, color=teal, thickness=2); ...
                                                  ^

\>labelbox(["y = sin(x)", "y = 3 sin(2(x - pi/4))"], styles=["--", "-"], colors=[gray, teal]):


    Variable teal not found!
    Error in:
    ...  pi/4))"], styles=["--", "-"], colors=[gray, teal]): ...
                                                         ^

==============================================================================
CONTOH 5 (Koordinat Polar - Kurva Mawar Empat Daun, Stewart Bagian 8.2)
==============================================================================
Soal: Sketsakan kurva polar mawar empat daun (four-leaved rose):


\>reset; aspect(1);

\>t = linspace(0, 2\*pi, 1000);

\>r = cos(2\*t);

\>x = r \* cos(t); y = r \* sin(t);

\>plot2d(x, y, r=1.2, \>filled, fillcolor=lightorange, color=purple, thickness=2, grid=6):


    Variable purple not found!
    Error in:
    ... 1.2, &gt;filled, fillcolor=lightorange, color=purple, thickness=2 ...
                                                         ^

==============================================================================
CONTOH 6 (Persamaan Parametrik - Kurva Sikloida, Stewart Bagian 8.4)
==============================================================================
Soal: Gambarkan dua lengkungan penuh lintasan kurva sikloida dengan jari-jari a = 2:


\>reset; aspect(2.2);

\>t = linspace(0, 4\*pi, 800);

\>x = 2\*(t - sin(t)); y = 2\*(1 - cos(t));

\>plot2d(x, y, a=-0.5, b=26, c=-0.5, d=4.8, color=orange, thickness=2, grid=6);

\>plot2d([0, 2\*pi, 4\*pi, 6\*pi, 8\*pi], [0, 4, 0, 4, 0], \>points, \>add, color=red):


==============================================================================
CONTOH 7 (Kalkulus Diferensial - Ekstrem Lokal &amp; Titik Belok)
==============================================================================
Soal: Analisis perilaku kurva f(x) = x^3 - 3x menggunakan turunan pertama &amp; kedua:


\>reset; aspect(1.5);

\>function f(x) &= x^3 - 3\*x;

\>plot2d(f, -2.2, 2.2, -6.5, 6.5, color=black, thickness=2, grid=6);

\>plot2d(&diff(f(x), x), \>add, color=blue, style="--");

\>plot2d(&diff(f(x), x, 2), \>add, color=green, style="-.");

\>plot2d([-1, 1, 0], [2, -2, 0], \>points, \>add, color=red);

\>labelbox(["f(x)", "f'(x)", "f''(x)"], styles=["-", "--", "-."], colors=[black, blue, green]):


==============================================================================
CONTOH 8 (Kalkulus Integral - Luas Daerah &amp; Arsiran Wilayah)
==============================================================================
Soal: Arsir dan hitung luas daerah di bawah kurva pada interval [0, 2*pi]:


\>reset; aspect(1.6);

\>x = linspace(0, 2\*pi, 400); y = sin(x) + 1;

\>plot2d([0, x, 2\*pi], [0, y, 0], a=-0.5, b=7, c=-0.3, d=2.5, \>filled, fillcolor=lightblue, color=blue, thickness=2, grid=6);

\>luas &= integrate(sin(x)+1, x, 0, 2\*pi);

\>label("Luas = 2\*pi = " + print(luas(), 4), 2.5, 0.6):


==============================================================================
CONTOH 9 (Irisan Kerucut - Plot Implisit Hiperbola, Stewart Bagian 12.3)
==============================================================================
Soal: Gambarkan grafik hiperbola implisit (level=0) beserta garis asimtotnya:


\>reset; aspect(1.2);

\>plot2d("x^2/9 - y^2/4 - 1", a=-6, b=6, c=-5, d=5, level=0, contourcolor=red, contourwidth=2, grid=6);

\>plot2d(["(2/3)\*x", "-(2/3)\*x"], \>add, color=blue, style="--");

\>c0 = sqrt(9 + 4);

\>plot2d([-3, 3, -c0, c0], [0, 0, 0, 0], \>points, \>add, color=black):


==============================================================================
CONTOH 10 (Statistika - Histogram Data Acak &amp; Kurva Distribusi Normal)
==============================================================================
Soal: Bangkitkan 2000 data acak N(0,1), plot histogram dan kurva PDF teoretis:


\>reset; aspect(1.5);

\>r = normal(1, 2000);

\>plot2d(r, histogram=25, \>distribution, color=lightgray, grid=6);

\>plot2d("qnormal(x, 0, 1)", \>add, color=red, thickness=2):


# Lanjutan Praktikum EMT: Variasi Grafik 2D Lanjutan (Aljabar, Kalkulus, Statistika &amp; Kompleks)

==============================================================================
CONTOH 11 (Aljabar - Fungsi Sepotong-sepotong / Piecewise Function, Stewart Bab 2.2)
==============================================================================
Soal: Gambarkan grafik fungsi sepotong-sepotong (piecewise):


\>reset; aspect(1.5);

\>function pw(x) ...  
\>  
<pre class="udf">    if x < 0 then return x + 2;
    elseif x <= 2 then return x^2;
    else return 4;
    endif;
    endfunction
</pre>
\>plot2d("pw", -4, 5, -3, 6, color=blue, thickness=2, grid=6):


==============================================================================
CONTOH 12 (Aljabar - Fungsi Rasional dengan Asimtot Miring, Stewart Bagian 3.6)
==============================================================================
Soal: Gambarkan fungsi rasional dan asimtot miringnya (slant asymptote):


\>reset; aspect(1.3);

\>plot2d("(x^2 - 4\*x - 5)/(x - 3)", -4, 10, -10, 12, color=blue, thickness=2, grid=6);

\>plot2d("x - 1", \>add, color=darkgreen, style="-."); // Asimtot miring y = x - 1


    Variable darkgreen not found!
    Error in:
    plot2d("x - 1", &gt;add, color=darkgreen, style="-."); // Asimtot ...
                                         ^

\>xgrid([3], color=red, style="--"); // Asimtot tegak x = 3


    Argument style not in parameter list of function xgrid.
    
    Parameters:
    xx, f, grid, ticks, color, xt, ylevel, textcolor
    
    Error in:
    xgrid([3], color=red, style="--"); // Asimtot tegak x = 3 ...
                                     ^

\>labelbox(["r(x)", "Asimtot Miring y = x - 1"], styles=["-", "-."], colors=[blue, darkgreen]):


    Variable darkgreen not found!
    Error in:
    ...  1"], styles=["-", "-."], colors=[blue, darkgreen]): ...
                                                         ^

==============================================================================
CONTOH 13 (Trigonometri - Grafik Tangen &amp; Asimtot Tegaknya, Stewart Bagian 6.4)
==============================================================================
Soal: Sketsakan fungsi tangen dan garis-garis asimtot tegaknya pada [-pi, pi]:


\>reset; aspect(1.5);

\>plot2d("tan(x)", -pi, pi, -5, 5, color=purple, thickness=2, grid=6);


    Variable purple not found!
    Error in:
    plot2d("tan(x)", -pi, pi, -5, 5, color=purple, thickness=2, gr ...
                                                 ^

\>xgrid([-pi/2, pi/2], color=red, style="--"):


    Argument style not in parameter list of function xgrid.
    
    Parameters:
    xx, f, grid, ticks, color, xt, ylevel, textcolor
    
    Error in:
    xgrid([-pi/2, pi/2], color=red, style="--"): ...
                                               ^

==============================================================================
CONTOH 14 (Koordinat Polar - Kurva Kardioida / Cardioid, Stewart Bagian 8.2)
==============================================================================
Soal: Gambarkan kurva kardioida dalam koordinat polar:


\>reset; aspect(1);

\>t = linspace(0, 2\*pi, 1000);

\>r = 1 + cos(t);

\>x = r \* cos(t); y = r \* sin(t);

\>plot2d(x, y, a=-0.8, b=2.3, c=-1.5, d=1.5, \>filled, fillcolor=lightred, color=darkred, thickness=2, grid=6):


    Variable lightred not found!
    Error in:
    ... b=2.3, c=-1.5, d=1.5, &gt;filled, fillcolor=lightred, color=darkr ...
                                                         ^

==============================================================================
CONTOH 15 (Persamaan Parametrik - Kurva Lissajous, Stewart Bagian 8.4)
==============================================================================
Soal: Plot kurva harmonik Lissajous dengan perbandingan frekuensi 3 : 4:


\>reset; aspect(1);

\>t = linspace(0, 2\*pi, 1200);

\>plot2d(sin(3\*t), sin(4\*t), r=1.2, color=navy, thickness=2, grid=6):


    Variable navy not found!
    Error in:
    plot2d(sin(3*t), sin(4*t), r=1.2, color=navy, thickness=2, gri ...
                                                ^

==============================================================================
CONTOH 16 (Kalkulus - Aproksimasi Deret Taylor untuk sin(x))
==============================================================================
Soal: Bandingkan grafik sin(x) dengan polinom Taylor orde 1, 3, 5, dan 7 di x = 0:


\>reset; aspect(1.6);

\>plot2d("sin(x)", -2\*pi, 2\*pi, -2, 2, color=black, thickness=2.5, grid=6);

\>plot2d("x", \>add, color=red, style="--");

\>plot2d("x - x^3/6", \>add, color=blue, style="-.");

\>plot2d("x - x^3/6 + x^5/120 - x^7/5040", \>add, color=darkgreen, style=":"):


    Variable darkgreen not found!
    Error in:
    ... ^3/6 + x^5/120 - x^7/5040", &gt;add, color=darkgreen, style=":"): ...
                                                         ^

==============================================================================
CONTOH 17 (Irisan Kerucut &amp; Pertidaksamaan - Arsiran Wilayah Elips &amp; Garis)
==============================================================================
Soal: Arsir daerah irisan di dalam elips dan di atas garis lurus:


\>reset; aspect(1.3);

\>plot2d("max(x^2/16 + y^2/9 - 1, 0.5\*x - y)", a=-5, b=5, c=-4, d=4, level=[-10;0], \>hue, color=lightblue, grid=6);

\>plot2d("x^2/16 + y^2/9 - 1", \>add, level=0, contourcolor=blue, contourwidth=2);

\>plot2d("0.5\*x", \>add, color=red, thickness=2):


    

==============================================================================
CONTOH 18 (Skala Logaritmik - Plot Log-Log Hukum Pangkat, Stewart Bab 4)
==============================================================================
Soal: Plot fungsi pangkat y = 2x^3 dalam skala log-log (logplot=2) agar menjadi linear:


\>reset; aspect(1.5);

\>plot2d("2\*x^3", 1, 100, logplot=2, color=blue, thickness=2, grid=3, xl="log(x)", yl="log(y)"):


    

==============================================================================
CONTOH 19 (Statistika - Diagram Batang &amp; Boxplot Perbandingan Data)
==============================================================================
Soal: Tampilkan perbandingan diagram batang (columnsplot) dan boxplot dua kelompok data:


\>reset; aspect(1.6);

\>figure(1,2);

\>figure(1); columnsplot([12, 25, 18, 30], ["A", "B", "C", "D"], color=skyblue); title("Diagram Batang");

\>figure(2); boxplot([normal(1,100), normal(1,100)+1.5], ["Kelas A", "Kelas B"], color=[lightgreen, lightorange]); title("Boxplot");

\>figure(0):


    

==============================================================================
CONTOH 20 (Analisis Kompleks - Pemetaan Konformal Eksponensial Kompleks, cgrid)
==============================================================================
Soal: Petakan kisi koordinat persegi panjang di bidang-z oleh fungsi w = exp(z):


\>reset; aspect(1);

\>x = linspace(-1, 1, 15); y = linspace(0, pi, 15)';

\>z = x + I\*y;

\>plot2d(exp(z), cgrid=blue, grid=6, xl="Re(w)", yl="Im(w)"):


# Catatan Praktikum: Menggambar Grafik dan Kurva 2D dengan Euler Math Toolbox (EMT)

Integrasi Materi Algebra &amp; Trigonometry (Stewart et al.), Kalkulus, dan Geometri Analitik.
==============================================================================
BAGIAN 1: KONSEP DASAR VISUALISASI 2D (KOORDINAT, ASPEK, KISI, &amp; MULTI-PLOT)
==============================================================================


\>reset; aspect(1.5);

\>plot2d("sin(x)", 0, 2\*pi, -1.2, 1.2, grid=3, xl="x", yl="sin(x)"):

\>figure(2,2); ...  
\>   for n=1 to 4; figure(n); plot2d("x^"+n, -2, 2); end; ...  
\>   figure(0):


==============================================================================
CONTOH 1 (Aljabar - Fungsi Kuadrat &amp; Translasi Grafik, Stewart Bagian 3.1)
==============================================================================
Soal: Nyatakan fungsi kuadrat berikut ke dalam bentuk standar dan gambarkan
pergeserannya terhadap fungsi dasar f(x) = x^2 pada interval [-2, 5]:


\>reset; aspect(1.5);

\>plot2d("x^2", -2, 5, -4, 10, color=blue, style="--", grid=6, xl="x", yl="y");

\>plot2d("(x-2)^2 - 3", \>add, color=red, thickness=2);

\>plot2d([0, 2], [0, -3], \>points, \>add, color=black);

\>label("Puncak Awal (0,0)", 0, 0, pos="cl", offset=15);

\>label("Puncak Baru (2,-3)", 2, -3, pos="lc", offset=15);

\>labelbox(["f(x) = x^2", "g(x) = (x-2)^2 - 3"], styles=["--", "-"], colors=[blue, red]):


==============================================================================
CONTOH 2 (Aljabar - Fungsi Rasional dan Analisis Asimtot, Stewart Bagian 3.6)
==============================================================================
Soal: Tentukan asimtot tegak, asimtot datar, dan titik potong sumbu dari fungsi:


kemudian gambarkan kurvanya beserta garis-garis asimtotnya.


\>reset; aspect(1.5);

\>plot2d("(2\*x - 1)/(x - 2)", -5, 9, -8, 12, color=blue, thickness=2, grid=6);

\>plot2d("2", \>add, color=green, style="-.");

\>plot2d([2, 2], [-8, 12], \>add, color=red, style="--");

\>plot2d([0.5, 0], [0, 0.5], \>points, \>add, color=orange);

\>label("Titik Potong (0.5, 0)", 0.5, 0, pos="tr", offset=15):


==============================================================================
CONTOH 3 (Aljabar - Fungsi Eksponensial &amp; Logaritma Invers, Stewart Bab 4)
==============================================================================
Soal: Gambarkan fungsi eksponensial dan invers logaritmanya beserta garis y = x:


\>reset; aspect(1);

\>plot2d("exp(x)", -3, 4, -3, 4, color=blue, thickness=2, grid=6);

\>plot2d("log(x)", 0.01, 4, \>add, color=red, thickness=2);

\>plot2d("x", -3, 4, \>add, color=gray, style="--");

\>plot2d([0, 1], [1, 0], \>points, \>add, color=black);

\>labelbox(["y = exp(x)", "y = ln(x)", "y = x"], styles=["-", "-", "--"], colors=[blue, red, gray]):


==============================================================================
CONTOH 4 (Trigonometri - Gelombang Sinusoidal &amp; Fase, Stewart Bagian 6.3)
==============================================================================
Soal: Tentukan amplitudo, periode, dan pergeseran fase dari gelombang berikut:


lalu bandingkan dengan grafik dasar y = sin(x) pada [-pi/2, 2*pi].


\>reset; aspect(1.6);

\>plot2d("sin(x)", -pi/2, 2\*pi, -3.6, 3.6, color=gray, style="--", grid=6);

\>plot2d("3\*sin(2\*(x - pi/4))", \>add, color=blue, thickness=2);

\>labelbox(["y = sin(x)", "y = 3 sin(2(x - pi/4))"], styles=["--", "-"], colors=[gray, blue]):


==============================================================================
CONTOH 5 (Koordinat Polar - Kurva Mawar Empat Daun, Stewart Bagian 8.2)
==============================================================================
Soal: Sketsakan kurva polar mawar empat daun (four-leaved rose):


\>reset; aspect(1);

\>t = linspace(0, 2\*pi, 1000);

\>r = cos(2\*t);

\>x = r \* cos(t); y = r \* sin(t);

\>plot2d(x, y, r=1.2, \>filled, fillcolor=lightorange, color=red, thickness=2, grid=6):


==============================================================================
CONTOH 6 (Persamaan Parametrik - Kurva Sikloida, Stewart Bagian 8.4)
==============================================================================
Soal: Gambarkan dua lengkungan penuh lintasan kurva sikloida dengan jari-jari a = 2:


\>reset; aspect(2.2);

\>t = linspace(0, 4\*pi, 800);

\>x = 2\*(t - sin(t)); y = 2\*(1 - cos(t));

\>plot2d(x, y, a=-0.5, b=26, c=-0.5, d=4.8, color=orange, thickness=2, grid=6);

\>plot2d([0, 2\*pi, 4\*pi, 6\*pi, 8\*pi], [0, 4, 0, 4, 0], \>points, \>add, color=red):


==============================================================================
CONTOH 7 (Kalkulus Diferensial - Ekstrem Lokal &amp; Titik Belok)
==============================================================================
Soal: Analisis perilaku kurva f(x) = x^3 - 3x menggunakan turunan pertama &amp; kedua:


\>reset; aspect(1.5);

\>function f(x) &= x^3 - 3\*x;

\>plot2d(f, -2.2, 2.2, -6.5, 6.5, color=black, thickness=2, grid=6);

\>plot2d(&diff(f(x), x), \>add, color=blue, style="--");

\>plot2d(&diff(f(x), x, 2), \>add, color=green, style="-.");

\>plot2d([-1, 1, 0], [2, -2, 0], \>points, \>add, color=red);

\>labelbox(["f(x)", "f'(x)", "f''(x)"], styles=["-", "--", "-."], colors=[black, blue, green]):


==============================================================================
CONTOH 8 (Kalkulus Integral - Luas Daerah &amp; Arsiran Wilayah)
==============================================================================
Soal: Arsir dan hitung luas daerah di bawah kurva pada interval [0, 2*pi]:


\>reset; aspect(1.6);

\>x = linspace(0, 2\*pi, 400); y = sin(x) + 1;

\>plot2d([0, x, 2\*pi], [0, y, 0], a=-0.5, b=7, c=-0.3, d=2.5, \>filled, fillcolor=lightblue, color=blue, thickness=2, grid=6);

\>luas &= integrate(sin(x)+1, x, 0, 2\*pi);

\>label("Luas = 2\*pi = " + print(luas(), 4), 2.5, 0.6):


==============================================================================
CONTOH 9 (Irisan Kerucut - Plot Implisit Hiperbola, Stewart Bagian 12.3)
==============================================================================
Soal: Gambarkan grafik hiperbola implisit (level=0) beserta garis asimtotnya:


\>reset; aspect(1.2);

\>plot2d("x^2/9 - y^2/4 - 1", a=-6, b=6, c=-5, d=5, level=0, contourcolor=red, contourwidth=2, grid=6);

\>plot2d(["(2/3)\*x", "-(2/3)\*x"], \>add, color=blue, style="--");

\>c0 = sqrt(9 + 4);

\>plot2d([-3, 3, -c0, c0], [0, 0, 0, 0], \>points, \>add, color=black):


==============================================================================
CONTOH 10 (Statistika - Histogram Data Acak &amp; Kurva Distribusi Normal)
==============================================================================
Soal: Bangkitkan 2000 data acak N(0,1), plot histogram dan kurva PDF teoretis:


\>reset; aspect(1.5);

\>r = normal(1, 2000);

\>plot2d(r, histogram=25, \>distribution, color=lightgray, grid=6);

\>plot2d("qnormal(x, 0, 1)", \>add, color=red, thickness=2):


==============================================================================
CONTOH 11 (Aljabar - Fungsi Sepotong-sepotong / Piecewise Function, Stewart Bab 2.2)
==============================================================================
Soal: Gambarkan grafik fungsi sepotong-sepotong (piecewise):


\>reset; aspect(1.5);

\>function pw(x) ...  
\>  
<pre class="udf">    if x < 0 then return x + 2;
    elseif x <= 2 then return x^2;
    else return 4;
    endif;
    endfunction
</pre>
\>plot2d("pw", -4, 5, -3, 6, color=blue, thickness=2, grid=6):


==============================================================================
CONTOH 12 (Aljabar - Fungsi Rasional dengan Asimtot Miring, Stewart Bagian 3.6)
==============================================================================
Soal: Gambarkan fungsi rasional dan asimtot miringnya (slant asymptote):


\>reset; aspect(1.3);

\>plot2d("(x^2 - 4\*x - 5)/(x - 3)", -4, 10, -10, 12, color=blue, thickness=2, grid=6);

\>plot2d("x - 1", \>add, color=green, style="-.");

\>plot2d([3, 3], [-10, 12], \>add, color=red, style="--");

\>labelbox(["r(x)", "Asimtot Miring y = x - 1"], styles=["-", "-."], colors=[blue, green]):


==============================================================================
CONTOH 13 (Trigonometri - Grafik Tangen &amp; Asimtot Tegaknya, Stewart Bagian 6.4)
==============================================================================
Soal: Sketsakan fungsi tangen dan garis-garis asimtot tegaknya pada [-pi, pi]:


\>reset; aspect(1.5);

\>plot2d("tan(x)", -pi, pi, -5, 5, color=blue, thickness=2, grid=6);

\>plot2d([-pi/2, -pi/2], [-5, 5], \>add, color=red, style="--");

\>plot2d([pi/2, pi/2], [-5, 5], \>add, color=red, style="--"):


==============================================================================
CONTOH 14 (Koordinat Polar - Kurva Kardioida / Cardioid, Stewart Bagian 8.2)
==============================================================================
Soal: Gambarkan kurva kardioida dalam koordinat polar:


\>reset; aspect(1);

\>t = linspace(0, 2\*pi, 1000);

\>r = 1 + cos(t);

\>x = r \* cos(t); y = r \* sin(t);

\>plot2d(x, y, a=-0.8, b=2.3, c=-1.5, d=1.5, \>filled, fillcolor=lightred, color=red, thickness=2, grid=6):


    Variable lightred not found!
    Error in:
    ... b=2.3, c=-1.5, d=1.5, &gt;filled, fillcolor=lightred, color=red,  ...
                                                         ^

==============================================================================
CONTOH 15 (Persamaan Parametrik - Kurva Lissajous, Stewart Bagian 8.4)
==============================================================================
Soal: Plot kurva harmonik Lissajous dengan perbandingan frekuensi 3 : 4:


\>reset; aspect(1);

\>t = linspace(0, 2\*pi, 1200);

\>plot2d(sin(3\*t), sin(4\*t), r=1.2, color=blue, thickness=2, grid=6):


==============================================================================
CONTOH 16 (Kalkulus - Aproksimasi Deret Taylor untuk sin(x))
==============================================================================
Soal: Bandingkan grafik sin(x) dengan polinom Taylor orde 1, 3, 5, dan 7 di x = 0:


\>reset; aspect(1.6);

\>plot2d("sin(x)", -2\*pi, 2\*pi, -2, 2, color=black, thickness=2.5, grid=6);

\>plot2d("x", \>add, color=red, style="--");

\>plot2d("x - x^3/6", \>add, color=blue, style="-.");

\>plot2d("x - x^3/6 + x^5/120 - x^7/5040", \>add, color=green, style=":"):


==============================================================================
CONTOH 17 (Irisan Kerucut &amp; Pertidaksamaan - Arsiran Wilayah Elips &amp; Garis)
==============================================================================
Soal: Arsir daerah irisan di dalam elips dan di atas garis lurus:


\>reset; aspect(1.3);

\>plot2d("max(x^2/16 + y^2/9 - 1, 0.5\*x - y)", a=-5, b=5, c=-4, d=4, level=[-10;0], \>hue, color=lightblue, grid=6);

\>plot2d("x^2/16 + y^2/9 - 1", \>add, level=0, contourcolor=blue, contourwidth=2);

\>plot2d("0.5\*x", \>add, color=red, thickness=2):


==============================================================================
CONTOH 18 (Skala Logaritmik - Plot Log-Log Hukum Pangkat, Stewart Bab 4)
==============================================================================
Soal: Plot fungsi pangkat y = 2x^3 dalam skala log-log (logplot=2) agar menjadi linear:


\>reset; aspect(1.5);

\>plot2d("2\*x^3", 1, 100, logplot=2, color=blue, thickness=2, grid=3, xl="log(x)", yl="log(y)"):


==============================================================================
CONTOH 19 (Statistika - Diagram Batang &amp; Boxplot Perbandingan Data)
==============================================================================
Soal: Tampilkan perbandingan diagram batang (columnsplot) dan boxplot dua kelompok data:


\>reset; aspect(1.6);

\>figure(1,2);

\>figure(1); columnsplot([12, 25, 18, 30], ["A", "B", "C", "D"], color=lightblue); title("Diagram Batang");

\>figure(2); boxplot([normal(1,100), normal(1,100)+1.5], ["Kelas A", "Kelas B"], color=[lightgreen, lightorange]); title("Boxplot");


    Argument color not in parameter list of function boxplot.
    
    Parameters:
    data, lab, style, textcolor, outliers, pointstyle, range ..
    
    
    Error in:
    ...  A", "Kelas B"], color=[lightgreen, lightorange]); title("Boxp ...
                                                         ^

\>figure(0):


==============================================================================
CONTOH 20 (Analisis Kompleks - Pemetaan Konformal Eksponensial Kompleks, cgrid)
==============================================================================
Soal: Petakan kisi koordinat persegi panjang di bidang-z oleh fungsi w = exp(z):


\>reset; aspect(1);

\>x = linspace(-1, 1, 15); y = linspace(0, pi, 15)';

\>z = x + I\*y;

\>plot2d(exp(z), cgrid=blue, grid=6, xl="Re(w)", yl="Im(w)"):


==============================================================================
BAGIAN 1: KONSEP DASAR VISUALISASI 2D (KOORDINAT, ASPEK, KISI, &amp;
MULTI-PLOT)
==============================================================================
Penjelasan: Perintah reset() mengembalikan pengaturan jendela grafik
ke kondisi awal. Fungsi aspect(1.5) mengatur rasio lebar terhadap
tinggi sebesar 1.5 : 1. Parameter grid=3 menampilkan sumbu koordinat
di bagian dalam, sedangkan xl dan yl memberikan label pada sumbu x dan
y. Akhiran titik dua (:) menyisipkan grafik ke notebook.


\>reset; aspect(1.5);

\>plot2d("sin(x)", 0, 2\*pi, -1.2, 1.2, grid=3, xl="x", yl="sin(x)"):


Penjelasan:
Fungsi figure(2,2) membagi area grafik menjadi grid 2 baris x 2 kolom (4 sub-plot).
Perulangan for memplot keluarga fungsi pangkat x^1 sampai x^4 pada masing-masing panel,
lalu figure(0) mengembalikan fokus jendela ke pengaturan standar.


\>figure(2,2); ...  
\>   for n=1 to 4; figure(n); plot2d("x^"+n, -2, 2); end; ...  
\>   figure(0):


==============================================================================
CONTOH 1 (Aljabar - Fungsi Kuadrat &amp; Translasi Grafik, Stewart Bagian 3.1)
==============================================================================
Soal: Nyatakan fungsi kuadrat berikut ke dalam bentuk standar dan gambarkan
pergeserannya terhadap fungsi dasar f(x) = x^2 pada interval [-2, 5]:


Penjelasan:
Dengan melengkapkan kuadrat sempurna, g(x) bergeser 2 satuan ke kanan dan 3 satuan ke bawah
dari titik puncak awal (0,0) menuju titik puncak baru (2,-3). Flag &gt;add menumpuk grafik
kedua di atas grafik pertama, &gt;points menandai koordinat puncak, dan labelbox() membuat legenda.


\>reset; aspect(1.5);

\>plot2d("x^2", -2, 5, -4, 10, color=blue, style="--", grid=6, xl="x", yl="y");

\>plot2d("(x-2)^2 - 3", \>add, color=red, thickness=2);

\>plot2d([0, 2], [0, -3], \>points, \>add, color=black);

\>label("Puncak Awal (0,0)", 0, 0, pos="cl", offset=15);

\>label("Puncak Baru (2,-3)", 2, -3, pos="lc", offset=15);

\>labelbox(["f(x) = x^2", "g(x) = (x-2)^2 - 3"], styles=["--", "-"], colors=[blue, red]):


==============================================================================
CONTOH 2 (Aljabar - Fungsi Rasional dan Analisis Asimtot, Stewart Bagian 3.6)
==============================================================================
Soal: Tentukan asimtot tegak, asimtot datar, dan titik potong sumbu dari fungsi:


kemudian gambarkan kurvanya beserta garis-garis asimtotnya.


Penjelasan:
Penyebut bernilai nol saat x = 2 sehingga menjadi asimtot tegak (digambar dengan segmen
garis vertikal [2,2] pada rentang y [-8,12]). Perbandingan koefisien pangkat tertinggi
menghasilkan asimtot datar y = 2. Titik potong sumbu-x berada di (0.5, 0) dan sumbu-y di (0, 0.5).


\>reset; aspect(1.5);

\>plot2d("(2\*x - 1)/(x - 2)", -5, 9, -8, 12, color=blue, thickness=2, grid=6);

\>plot2d("2", \>add, color=green, style="-.");

\>plot2d([2, 2], [-8, 12], \>add, color=red, style="--");

\>plot2d([0.5, 0], [0, 0.5], \>points, \>add, color=orange);

\>label("Titik Potong (0.5, 0)", 0.5, 0, pos="tr", offset=15):


==============================================================================
CONTOH 3 (Aljabar - Fungsi Eksponensial &amp; Logaritma Invers, Stewart Bab 4)
==============================================================================
Soal: Gambarkan fungsi eksponensial dan invers logaritmanya beserta garis y = x:


Penjelasan:
Fungsi f(x) = exp(x) dan inversnya g(x) = ln(x) bersifat simetris terhadap garis cermin y = x.
Rasio aspect(1) wajib digunakan agar kemiringan 45 derajat terlihat proporsional.


\>reset; aspect(1);

\>plot2d("exp(x)", -3, 4, -3, 4, color=blue, thickness=2, grid=6);

\>plot2d("log(x)", 0.01, 4, \>add, color=red, thickness=2);

\>plot2d("x", -3, 4, \>add, color=gray, style="--");

\>plot2d([0, 1], [1, 0], \>points, \>add, color=black);

\>labelbox(["y = exp(x)", "y = ln(x)", "y = x"], styles=["-", "-", "--"], colors=[blue, red, gray]):


==============================================================================
CONTOH 4 (Trigonometri - Gelombang Sinusoidal &amp; Fase, Stewart Bagian 6.3)
==============================================================================
Soal: Tentukan amplitudo, periode, dan pergeseran fase dari gelombang berikut:


lalu bandingkan dengan grafik dasar y = sin(x) pada [-pi/2, 2*pi].


Penjelasan:
Gelombang memiliki amplitudo A = 3 (tinggi puncak 3 dan lembah -3), periode T = 2*pi/2 = pi
(dua siklus penuh dalam 2*pi), serta pergeseran fase sejauh pi/4 satuan ke arah kanan.


\>reset; aspect(1.6);

\>plot2d("sin(x)", -pi/2, 2\*pi, -3.6, 3.6, color=gray, style="--", grid=6);

\>plot2d("3\*sin(2\*(x - pi/4))", \>add, color=blue, thickness=2);

\>labelbox(["y = sin(x)", "y = 3 sin(2(x - pi/4))"], styles=["--", "-"], colors=[gray, blue]):


==============================================================================
CONTOH 5 (Koordinat Polar - Kurva Mawar Empat Daun, Stewart Bagian 8.2)
==============================================================================
Soal: Sketsakan kurva polar mawar empat daun (four-leaved rose):


Penjelasan:
Persamaan polar r = cos(n*theta) dengan n genap (n = 2) menghasilkan 2n = 4 kelopak.
Koordinat polar dikonversi ke Kartesius melalui x = r*cos(t) dan y = r*sin(t), lalu diisi
warna menggunakan flag &gt;filled dan fillcolor=lightorange.


\>reset; aspect(1);

\>t = linspace(0, 2\*pi, 1000);

\>r = cos(2\*t);

\>x = r \* cos(t); y = r \* sin(t);

\>plot2d(x, y, r=1.2, \>filled, fillcolor=lightorange, color=red, thickness=2, grid=6):


==============================================================================
CONTOH 6 (Persamaan Parametrik - Kurva Sikloida, Stewart Bagian 8.4)
==============================================================================
Soal: Gambarkan dua lengkungan penuh lintasan kurva sikloida dengan jari-jari a = 2:


Penjelasan:
Sikloida merupakan lintasan suatu titik pada tepi lingkaran berjari-jari a = 2 yang menggelinding
tanpa selip sepanjang sumbu-x. Satu putaran penuh (2*pi) mencapai tinggi maksimum 2a = 4.


\>reset; aspect(2.2);

\>t = linspace(0, 4\*pi, 800);

\>x = 2\*(t - sin(t)); y = 2\*(1 - cos(t));

\>plot2d(x, y, a=-0.5, b=26, c=-0.5, d=4.8, color=orange, thickness=2, grid=6);

\>plot2d([0, 2\*pi, 4\*pi, 6\*pi, 8\*pi], [0, 4, 0, 4, 0], \>points, \>add, color=red):


==============================================================================
CONTOH 7 (Kalkulus Diferensial - Ekstrem Lokal &amp; Titik Belok)
==============================================================================
Soal: Analisis perilaku kurva f(x) = x^3 - 3x menggunakan turunan pertama &amp; kedua:


Penjelasan:
Operator &amp;= mendefinisikan fungsi simbolik Maxima, dan &amp;diff() menghitung turunannya secara analitik.
Titik kritis terjadi saat f'(x) = 0 di x = -1 (maksimum lokal (-1,2)) dan x = 1 (minimum lokal (1,-2)),
sedangkan titik belok terjadi saat f''(x) = 0 di titik asal (0,0).


\>reset; aspect(1.5);

\>function f(x) &= x^3 - 3\*x;

\>plot2d(f, -2.2, 2.2, -6.5, 6.5, color=black, thickness=2, grid=6);

\>plot2d(&diff(f(x), x), \>add, color=blue, style="--");

\>plot2d(&diff(f(x), x, 2), \>add, color=green, style="-.");

\>plot2d([-1, 1, 0], [2, -2, 0], \>points, \>add, color=red);

\>labelbox(["f(x)", "f'(x)", "f''(x)"], styles=["-", "--", "-."], colors=[black, blue, green]):


==============================================================================
CONTOH 8 (Kalkulus Integral - Luas Daerah &amp; Arsiran Wilayah)
==============================================================================
Soal: Arsir dan hitung luas daerah di bawah kurva pada interval [0, 2*pi]:


Penjelasan:
Poligon tertutup dibentuk dengan menambahkan titik awal (0,0) dan titik akhir (2*pi,0) pada vektor
koordinat lalu diarsir dengan &gt;filled. Fungsi simbolik integrate() menghitung luas eksak sebesar 2*pi.


\>reset; aspect(1.6);

\>x = linspace(0, 2\*pi, 400); y = sin(x) + 1;

\>plot2d([0, x, 2\*pi], [0, y, 0], a=-0.5, b=7, c=-0.3, d=2.5, \>filled, fillcolor=lightblue, color=blue, thickness=2, grid=6);

\>luas &= integrate(sin(x)+1, x, 0, 2\*pi);

\>label("Luas = 2\*pi = " + print(luas(), 4), 2.5, 0.6):


==============================================================================
CONTOH 9 (Irisan Kerucut - Plot Implisit Hiperbola, Stewart Bagian 12.3)
==============================================================================
Soal: Gambarkan grafik hiperbola implisit (level=0) beserta garis asimtotnya:


Penjelasan:
Parameter level=0 memerintahkan plot2d() mencari kurva kontur di mana f(x,y) = 0.
Hiperbola horizontal ini memiliki titik puncak di (+-3, 0), titik fokus di (+-sqrt(13), 0),
serta dua garis asimtot miring y = +- (2/3)x.


\>reset; aspect(1.2);

\>plot2d("x^2/9 - y^2/4 - 1", a=-6, b=6, c=-5, d=5, level=0, contourcolor=red, contourwidth=2, grid=6);

\>plot2d(["(2/3)\*x", "-(2/3)\*x"], \>add, color=blue, style="--");

\>c0 = sqrt(9 + 4);

\>plot2d([-3, 3, -c0, c0], [0, 0, 0, 0], \>points, \>add, color=black):


==============================================================================
CONTOH 10 (Statistika - Histogram Data Acak &amp; Kurva Distribusi Normal)
==============================================================================
Soal: Bangkitkan 2000 data acak N(0,1), plot histogram dan kurva PDF teoretis:


Penjelasan:
Fungsi normal(1, 2000) membangkitkan 2000 sampel acak distribusi normal standar.
Parameter histogram=25 dan &gt;distribution menyusun histogram frekuensi relatif dalam 25 kelas,
lalu kurva fungsi kepadatan peluang teoretis qnormal(x,0,1) ditumpangkan untuk validasi.


\>reset; aspect(1.5);

\>r = normal(1, 2000);

\>plot2d(r, histogram=25, \>distribution, color=lightgray, grid=6);

\>plot2d("qnormal(x, 0, 1)", \>add, color=red, thickness=2):


==============================================================================
CONTOH 11 (Aljabar - Fungsi Sepotong-sepotong / Piecewise Function, Stewart Bab 2.2)
==============================================================================
Soal: Gambarkan grafik fungsi sepotong-sepotong (piecewise):


Penjelasan:
Fungsi multi-aturan didefinisikan menggunakan struktur percabangan if-elseif-else-endif
pada blok function pw(x), kemudian dipanggil dengan menuliskan nama fungsinya "pw" di plot2d().


\>reset; aspect(1.5);

\>function pw(x) ...  
\>  
<pre class="udf">    if x < 0 then return x + 2;
    elseif x <= 2 then return x^2;
    else return 4;
    endif;
    endfunction
</pre>
\>plot2d("pw", -4, 5, -3, 6, color=blue, thickness=2, grid=6):


==============================================================================
CONTOH 12 (Aljabar - Fungsi Rasional dengan Asimtot Miring, Stewart Bagian 3.6)
==============================================================================
Soal: Gambarkan fungsi rasional dan asimtot miringnya (slant asymptote):


Penjelasan:
Karena derajat pembilang (2) lebih besar satu tingkat dari penyebut (1), pembagian polinomial
menghasilkan asimtot miring y = x - 1 dan asimtot tegak di pembuat nol penyebut x = 3.


\>reset; aspect(1.3);

\>plot2d("(x^2 - 4\*x - 5)/(x - 3)", -4, 10, -10, 12, color=blue, thickness=2, grid=6);

\>plot2d("x - 1", \>add, color=green, style="-.");

\>plot2d([3, 3], [-10, 12], \>add, color=red, style="--");

\>labelbox(["r(x)", "Asimtot Miring y = x - 1"], styles=["-", "-."], colors=[blue, green]):


==============================================================================
CONTOH 13 (Trigonometri - Grafik Tangen &amp; Asimtot Tegaknya, Stewart Bagian 6.4)
==============================================================================
Soal: Sketsakan fungsi tangen dan garis-garis asimtot tegaknya pada [-pi, pi]:


Penjelasan:
Fungsi tan(x) = sin(x)/cos(x) tidak terdefinisi ketika cos(x) = 0, sehingga memiliki asimtot
tegak berulang pada x = -pi/2 dan x = pi/2 dalam interval [-pi, pi].


\>reset; aspect(1.5);

\>plot2d("tan(x)", -pi, pi, -5, 5, color=blue, thickness=2, grid=6);

\>plot2d([-pi/2, -pi/2], [-5, 5], \>add, color=red, style="--");

\>plot2d([pi/2, pi/2], [-5, 5], \>add, color=red, style="--"):


==============================================================================
CONTOH 14 (Koordinat Polar - Kurva Kardioida / Cardioid, Stewart Bagian 8.2)
==============================================================================
Soal: Gambarkan kurva kardioida dalam koordinat polar:


Penjelasan:
Kurva berbentuk jantung (kardioida) ini terbentuk dari r = a(1 + cos(theta)) dengan a = 1,
memiliki titik puncak terjauh di koordinat (2, 0) dan titik lancip (cusp) di titik asal (0, 0).


\>reset; aspect(1);

\>t = linspace(0, 2\*pi, 1000);

\>r = 1 + cos(t);

\>x = r \* cos(t); y = r \* sin(t);

\>plot2d(x, y, a=-0.8, b=2.3, c=-1.5, d=1.5, \>filled, fillcolor=lightorange, color=red, thickness=2, grid=6):


==============================================================================
CONTOH 15 (Persamaan Parametrik - Kurva Lissajous, Stewart Bagian 8.4)
==============================================================================
Soal: Plot kurva harmonik Lissajous dengan perbandingan frekuensi 3 : 4:


Penjelasan:
Kurva Lissajous menggambarkan superposisi dua getaran harmonik yang saling tegak lurus.
Perbandingan frekuensi sudut 3 : 4 menghasilkan lintasan tertutup dengan 3 simpul horizontal
dan 4 simpul vertikal.


\>reset; aspect(1);

\>t = linspace(0, 2\*pi, 1200);

\>plot2d(sin(3\*t), sin(4\*t), r=1.2, color=blue, thickness=2, grid=6):


==============================================================================
CONTOH 16 (Kalkulus - Aproksimasi Deret Taylor untuk sin(x))
==============================================================================
Soal: Bandingkan grafik sin(x) dengan polinom Taylor orde 1, 3, 5, dan 7 di x = 0:


Penjelasan:
Semakin tinggi orde polinomial Taylor yang digunakan (dari orde 1 hingga orde 7), semakin
lebar interval di sekitar x = 0 di mana kurva hampiran berimpit sempurna dengan kurva sin(x).


\>reset; aspect(1.6);

\>plot2d("sin(x)", -2\*pi, 2\*pi, -2, 2, color=black, thickness=2.5, grid=6);

\>plot2d("x", \>add, color=red, style="--");

\>plot2d("x - x^3/6", \>add, color=blue, style="-.");

\>plot2d("x - x^3/6 + x^5/120 - x^7/5040", \>add, color=green, style=":"):


==============================================================================
CONTOH 17 (Irisan Kerucut &amp; Pertidaksamaan - Arsiran Wilayah Elips &amp; Garis)
==============================================================================
Soal: Arsir daerah irisan di dalam elips dan di atas garis lurus:


Penjelasan:
Dua pertidaksamaan g1(x,y) &lt;= 0 dan g2(x,y) &lt;= 0 digabungkan menjadi satu kondisi tunggal
max(g1, g2) &lt;= 0. Parameter level=[-10;0] dan &gt;hue mengarsir daerah irisan himpunan penyelesaian.


\>reset; aspect(1.3);

\>plot2d("max(x^2/16 + y^2/9 - 1, 0.5\*x - y)", a=-5, b=5, c=-4, d=4, level=[-10;0], \>hue, color=lightblue, grid=6);

\>plot2d("x^2/16 + y^2/9 - 1", \>add, level=0, contourcolor=blue, contourwidth=2);

\>plot2d("0.5\*x", \>add, color=red, thickness=2):


==============================================================================
CONTOH 18 (Skala Logaritmik - Plot Log-Log Hukum Pangkat, Stewart Bab 4)
==============================================================================
Soal: Plot fungsi pangkat y = 2x^3 dalam skala log-log (logplot=2) agar menjadi linear:


Penjelasan:
Parameter logplot=2 mengubah kedua sumbu (x dan y) menjadi skala logaritmik basis 10.
Akibatnya, kurva pangkat y = 2x^3 tertransformasi menjadi garis lurus dengan gradien m = 3.


\>reset; aspect(1.5);

\>plot2d("2\*x^3", 1, 100, logplot=2, color=blue, thickness=2, grid=3, xl="log(x)", yl="log(y)"):


==============================================================================
CONTOH 19 (Statistika - Diagram Batang &amp; Boxplot Perbandingan Data)
==============================================================================
Soal: Tampilkan perbandingan diagram batang (columnsplot) dan boxplot dua kelompok data:


Penjelasan:
Sub-plot kiri menampilkan diagram batang menggunakan columnsplot() untuk empat kategori data.
Sub-plot kanan menampilkan diagram kotak-garis menggunakan boxplot() untuk membandingkan median,
kuartil bawah/atas (Q1 &amp; Q3), dan pencilan antara dua distribusi sampel acak.


\>reset; aspect(1.6);

\>figure(1,2);

\>figure(1); columnsplot([12, 25, 18, 30], ["A", "B", "C", "D"], color=lightblue); title("Diagram Batang");

\>figure(2); boxplot([normal(1,100), normal(1,100)+1.5], ["Kelas A", "Kelas B"]); title("Boxplot");

\>figure(0):


==============================================================================
CONTOH 20 (Analisis Kompleks - Pemetaan Konformal Eksponensial Kompleks, cgrid)
==============================================================================
Soal: Petakan kisi koordinat persegi panjang di bidang-z oleh fungsi w = exp(z):


Penjelasan:
Kisi garis lurus x = konstan dan y = konstan pada bidang kompleks z = x + iy dipetakan oleh
fungsi eksponensial w = exp(z) menjadi lingkaran konsentris berjari-jari e^x dan sinar-sinar
radial bersudut y yang saling berpotongan tegak lurus (pemetaan konformal) via cgrid=blue.


\>reset; aspect(1);

\>x = linspace(-1, 1, 15); y = linspace(0, pi, 15)';

\>z = x + I\*y;

\>plot2d(exp(z), cgrid=blue, grid=6, xl="Re(w)", yl="Im(w)"):


# Rujukan Lengkap Fungsi plot2d()

  function plot2d (xv, yv, btest, a, b, c, d, xmin, xmax, r, n,  ..  
  logplot, grid, frame, framecolor, square, color, thickness, style,  

..


  auto, add, user, delta, points, addpoints, pointstyle, bar,
histogram,  ..


  distribution, even, steps, own, adaptive, hue, level, contour,  ..


  nc, filled, fillcolor, outline, title, xl, yl, maps, contourcolor,
..


  contourwidth, ticks, margin, clipping, cx, cy, insimg, spectral,  ..


  cgrid, vertical, smaller, dl, niveau, levels)


Fungsi plot serbaguna untuk memplot pada bidang datar (plot 2D).
Fungsi ini dapat


membuat plot fungsi satu variabel, plot data, kurva pada bidang datar,
plot batang, kisi


bilangan kompleks, serta plot implisit dari fungsi dua variabel.


Parameter


x,y       : persamaan, fungsi, atau vektor data


a,b,c,d   : area plot (default a=-2, b=2)


r         : jika r diatur, maka a=cx-r, b=cx+r, c=cy-r, d=cy+r


            r dapat berupa vektor [rx,ry] atau vektor
[rx1,rx2,ry1,ry2].


xmin,xmax : rentang parameter untuk kurva


auto      : menentukan rentang y secara otomatis (default)


square    : jika true, mencoba mempertahankan rentang x-y berbentuk
persegi


n         : jumlah interval (default bersifat adaptif)


grid      : 0 = tanpa kisi dan label,


            1 = hanya sumbu,


            2 = kisi normal (lihat di bawah untuk jumlah garis kisi)


            3 = sumbu di bagian dalam


            4 = tanpa kisi


            5 = kisi penuh termasuk margin


            6 = tanda skala (ticks) pada bingkai


            7 = hanya sumbu


            8 = hanya sumbu, sub-tanda skala (sub-ticks)


frame     : 0 = tanpa bingkai


framecolor: warna bingkai dan kisi


margin    : angka antara 0 dan 0.4 untuk margin di sekeliling plot


color     : warna kurva. Jika berupa vektor warna, nilai tersebut akan
digunakan


            untuk setiap baris dalam matriks plot. Dalam kasus plot
titik, parameter ini


            harus berupa vektor kolom. Jika vektor baris atau matriks
warna penuh


            digunakan untuk plot titik, nilai tersebut akan digunakan
untuk setiap titik data.


thickness : ketebalan garis untuk kurva


            Nilai ini dapat kurang dari 1 untuk garis yang sangat
tipis.


style     : gaya plot untuk garis, penanda, dan isian.


            Untuk titik gunakan:


            "[]", "&lt;&gt;", ".", "..", "...",


            "*", "+", "|", "-", "o"


            "[]#", "&lt;&gt;#", "o#" (bentuk terisi/solid)


            "[]w", "&lt;&gt;w", "ow" (tidak transparan)


            Untuk garis gunakan:


            "-", "--", "-.", ".", ".-.", "-.-", "-&gt;"


            Untuk poligon terisi atau plot batang gunakan:


            "#", "#O", "O", "/", "\", "\/",


            "+", "|", "-", "t"


points    : memplot titik tunggal alih-alih segmen garis


addpoints : jika true, memplot segmen garis sekaligus titiknya


add       : menambahkan plot ke dalam plot yang sudah ada


user      : mengaktifkan interaksi pengguna untuk fungsi


delta     : ukuran langkah untuk interaksi pengguna


bar       : plot batang (x adalah batas interval, y adalah nilai
interval)


histogram : memplot frekuensi x dalam n subinterval


distribution=n : memplot distribusi x dengan n subinterval


even      : menggunakan nilai bilangan bulat (integer) untuk histogram
otomatis.


steps     : memplot fungsi sebagai fungsi tangga (steps=1,2)


adaptive  : menggunakan plot adaptif (n adalah jumlah langkah minimal)


level     : memplot garis ketinggian dari fungsi implisit dua variabel


outline   : menggambar batas tepi dari rentang ketinggian.


Jika nilai level berupa matriks 2xn, rentang ketinggian akan digambar


dalam warna tertentu menggunakan gaya isian yang diberikan. Jika
outline bernilai true,


batasnya akan digambar menggunakan warna kontur. Dengan fitur ini,
wilayah nilai


f(x,y) di antara batas-batas tertentu dapat ditandai.


hue       : menambahkan gradasi warna (hue) pada plot ketinggian untuk
mengindikasikan nilai fungsi


contour   : menggunakan plot ketinggian dengan level otomatis


nc        : jumlah garis ketinggian otomatis


title     : judul plot (default "")


xl, yl    : label untuk sumbu x dan sumbu y


smaller   : jika &gt;0, akan tersedia ruang lebih luas di sebelah kiri
untuk label.


vertical  :


  Mengaktifkan atau menonaktifkan label vertikal. Ini mengubah
variabel global


  verticallabels secara lokal untuk satu plot saja. Nilai 1 hanya
mengatur teks


  vertikal, sedangkan nilai 2 menggunakan label numerik vertikal pada
sumbu y.


filled    : mengisi area di bawah plot kurva


fillcolor : warna isian untuk plot batang dan kurva terisi


outline   : garis batas untuk poligon terisi


logplot   : mengatur plot logaritmik


            1 = logplot pada sumbu y,


            2 = logplot pada sumbu xy,


            3 = logplot pada sumbu x


own       :


  Sebuah string yang merujuk pada rutin plot buatan sendiri. Dengan
&gt;user, Anda mendapatkan


  interaksi pengguna yang sama seperti pada plot2d. Rentang akan
diatur sebelum


  setiap pemanggilan fungsi Anda.


maps      : memetakan ekspresi (0 lebih cepat), fungsi selalu
dipetakan.


contourcolor : warna garis kontur


contourwidth : ketebalan garis kontur


clipping  : mengaktifkan/menonaktifkan pemotongan area gambar/clipping
(default bernilai true)


title     :


  Dapat digunakan untuk mendeskripsikan plot. Judul akan muncul di
bagian atas


  plot. Selain itu, label untuk sumbu x dan y dapat ditambahkan dengan


  xl="string" atau yl="string". Label lainnya dapat ditambahkan
menggunakan


  fungsi label() atau labelbox(). Judul dapat berupa string unicode


  atau gambar rumus LaTeX.


cgrid     :


  Menentukan jumlah garis kisi untuk plot kisi bilangan kompleks.


  Nilainya harus merupakan pembagi dari ukuran matriks dikurangi 1
(jumlah


  subinterval). cgrid dapat berupa vektor [cx,cy].


Ikhtisar


Fungsi ini dapat memplot


* 
ekspresi, kumpulan pemanggilan, atau fungsi satu variabel,

* 
kurva parametrik,

* 
data x terhadap data y,

* 
fungsi implisit,

* 
plot batang,
* -


# Rujukan Lengkap Fungsi plot2d()

  function plot2d (xv, yv, btest, a, b, c, d, xmin, xmax, r, n,  ..  
  logplot, grid, frame, framecolor, square, color, thickness, style, ..  
  auto, add, user, delta, points, addpoints, pointstyle, bar, histogram,  ..  
  distribution, even, steps, own, adaptive, hue, level, contour,  ..  
  nc, filled, fillcolor, outline, title, xl, yl, maps, contourcolor, ..  
  contourwidth, ticks, margin, clipping, cx, cy, insimg, spectral,  ..  
  cgrid, vertical, smaller, dl, niveau, levels)  

Multipurpose plot function for plots in the plane (2D plots). This function can do
plots of functions of one variables, data plots, curves in the plane, bar plots, grids
of complex numbers, and implicit plots of functions of two variables.


Parameters




x,y       : equations, functions or data vectors


a,b,c,d   : Plot area (default a=-2,b=2)


r         : if r is set, then a=cx-r, b=cx+r, c=cy-r, d=cy+r


            r can be a vector [rx,ry] or a vector [rx1,rx2,ry1,ry2].


xmin,xmax : range of the parameter for curves


auto      : Determine y-range automatically (default)


square    : if true, try to keep square x-y-ranges


n         : number of intervals (default is adaptive)


grid      : 0 = no grid and labels,


            1 = axis only,


            2 = normal grid (see below for the number of grid lines)


            3 = inside axis


            4 = no grid


            5 = full grid including margin


            6 = ticks at the frame


            7 = axis only


            8 = axis only, sub-ticks


frame     : 0 = no frame


framecolor: color of the frame and the grid


margin    : number between 0 and 0.4 for the margin around the plot


color     : Color of curves. If this is a vector of colors,


            it will be used for each row of a matrix of plots. In the case of


            point plots, it should be a column vector. If a row vector or a


            full matrix of colors is used for point plots, it will be used for


            each data point.


thickness : line thickness for curves


            This value can be smaller than 1 for very thin lines.


style     : Plot style for lines, markers, and fills.


            For points use


            "[]", "&lt;&gt;", ".", "..", "...",


            "*", "+", "|", "-", "o"


            "[]#", "&lt;&gt;#", "o#" (filled shapes)


            "[]w", "&lt;&gt;w", "ow" (non-transparent)


            For lines use


            "-", "--", "-.", ".", ".-.", "-.-", "-&gt;"


            For filled polygons or bar plots use


            "#", "#O", "O", "/", "\", "\/",


            "+", "|", "-", "t"


points    : plot single points instead of line segments


addpoints : if true, plots line segments and points


add       : add the plot to the existing plot


user      : enable user interaction for functions


delta     : step size for user interaction


bar       : bar plot (x are the interval bounds, y the interval values)


histogram : plots the frequencies of x in n subintervals


distribution=n : plots the distribution of x with n subintervals


even      : use inter values for automatic histograms.


steps     : plots the function as a step function (steps=1,2)


adaptive  : use adaptive plots (n is the minimal number of steps)


level     : plot level lines of an implicit function of two variables


outline   : draws boundary of level ranges.




If the level value is a 2xn matrix, ranges of levels will be drawn


in the color using the given fill style. If outline is true, it


will be drawn in the contour color. Using this feature, regions of


f(x,y) between limits can be marked.




hue       : add hue color to the level plot to indicate the function


            value


contour   : Use level plot with automatic levels


nc        : number of automatic level lines


title     : plot title (default "")


xl, yl    : labels for the x- and y-axis


smaller   : if &gt;0, there will be more space to the left for labels.


vertical  :


  Turns vertical labels on or off. This changes the global variable


  verticallabels locally for one plot. The value 1 sets only vertical


  text, the value 2 uses vertical numerical labels on the y axis.


filled    : fill the plot of a curve


fillcolor : fill color for bar and filled curves


outline   : boundary for filled polygons


logplot   : set logarithmic plots


            1 = logplot in y,


            2 = logplot in xy,


            3 = logplot in x


own       :


  A string, which points to an own plot routine. With &gt;user, you get


  the same user interaction as in plot2d. The range will be set


  before each call to your function.


maps      : map expressions (0 is faster), functions are always mapped.


contourcolor : color of contour lines


contourwidth : width of contour lines


clipping  : toggles the clipping (default is true)


title     :


  This can be used to describe the plot. The title will appear above


  the plot. Moreover, a label for the x and y axis can be added with


  xl="string" or yl="string". Other labels can be added with the


  functions label() or labelbox(). The title can be a unicode


  string or an image of a Latex formula.


cgrid     :


  Determines the number of grid lines for plots of complex grids.


  Should be a divisor of the the matrix size minus 1 (number of


  subintervals). cgrid can be a vector [cx,cy].


Overview


The function can plot


* 
expressions, call collections or functions of one variable,

* 
parametric curves,

* 
x data against y data,

* 
implicit functions,

* 
bar plots,

* 
complex grids,

* 
polygons.


If a function or expression for xv is given, plot2d() will compute


values in the given range using the function or expression. The


expression must be an expression in the variable x. The range must


be defined in the parameters a and b unless the default range


[-2,2] should be used. The y-range will be computed automatically,


unless c and d are specified, or a radius r, which yields the range


[-r,r] for x and y. For plots of functions, plot2d will use an


adaptive evaluation of the function by default. To speed up the


plot for complicated functions, switch this off with &lt;adaptive, and


optionally decrease the number of intervals n. Moreover, plot2d()


will by default use mapping. I.e., it will compute the plot element


for element. If your expression or your functions can handle a


vector x, you can switch that off with &lt;maps for faster evaluation.


Note that adaptive plots are always computed element for element. 


If functions or expressions for both xv and for yv are specified,


plot2d() will compute a curve with the xv values as x-coordinates


and the yv values as y-coordinates. In this case, a range should be


defined for the parameter using xmin, xmax. Expressions contained


in strings must always be expressions in the parameter variable x.


