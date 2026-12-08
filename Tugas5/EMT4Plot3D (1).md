# EMT4Plot3D (1)
Nama: Rizky Sri Faradina Hariyati


NIM: 25030630002


Kelas: Matematika B 2025


# Menggambar Plot 3D dengan EMT

Ini adalah pengantar untuk membuat plot 3D di Euler. Kita memerlukan
plot 3D untuk memvisualisasikan fungsi dua variabel.


Euler menggambar fungsi-fungsi tersebut menggunakan algoritma
pengurutan (sorting algorithm) untuk menyembunyikan bagian-bagian yang
berada di latar belakang. Secara umum, Euler menggunakan proyeksi
sentral. Pengaturan default-nya adalah sudut pandang dari kuadran x-y
positif menghadap ke titik asal x=y=z=0, tetapi angle=0° melihat
searah dengan sumbu-y. Sudut pandang (view angle) dan ketinggian dapat
diubah.


Euler dapat memplot


- permukaan (surfaces) dengan bayangan (shading) serta garis
ketinggian (level lines) atau rentang ketinggian (level ranges),


- awan titik (clouds of points),


- kurva parametrik (parametric curves),


- permukaan implisit (implicit surfaces).


Plot 3D dari sebuah fungsi menggunakan perintah plot3d. Cara paling
mudah adalah dengan memplot sebuah ekspresi dalam variabel x dan y.
Parameter r mengatur rentang area plot di sekitar titik pusat (0,0).


\>aspect(1.5); plot3d("x^2+sin(y)",-5,5,0,6\*pi):

\>plot3d("x^2+x\*sin(y)",-5,5,0,6\*pi):

\>u = linspace(-5, 5, 40)'; v = linspace(0, 2\*pi, 100);

\>X = (12 + u)\*cos(v);

\>Y = (12 + u)\*sin(v);

\>Z = u^2 + u\*sin(4\*v);

\>plot3d(X, Y, Z, \>user):

\>u = linspace(-5, 5, 40)'; v = linspace(0, 4\*pi, 140);

\>X = (12 + u)\*cos(v);

\>Y = (12 + u)\*sin(v);

\>Z = u^2 + u\*sin(3\*v) - 2.5\*v;

\>plot3d(X, Y, Z, \>user):


Silakan lakukan modifikasi agar gambar "talang bergelombang" tersebut tidak lurus melainkan melengkung/melingkar, baik
melingkar secara mendatar maupun melingkar turun/naik (seperti papan peluncur pada kolam renang. Temukan rumusnya.


# Fungsi Dua Variabel

Untuk menggambar grafik fungsi dua variabel, gunakan:


* 
ekspresi sederhana dalam variabel x dan y,

* 
nama fungsi dua variabel,

* 
atau matriks data.


Pengaturan default-nya adalah kisi kawat terisi warna (filled wire
grid) dengan warna yang berbeda pada kedua sisinya. Perlu diperhatikan
bahwa jumlah default interval kisi adalah 10, tetapi plot menggunakan
jumlah default persegi panjang 40x40 untuk membangun permukaannya. Hal
ini dapat diubah:


* 
n=40, n=[40,40]: jumlah garis kisi (resolusi persegi panjang) di
* setiap arah,

* 
grid=10, grid=[10,10]: jumlah garis kisi di setiap arah.


Kita menggunakan pengaturan default n=40 dan grid=10.


\>plot3d("x^2+y^2"):


Interaksi pengguna dapat dilakukan dengan menambahkan parameter &gt;user.
Pengguna dapat menekan tombol-tombol berikut:


* 
left, right, up, down (panah kiri, kanan, atas, bawah): memutar
* sudut pandang

* 
+, -: memperbesar (zoom in) atau memperkecil (zoom out) tampilan

* 
a: menghasilkan tampilan anaglif / 3D kacamata merah-biru (lihat
* penjelasan di bawah)

* 
l: mengaktifkan atau menonaktifkan pemutaran sumber cahaya (lihat
* penjelasan di bawah)

* 
space (spasi): mengembalikan tampilan ke pengaturan awal (reset ke
* default)

* 
return (enter): mengakhiri interaksi


\>plot3d("exp(-x^2+y^2)",\>user, ...  
\>     title="Turn with the vector keys (press return to finish)"):


Rentang plot untuk fungsi dapat ditentukan dengan parameter berikut:


* 
a, b: rentang nilai x

* 
c, d: rentang nilai y

* 
r: area persegi simetris di sekitar titik (0,0).

* 
n: jumlah subinterval untuk plot.


Terdapat beberapa parameter untuk menskalakan fungsi atau mengubah
tampilan grafik:


fscale: menskalakan nilai-nilai fungsi (default-nya adalah &lt;fscale).


scale: angka atau vektor 1x2 untuk menskalakan ke arah x dan y.


frame: jenis bingkai / kotak pembatas 3D (default 1).


\>plot3d("exp(-(x^2+y^2)/5)",r=10,n=80,fscale=4,scale=1.2,frame=3,\>user):


Sudut pandang (view) dapat diubah dengan berbagai cara menggunakan
parameter berikut:


* 
distance: jarak pandang terhadap plot.

* 
zoom: nilai perbesaran (zoom).

* 
angle: sudut putaran terhadap sumbu-y negatif dalam satuan radian.

* 
height: ketinggian (elevasi) sudut pandang dalam satuan radian.


Nilai-nilai default tersebut dapat diperiksa atau diubah menggunakan
fungsi view(). Fungsi ini mengembalikan nilai-nilai parameter tersebut
sesuai urutan di atas.


\>view


    [5,  2.6,  2,  0.4]

Jarak pandang yang lebih dekat membutuhkan nilai zoom yang lebih
kecil. Efek yang dihasilkan lebih menyerupai lensa sudut lebar (wide
angle lens).


Pada contoh berikut, pengaturan angle=0 dan height=0 melihat tepat
dari arah sumbu-y negatif. Dalam kasus ini, label sumbu untuk y akan
disembunyikan.


\>plot3d("x^2+y",distance=3,zoom=1,angle=pi/2,height=0):


Plot selalu menghadap ke bagian tengah kubus plot. Anda dapat
menggeser titik pusat pandangan tersebut menggunakan parameter center.


\>plot3d("x^4+y^2",a=0,b=1,c=-1,d=1,angle=-20°,height=20°, ...  
\>     center=[0.4,0,0],zoom=5):


Plot diskalakan agar muat ke dalam kubus satuan (unit cube) untuk
ditampilkan. Jadi, Anda tidak perlu mengubah jarak pandang (distance)
atau perbesaran (zoom) bergantung pada ukuran plot. Namun, label sumbu
tetap merujuk pada ukuran sebenarnya.


Jika Anda menonaktifkan fitur ini dengan scale=false, Anda perlu
memastikan agar plot tetap muat di dalam jendela tampilan dengan cara
mengubah jarak pandang atau zoom, serta menggeser titik pusatnya
(center).


\>plot3d("5\*exp(-x^2-y^2)",r=2,<fscale,<scale,distance=13,height=50°, ...  
\>     center=[0,0,-2],frame=3):


Plot polar juga tersedia. Parameter polar=true menggambar sebuah plot
polar. Fungsi tersebut tetap harus berupa fungsi dari x dan y.
Parameter "fscale" menskalakan fungsi dengan skalanya sendiri. Jika
tidak digunakan, fungsi akan diskalakan agar muat ke dalam sebuah
kubus.


\>plot3d("1/(x^2+y^2+1)",r=5,\>polar, ...  
\>   fscale=2,\>hue,n=100,zoom=4,\>contour,color=blue):

\>function f(r) := exp(-r/2)\*cos(r); ...  
\>   plot3d("f(x^2+y^2)",\>polar,scale=[1,1,0.4],r=pi,frame=3,zoom=4):


Parameter rotate memutar sebuah fungsi dalam variabel x mengelilingi
sumbu-x (membentuk benda putar).


* 
rotate=1: Menggunakan sumbu-x sebagai sumbu putar

* 
rotate=2: Menggunakan sumbu-z sebagai sumbu putar


\>plot3d("x^2+1",a=-1,b=1,rotate=true,grid=5):

\>plot3d("x^2+1",a=-1,b=1,rotate=2,grid=5):

\>plot3d("sqrt(25-x^2)",a=0,b=5,rotate=1):


\>plot3d("x\*sin(x)",a=0,b=6pi,rotate=2):


Berikut adalah sebuah plot dengan tiga fungsi.


\>plot3d("x","x^2+y^2","y",r=2,zoom=3.5,frame=3):


# Plot Kontur

Untuk tampilan plot, Euler menambahkan garis-garis kisi (grid lines).
Sebagai gantinya, dimungkinkan untuk menggunakan garis ketinggian
(level lines) serta gradasi satu warna (one-color hue) atau gradasi
warna spektral (spectral colored hue). Euler dapat menggambar
ketinggian fungsi pada sebuah plot dengan efek bayangan (shading).
Pada semua plot 3D, Euler dapat menghasilkan gambar anaglif merah/sian
(red/cyan anaglyphs).


* 
&gt;hue: Mengaktifkan efek bayangan pencahayaan (light shading) sebagai
* pengganti jaring kawat (wires).

* 
&gt;contour: Memplot garis-garis kontur secara otomatis pada sebuah
* plot.

* 
level=... (atau levels): Sebuah vektor nilai untuk menentukan posisi
* garis-garis kontur.


Pengaturan default-nya adalah level="auto", yang menghitung beberapa
garis ketinggian secara otomatis. Seperti yang dapat Anda lihat pada
plot, garis-garis ketinggian tersebut sebenarnya merupakan rentang
ketinggian (ranges of levels).


Gaya default ini dapat diubah. Untuk plot kontur berikut, kita
menggunakan kisi yang lebih halus sebesar 100x100 titik, menskalakan
fungsi dan plotnya, serta menggunakan sudut pandang yang berbeda.


\>plot3d("exp(-x^2-y^2)",r=2,n=100,level="thin", ...  
\>    \>contour,\>spectral,fscale=1,scale=1.1,angle=45°,height=20°):

\>plot3d("exp(x\*y)",angle=100°,\>contour,color=green):


Efek bayangan (shading) default menggunakan warna abu-abu. Namun,
rentang warna spektral juga tersedia.


* 
&gt;spectral: Menggunakan skema warna spektral default

* 
color=...: Menggunakan warna khusus atau skema spektral tertentu


Untuk plot berikut, kita menggunakan skema spektral default dan
menambah jumlah titik untuk mendapatkan tampilan yang sangat halus.


\>plot3d("x^2+y^2",\>spectral,\>contour,n=100):


Sebagai pengganti garis ketinggian otomatis, kita juga dapat
menentukan sendiri nilai-nilai untuk garis ketinggian tersebut. Cara
ini akan menghasilkan garis-garis ketinggian yang tipis, bukan berupa
rentang ketinggian (ranges of levels).


\>plot3d("x^2-y^2",0,5,0,5,level=-1:0.1:1,color=redgreen):


Pada plot berikut, kita menggunakan dua pita ketinggian (level bands)
yang sangat lebar, yaitu dari -0.1 hingga 1, dan dari 0.9 hingga 1.
Nilai-nilai ini dimasukkan sebagai sebuah matriks dengan batas-batas
ketinggian sebagai kolomnya.


Selain itu, kita juga melapisinya dengan kisi (grid) yang memiliki 10
interval di setiap arah.


\>plot3d("x^2+y^3",level=[-0.1,0.9;0,1], ...  
\>     \>spectral,angle=30°,grid=10,contourcolor=gray):


Pada contoh berikut, kita memplot himpunan titik di mana


Kita menggunakan satu garis tipis tunggal untuk garis ketinggian
(level line) tersebut.


\>plot3d("x^y-y^x",level=0,a=0,b=6,c=0,d=6,contourcolor=red,n=100):


Dimungkinkan untuk menampilkan bidang kontur (contour plane) di bawah
plot. Warna serta jaraknya terhadap plot dapat ditentukan secara
spesifik.


\>plot3d("x^2+y^4",\>cp,cpcolor=green,cpdelta=0.2):


Berikut adalah beberapa gaya tampilan lainnya. Kita selalu
menonaktifkan bingkai (frame), dan menggunakan berbagai skema warna
untuk plot serta kisinya (grid).


\>figure(2,2); ...  
\>   expr="y^3-x^2"; ...  
\>   figure(1);  ...  
\>     plot3d(expr,<frame,\>cp,cpcolor=spectral); ...  
\>   figure(2);  ...  
\>     plot3d(expr,<frame,\>spectral,grid=10,cp=2); ...  
\>   figure(3);  ...  
\>     plot3d(expr,<frame,\>contour,color=gray,nc=5,cp=3,cpcolor=greenred); ...  
\>   figure(4);  ...  
\>     plot3d(expr,<frame,\>hue,grid=10,\>transparent,\>cp,cpcolor=gray); ...  
\>   figure(0):


Terdapat beberapa skema spektral lainnya yang diberi nomor dari 1
hingga 9. Namun, Anda juga dapat menggunakan parameter color=value, di
mana value tersebut dapat berupa:


* 
spectral: untuk rentang warna dari biru ke merah

* 
white: untuk rentang warna yang lebih pudar/lembut

* 
yellowblue, purplegreen, blueyellow, greenred

* 
blueyellow, greenpurple, yellowblue, redgreen


\>figure(3,3); ...  
\>   for i=1:9;  ...  
\>     figure(i); plot3d("x^2+y^2",spectral=i,\>contour,\>cp,<frame,zoom=4);  ...  
\>   end; ...  
\>   figure(0):


Sumber cahaya dapat diubah menggunakan tombol l dan tombol panah
(cursor keys) saat melakukan interaksi pengguna. Pengaturan ini juga
dapat ditentukan melalui parameter:


* 
light: arah datangnya cahaya

* 
amb: cahaya sekitar (ambient light) dengan nilai antara 0 dan 1


Perlu diperhatikan bahwa program ini tidak membedakan antara sisi-sisi
permukaan plot. Tidak ada bayangan jatuh (shadows) yang dihasilkan.
Untuk efek bayangan seperti itu, Anda memerlukan Povray.


\>plot3d("-x^2-y^2", ...  
\>     hue=true,light=[0,1,1],amb=0,user=true, ...  
\>     title="Press l and cursor keys (return to exit)"):


Parameter color mengubah warna permukaan plot. Warna dari garis-garis
ketinggian (level lines) juga dapat diubah.


\>plot3d("-x^2-y^2",color=rgb(0.2,0.2,0),hue=true,frame=false, ...  
\>     zoom=3,contourcolor=red,level=-2:0.1:1,dl=0.01):


Nilai color 0 memberikan efek pelangi khusus.


\>plot3d("x^2/(x^2+y^2+1)",color=0,hue=true,grid=10):


Permukaan plot juga dapat dibuat transparan.


\>plot3d("x^2+y^2",\>transparent,grid=10,wirecolor=red):


# Plot Implisit

Tersedia juga plot implisit dalam tiga dimensi. Euler menghasilkan
potongan-potongan (irisan) yang menembus objek tersebut. Fitur-fitur
pada plot3d juga mencakup plot implisit ini. Plot jenis ini
menampilkan himpunan nol (zero set) dari sebuah fungsi dalam tiga
variabel.


Solusi dari


dapat divisualisasikan melalui potongan-potongan yang sejajar dengan
bidang x-y, bidang x-z, dan bidang y-z.


* 
implicit=1: potongan sejajar dengan bidang y-z

* 
implicit=2: potongan sejajar dengan bidang x-z

* 
implicit=4: potongan sejajar dengan bidang x-y


Jumlahkan nilai-nilai ini jika Anda menginginkan kombinasi potongan.
Pada contoh berikut, kita memplot


\>plot3d("x^2+y^3+z\*y-1",r=5,implicit=3):

\>c=1; d=1;

\>plot3d("((x^2+y^2-c^2)^2+(z^2-1)^2)\*((y^2+z^2-c^2)^2+(x^2-1)^2)\*((z^2+x^2-c^2)^2+(y^2-1)^2)-d",r=2,<frame,\>implicit,\>user): 


\>plot3d("x^2+y^2+4\*x\*z+z^3",\>implicit,r=2,zoom=2.5):


# Memplot Data 3D

Sama seperti plot2d, fungsi plot3d juga menerima input berupa data.
Untuk objek 3D, Anda perlu menyediakan matriks nilai x-, y-, dan z-,
atau tiga fungsi maupun ekspresi fx(x,y), fy(x,y), fz(x,y).


Karena x, y, dan z berupa matriks, kita mengasumsikan bahwa (t,s)
berjalan melewati sebuah kisi persegi (square grid). Akibatnya, Anda
dapat memplot bayangan dari persegi panjang di dalam ruang.


Anda dapat menggunakan bahasa matriks Euler untuk menghasilkan
koordinat-koordinat tersebut secara efektif.


Pada contoh berikut, kita menggunakan sebuah vektor baris untuk nilai
t dan sebuah vektor kolom untuk nilai s guna memparameterisasi
permukaan sebuah bola. Pada gambar tersebut, kita dapat menandai
wilayah-wilayah tertentu, yang dalam kasus ini adalah wilayah kutub
(polar region).


\>t=linspace(0,2pi,180); s=linspace(-pi/2,pi/2,90)'; ...  
\>   x=cos(s)\*cos(t); y=cos(s)\*sin(t); z=sin(s); ...  
\>   plot3d(x,y,z,\>hue, ...  
\>   color=blue,<frame,grid=[10,20], ...  
\>   values=s,contourcolor=red,level=[90°-24°;90°-22°], ...  
\>   scale=1.4,height=50°):


Berikut adalah sebuah contoh yang merupakan grafik dari suatu fungsi.


\>t=-1:0.1:1; s=(-1:0.1:1)'; plot3d(t,s,t\*s,grid=10):


Namun, kita dapat membuat berbagai macam permukaan. Berikut adalah
permukaan yang sama dalam bentuk fungsi


\>plot3d(t\*s,t,s,angle=180°,grid=10):


Dengan sedikit usaha lebih, kita dapat menghasilkan berbagai macam
permukaan.


Pada contoh berikut, kita membuat tampilan berbayang (shaded view)
dari sebuah bola yang terdistorsi. Koordinat umum untuk sebuah bola
adalah


dengan


Kita mendistorsinya dengan faktor sebesar


\>t=linspace(0,2pi,320); s=linspace(-pi/2,pi/2,160)'; ...  
\>   d=1+0.2\*(cos(4\*t)+cos(8\*s)); ...  
\>   plot3d(cos(t)\*cos(s)\*d,sin(t)\*cos(s)\*d,sin(s)\*d,hue=1, ...  
\>     light=[1,0,1],frame=0,zoom=5):


Tentu saja, membuat awan titik (point cloud) juga dimungkinkan. Untuk
memplot data titik di dalam ruang, kita memerlukan tiga buah vektor
untuk koordinat titik-titik tersebut.


Gaya tampilannya sama persis seperti pada plot2d dengan menggunakan
parameter points=true;


\>n=500;  ...  
\>     plot3d(normal(1,n),normal(1,n),normal(1,n),points=true,style="."):


Memplot sebuah kurva dalam 3D juga dimungkinkan. Dalam kasus ini, akan
lebih mudah jika kita menghitung terlebih dahulu (precompute)
titik-titik pada kurva tersebut. Untuk kurva di dalam bidang, kita
menggunakan urutan koordinat serta parameter wire=true.


\>t=linspace(0,8pi,500); ...  
\>   plot3d(sin(t),cos(t),t/10,\>wire,zoom=3):

\>t=linspace(0,4pi,1000); plot3d(cos(t),sin(t),t/2pi,\>wire, ...  
\>   linewidth=3,wirecolor=blue):

\>X=cumsum(normal(3,100)); ...  
\>    plot3d(X[1],X[2],X[3],\>anaglyph,\>wire):


EMT juga dapat memplot dalam mode anaglyph. Untuk melihat plot seperti
ini, Anda memerlukan kacamata merah/sian (red/cyan glasses).


\> plot3d("x^2+y^3",\>anaglyph,\>contour,angle=30°):


Sering kali, skema warna spektral digunakan untuk plot. Hal ini
bertujuan untuk mempertegas ketinggian dari fungsi tersebut.


\>plot3d("x^2\*y^3-y",\>spectral,\>contour,zoom=3.2):


Euler juga dapat memplot permukaan terparameterisasi (parameterized
surfaces), ketika parameter-parameter tersebut merupakan nilai x-, y-,
dan z- dari bayangan suatu kisi persegi panjang di dalam ruang.


Untuk demo berikut, kita menyiapkan parameter u- dan v-, lalu
menghasilkan koordinat ruang dari parameter-parameter tersebut.


\>u=linspace(-1,1,10); v=linspace(0,2\*pi,50)'; ...  
\>   X=(3+u\*cos(v/2))\*cos(v); Y=(3+u\*cos(v/2))\*sin(v); Z=u\*sin(v/2); ...  
\>   plot3d(X,Y,Z,\>anaglyph,<frame,\>wire,scale=2.3):


Berikut adalah contoh yang lebih rumit, yang akan terlihat memukau
jika dilihat menggunakan kacamata merah/sian.


\>u:=linspace(-pi,pi,160); v:=linspace(-pi,pi,400)';  ...  
\>   x:=(4\*(1+.25\*sin(3\*v))+cos(u))\*cos(2\*v); ...  
\>   y:=(4\*(1+.25\*sin(3\*v))+cos(u))\*sin(2\*v); ...  
\>    z=sin(u)+2\*cos(3\*v); ...  
\>   plot3d(x,y,z,frame=0,scale=1.5,hue=1,light=[1,0,-1],zoom=2.8,\>anaglyph):


# Plot Statistik

Plot batang (bar plots) juga dimungkinkan. Untuk membuatnya, kita
harus menyediakan:


* 
x: vektor baris dengan n+1 elemen

* 
y: vektor kolom dengan n+1 elemen

* 
z: matriks nilai berukuran nxn.


Ukuran z boleh lebih besar, namun hanya bagian berukuran nxn yang akan
digunakan.


Pada contoh berikut, pertama-tama kita menghitung nilai-nilainya.
Kemudian kita menyesuaikan x dan y, sehingga vektor-vektor tersebut
berpusat pada nilai yang digunakan.


\>x=-1:0.1:1; y=x'; z=x^2+y^2; ...  
\>   xa=(x|1.1)-0.05; ya=(y\_1.1)-0.05; ...  
\>   plot3d(xa,ya,z,bar=true):


Memungkinkan juga untuk membagi plot suatu permukaan menjadi dua
bagian atau lebih


\>x=-1:0.1:1; y=x'; z=x+y; d=zeros(size(x)); ...  
\>   plot3d(x,y,z,disconnect=2:2:20):


Jika Anda memuat atau menghasilkan matriks data M dari suatu berkas
dan perlu memplotnya dalam bentuk 3D, Anda dapat menskalakan matriks
tersebut ke rentang [-1,1] dengan fungsi scale(M), atau menskalakannya
menggunakan parameter &gt;zscale. Cara ini juga dapat digabungkan dengan
faktor penskalaan individual yang diterapkan sebagai tambahan.


\>i=1:20; j=i'; ...  
\>   plot3d(i\*j^2+100\*normal(20,20),\>zscale,scale=[1,1,1.5],angle=-40°,zoom=1.8):

\>Z=intrandom(5,100,6); v=zeros(5,6); ...  
\>   loop 1 to 5; v[#]=getmultiplicities(1:6,Z[#]); end; ...  
\>   columnsplot3d(v',scols=1:5,ccols=[1:5]):


# Permukaan Benda Putar

\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>   style="#",color=red,<outline, ...  
\>   level=[-2;0],n=100):

\>ekspresi &= (x^2+y^2-1)^3-x^2\*y^3; $ekspresi


Kita ingin memutar kurva hati mengelilingi sumbu-y. Berikut adalah
ekspresi yang mendefinisikan kurva hati tersebut:


Selanjutnya kita tetapkan


\>function fr(r,a) &= ekspresi with [x=r\*cos(a),y=r\*sin(a)] | trigreduce; $fr(r,a)


Hal ini memungkinkan kita mendefinisikan sebuah fungsi numerik yang
menyelesaikan persamaan untuk r jika nilai a diketahui. Dengan fungsi
tersebut, kita dapat memplot bentuk hati yang diputar sebagai sebuah
permukaan parametrik.


\>function map f(a) := bisect("fr",0,2;a); ...  
\>   t=linspace(-pi/2,pi/2,100); r=f(t);  ...  
\>   s=linspace(pi,2pi,100)'; ...  
\>   plot3d(r\*cos(t)\*sin(s),r\*cos(t)\*cos(s),r\*sin(t), ...  
\>   \>hue,<frame,color=red,zoom=4,amb=0,max=0.7,grid=12,height=50°):


Berikut ini adalah plot 3D dari gambar di atas yang diputar
mengelilingi sumbu-z. Kita mendefinisikan fungsi yang mendeskripsikan
objek tersebut.


\>function f(x,y,z) ...


    r=x^2+y^2;
    return (r+z^2-1)^3-r*z^3;
     endfunction
</pre>
\>plot3d("f(x,y,z)", ...  
\>   xmin=0,xmax=1.2,ymin=-1.2,ymax=1.2,zmin=-1.2,zmax=1.4, ...  
\>   implicit=1,angle=-30°,zoom=2.5,n=[10,100,60],\>anaglyph):


# Plot 3D Khusus

Fungsi plot3d memang sangat berguna, tetapi fungsi tersebut tidak
dapat memenuhi semua kebutuhan. Selain rutinitas-rutinitas yang lebih
dasar, kita juga dapat memperoleh plot berbingkai (framed plot) dari
objek apa pun yang kita inginkan.


Meskipun Euler bukanlah program 3D khusus, program ini dapat
menggabungkan beberapa objek dasar. Kita akan mencoba
memvisualisasikan sebuah paraboloid beserta bidang singgungnya
(tangent).


\>function myplot ...


      y=-1:0.01:1; x=(-1:0.01:1)';
      plot3d(x,y,0.2*(x-0.1)/2,<scale,<frame,>hue, ..
        hues=0.5,>contour,color=orange);
      h=holding(1);
      plot3d(x,y,(x^2+y^2)/2,<scale,<frame,>contour,>hue);
      holding(h);
    endfunction
</pre>
Sekarang fungsi framedplot() menyediakan bingkai-bingkainya, serta
mengatur sudut pandangnya.


\>framedplot("myplot",[-1,1,-1,1,0,1],height=0,angle=-30°, ...  
\>     center=[0,0,-0.7],zoom=3):


Dengan cara yang sama, Anda dapat memplot bidang kontur (contour
plane) secara manual. Perhatikan bahwa fungsi plot3d() secara bawaan
mengatur jendela tampilan ke fullwindow(), dan plotcontourplane()
mengasumsikan pengaturan tersebut sudah aktif.


\>x=-1:0.02:1.1; y=x'; z=x^2-y^4;

\>function myplot (x,y,z) ...  
\>  
<pre class="udf">      zoom(2);
      wi=fullwindow();
      plotcontourplane(x,y,z,level="auto",<scale);
      plot3d(x,y,z,>hue,<scale,>add,color=white,level="thin");
      window(wi);
      reset();
    endfunction
</pre>
\>myplot(x,y,z):


# Animasi

Euler dapat menggunakan bingkai-bingkai (frames) untuk menghitung
animasi terlebih dahulu (pre-compute).


Salah satu fungsi yang memanfaatkan teknik ini adalah rotate. Fungsi
ini dapat mengubah sudut pandang dan menggambar ulang plot 3D. Fungsi
ini memanggil addpage() untuk setiap plot baru, dan pada akhirnya
menganimasikan plot-plot tersebut.


Silakan pelajari kode sumber dari fungsi rotate untuk melihat detail
lebih lanjut.


\>function testplot () := plot3d("x^2+y^3"); ...  
\>   rotate("testplot"); testplot():


# Menggambar Povray

Dengan bantuan berkas Euler povray.e, Euler dapat menghasilkan
berkas-berkas Povray. Hasilnya terlihat sangat indah.


Anda perlu menginstal Povray (32bit atau 64bit) dari
  <a href="http://www.povray.org/, dan memasukkan sub-direktori "bin" dari Povray ke dalam path lingkungan (environment path), atau mengatur variabel "defaultpovray" dengan path lengkap yang mengarah ke "pvengine.exe".">http://www.povray.org/, dan memasukkan sub-direktori "bin" dari Povray ke dalam path lingkungan (environment path), atau mengatur variabel "defaultpovray" dengan path lengkap yang mengarah ke "pvengine.exe".</a>


Antarmuka Povray milik Euler menghasilkan berkas-berkas Povray di
dalam direktori home pengguna, lalu memanggil Povray untuk mengurai
berkas-berkas tersebut. Nama berkas bawaannya adalah current.pov, dan
direktori bawaannya adalah eulerhome(), biasanya
c:\Users\Username\Euler. Povray menghasilkan sebuah berkas PNG, yang
dapat dimuat oleh Euler ke dalam buku catatan (notebook). Untuk
membersihkan berkas-berkas ini, gunakan povclear().


Fungsi pov3d memiliki prinsip kerja yang sama dengan plot3d. Fungsi
ini dapat menghasilkan grafik dari suatu fungsi f(x,y), atau permukaan
dengan koordinat X,Y,Z dalam bentuk matriks, termasuk garis-garis
level opsional. Fungsi ini menjalankan raytracer secara otomatis, dan
memuat adegan (scene) tersebut ke dalam buku catatan Euler.


Selain pov3d(), terdapat banyak fungsi yang menghasilkan objek-objek
Povray. Fungsi-fungsi ini mengembalikan string yang berisi kode Povray
untuk objek-objek tersebut. Untuk menggunakan fungsi-fungsi ini, awali
berkas Povray dengan povstart(). Kemudian gunakan writeln(...) untuk
menuliskan objek-objek tersebut ke dalam berkas adegan. Terakhir,
akhiri berkas dengan povend(). Secara bawaan, raytracer akan berjalan,
dan gambar PNG akan disisipkan ke dalam buku catatan Euler.


Fungsi-fungsi objek memiliki parameter yang disebut "look", yang
memerlukan string berisi kode Povray untuk tekstur dan penyelesaian
akhir (finish) objek. Fungsi povlook() dapat digunakan untuk
menghasilkan string ini. Fungsi ini memiliki parameter untuk warna,
transparansi, Phong Shading, dll.


Perhatikan bahwa dunia Povray memiliki sistem koordinat yang berbeda.
Antarmuka ini menerjemahkan semua koordinat ke dalam sistem Povray.
Jadi, Anda tetap dapat berpikir menggunakan sistem koordinat Euler
dengan sumbu z mengarah vertikal ke atas, serta sumbu x,y,z mengikuti
aturan tangan kanan.


Anda perlu memuat berkas povray terlebih dahulu.


\>load povray;


Pastikan direktori bin Povray sudah terdaftar di dalam path sistem.
Jika belum, ubah variabel berikut agar berisi path lengkap menuju
berkas eksekusi (executable) povray.


\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

Sebagai gambaran awal, kita akan memplot sebuah fungsi sederhana.
Perintah berikut akan menghasilkan berkas Povray di direktori pengguna
Anda, lalu menjalankan Povray untuk melakukan proses ray tracing pada
berkas tersebut.


Jika Anda menjalankan perintah berikut, antarmuka grafis (GUI) Povray
akan terbuka, memproses berkas tersebut, dan menutup secara otomatis.
Demi alasan keamanan, Anda akan ditanya apakah mengizinkan berkas exe
tersebut untuk dijalankan. Anda dapat menekan Batal (Cancel) untuk
menghentikan pertanyaan serupa di kemudian hari. Anda mungkin juga
perlu menekan OK pada jendela Povray untuk menyetujui dialog awal saat
Povray dijalankan.


\>plot3d("x^2+y^2",zoom=2):

\>pov3d("x^2+y^2",zoom=3);


    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Kita dapat membuat fungsi tersebut menjadi transparan dan menambahkan
penyelesaian akhir (finish) lainnya. Kita juga dapat menambahkan
garis-garis level pada plot fungsi tersebut.


\>pov3d("x^2+y^3",axiscolor=red,angle=-45°,\>anaglyph, ...  
\>     look=povlook(cyan,0.2),level=-1:0.5:1,zoom=3.8);


    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Terkadang kita perlu mencegah penskalaan otomatis pada fungsi
tersebut, dan menskalakan fungsinya secara manual.


Kita akan memplot himpunan titik pada bidang kompleks, di mana hasil
kali jaraknya ke 1 dan -1 sama dengan 1.


\>pov3d("((x-1)^2+y^2)\*((x+1)^2+y^2)/40",r=2, ...  
\>     angle=-120°,level=1/40,dlevel=0.005,light=[-1,1,1],height=10°,n=50, ...  
\>     <fscale,zoom=3.8);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

# Memplot dengan Koordinat

Alih-alih menggunakan fungsi, kita dapat memplot menggunakan
koordinat. Seperti pada plot3d, kita memerlukan tiga buah matriks
untuk mendefinisikan objek tersebut.


Pada contoh ini, kita akan memutar sebuah fungsi mengelilingi sumbu-z.


\>function f(x) := x^3-x+1; ...  
\>   x=-1:0.01:1; t=linspace(0,2pi,50)'; ...  
\>   Z=x; X=cos(t)\*f(x); Y=sin(t)\*f(x); ...  
\>   pov3d(X,Y,Z,angle=40°,look=povlook(red,0.1),height=50°,axis=0,zoom=4,light=[10,5,15]);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Pada contoh berikut, kita akan memplot sebuah gelombang teredam
(damped wave). Kita menghasilkan gelombang tersebut menggunakan bahasa
matriks dari Euler.


Kita juga akan menunjukkan bagaimana sebuah objek tambahan dapat
dimasukkan ke dalam adegan pov3d. Untuk pembuatan objek-objeknya,
lihat contoh-contoh berikut ini. Perhatikan bahwa plot3d menskalakan
plot tersebut agar muat ke dalam kubus satuan (unit cube).


\>r=linspace(0,1,80); phi=linspace(0,2pi,80)'; ...  
\>   x=r\*cos(phi); y=r\*sin(phi); z=exp(-5\*r)\*cos(8\*pi\*r)/3;  ...  
\>   pov3d(x,y,z,zoom=6,axis=0,height=30°,add=povsphere([0.5,0,0.25],0.15,povlook(red)), ...  
\>     w=500,h=300);


    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Dengan metode bayangan (shading) tingkat lanjut dari Povray, titik
yang sangat sedikit pun dapat menghasilkan permukaan yang sangat
halus. Trik ini mungkin baru akan terlihat jelas hanya pada bagian
batas (boundaries) dan di dalam bayangan.


Untuk melakukan hal ini, kita perlu menambahkan vektor normal di
setiap titik matriks.


\>Z &= x^2\*y^3


    
                                     2  3
                                    x  y
    

Persamaan permukaannya adalah [x,y,Z]. Kita menghitung kedua turunan
terhadap x dan y dari persamaan ini, lalu mengambil hasil kali
silangnya (cross product) sebagai vektor normal.


\>dx &= diff([x,y,Z],x); dy &= diff([x,y,Z],y);


Kita mendefinisikan vektor normal sebagai hasil kali silang dari
turunan-turunan tersebut, dan mendefinisikan fungsi-fungsi
koordinatnya.


\>N &= crossproduct(dx,dy); NX &= N[1]; NY &= N[2]; NZ &= N[3]; N,


    
                                   3       2  2
                           [- 2 x y , - 3 x  y , 1]
    

Kita hanya menggunakan 25 titik.


\>x=-1:0.5:1; y=x';

\>pov3d(x,y,Z(x,y),angle=10°, ...  
\>     xv=NX(x,y),yv=NY(x,y),zv=NZ(x,y),<shadow);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Berikut ini adalah simpul Trefoil (Trefoil knot) yang dibuat oleh A.
Busser di Povray. Terdapat versi yang lebih baik dari contoh ini di
dalam direktori examples.


Lihat: Examples\Trefoil Knot | Trefoil Knot


Agar terlihat bagus tanpa menggunakan terlalu banyak titik, kita
menambahkan vektor normal di sini. Kita menggunakan Maxima untuk
menghitung vektor normal tersebut bagi kita. Pertama, kita definisikan
ketiga fungsi untuk koordinatnya sebagai ekspresi simbolik.


\>X &= ((4+sin(3\*y))+cos(x))\*cos(2\*y); ...  
\>   Y &= ((4+sin(3\*y))+cos(x))\*sin(2\*y); ...  
\>   Z &= sin(x)+2\*cos(3\*y);


Kemudian, kedua vektor turunan terhadap x dan y.


\>dx &= diff([X,Y,Z],x); dy &= diff([X,Y,Z],y);


Sekarang vektor normalnya, yang merupakan hasil kali silang (cross
product) dari kedua turunan tersebut.


\>dn &= crossproduct(dx,dy);


Sekarang kita evaluasi semua ini secara numerik.


\>x:=linspace(-%pi,%pi,40); y:=linspace(-%pi,%pi,100)';


Vektor-vektor normal merupakan hasil evaluasi dari ekspresi simbolik
dn[i] untuk i=1,2,3. Sintaks untuk melakukan hal ini adalah
&amp;"ekspresi"(parameter). Ini merupakan alternatif dari metode pada
contoh sebelumnya, di mana kita mendefinisikan ekspresi simbolik NX,
NY, dan NZ terlebih dahulu.


\>pov3d(X(x,y),Y(x,y),Z(x,y),\>anaglyph,axis=0,zoom=5,w=450,h=350, ...  
\>     <shadow,look=povlook(blue), ...  
\>     xv=&"dn[1]"(x,y), yv=&"dn[2]"(x,y), zv=&"dn[3]"(x,y));


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Kita juga dapat menghasilkan sebuah kisi (grid) dalam 3D.


\>povstart(zoom=4); ...  
\>   x=-1:0.5:1; r=1-(x+1)^2/6; ...  
\>   t=(0°:30°:360°)'; y=r\*cos(t); z=r\*sin(t); ...  
\>   writeln(povgrid(x,y,z,d=0.02,dballs=0.05)); ...  
\>   povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Dengan povgrid(), pembuatan kurva juga dimungkinkan.


\>povstart(center=[0,0,1],zoom=3.6); ...  
\>   t=linspace(0,2,1000); r=exp(-t); ...  
\>   x=cos(2\*pi\*10\*t)\*r; y=sin(2\*pi\*10\*t)\*r; z=t; ...  
\>   writeln(povgrid(x,y,z,povlook(red))); ...  
\>   writeAxis(0,2,axis=3); ...  
\>   povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

# Objek Povray

Di atas, kita telah menggunakan pov3d untuk memplot permukaan.
Antarmuka Povray di Euler juga dapat menghasilkan objek-objek Povray.
Objek-objek ini disimpan sebagai string di dalam Euler, dan perlu
ditulis ke dalam sebuah file Povray.


Kita memulai keluaran (output) tersebut dengan povstart().


\>povstart(zoom=4);


Pertama-tama, kita mendefinisikan ketiga silinder tersebut, dan
menyimpannya ke dalam string di Euler.


Fungsi-fungsi seperti povx() dan sebagainya hanya mengembalikan vektor
[1,0,0], yang sebenarnya dapat digunakan sebagai penggantinya.


\>c1=povcylinder(-povx,povx,1,povlook(red)); ...  
\>   c2=povcylinder(-povy,povy,1,povlook(yellow)); ...  
\>   c3=povcylinder(-povz,povz,1,povlook(blue)); ...  
\>  
String-string tersebut berisi kode Povray, yang belum perlu kita
pahami pada tahap ini.


\>c2


    cylinder { &lt;0,0,-1&gt;, &lt;0,0,1&gt;, 1
     texture { pigment { color rgb &lt;0.941176,0.941176,0.392157&gt; }  } 
     finish { ambient 0.2 } 
     }

Seperti yang Anda lihat, kita telah menambahkan tekstur pada
objek-objek tersebut dalam tiga warna yang berbeda.


Hal tersebut dilakukan oleh povlook(), yang mengembalikan sebuah
string berisi kode Povray yang relevan. Kita dapat menggunakan warna
bawaan Euler, atau mendefinisikan warna kita sendiri. Kita juga dapat
menambahkan transparansi, atau mengubah cahaya sekitar (ambient
light).


\>povlook(rgb(0.1,0.2,0.3),0.1,0.5)


     texture { pigment { color rgbf &lt;0.101961,0.2,0.301961,0.1&gt; }  } 
     finish { ambient 0.5 } 
    

Sekarang kita mendefinisikan sebuah objek perpotongan (intersection),
dan menuliskan hasilnya ke dalam file.


\>writeln(povintersection([c1,c2,c3]));


Perpotongan dari tiga silinder sulit untuk divisualisasikan, jika Anda
belum pernah melihatnya sebelumnya.


\>povend;


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Fungsi-fungsi berikut menghasilkan fraktal secara rekursif.


Fungsi pertama menunjukkan bagaimana Euler menangani objek Povray
sederhana. Fungsi povbox() mengembalikan sebuah string yang berisi
koordinat kotak, tekstur, dan penyelesaian akhir (finish).


\>function onebox(x,y,z,d) := povbox([x,y,z],[x+d,y+d,z+d],povlook());

\>function fractal (x,y,z,h,n) ...  
\>  
<pre class="udf">     if n==1 then writeln(onebox(x,y,z,h));
     else
       h=h/3;
       fractal(x,y,z,h,n-1);
       fractal(x+2*h,y,z,h,n-1);
       fractal(x,y+2*h,z,h,n-1);
       fractal(x,y,z+2*h,h,n-1);
       fractal(x+2*h,y+2*h,z,h,n-1);
       fractal(x+2*h,y,z+2*h,h,n-1);
       fractal(x,y+2*h,z+2*h,h,n-1);
       fractal(x+2*h,y+2*h,z+2*h,h,n-1);
       fractal(x+h,y+h,z+h,h,n-1);
     endif;
    endfunction
</pre>
\>povstart(fade=10,<shadow);

\>fractal(-1,-1,-1,2,4);

\>povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Operasi pengurangan (difference) memungkinkan pemotongan satu objek
dari objek lainnya. Seperti halnya perpotongan (intersection), operasi
ini merupakan bagian dari objek CSG (Constructive Solid Geometry) pada
Povray.


\>povstart(light=[5,-5,5],fade=10);


Untuk demonstrasi ini, kita mendefinisikan sebuah objek langsung di
dalam Povray, alih-alih menggunakan string di Euler. Definisi-definisi
tersebut langsung ditulis ke dalam file seketika.


Koordinat kotak sebesar -1 hanya berarti [-1,-1,-1].


\>povdefine("mycube",povbox(-1,1));


Kita dapat menggunakan objek ini di dalam povobject(), yang
mengembalikan sebuah string seperti biasa.


\>c1=povobject("mycube",povlook(red));


Kita menghasilkan kubus kedua, lalu memutar dan menskalakannya
sedikit.


\>c2=povobject("mycube",povlook(yellow),translate=[1,1,1], ...  
\>     rotate=xrotate(10°)+yrotate(10°), scale=1.2);


Kemudian kita mengambil selisih (difference) dari kedua objek
tersebut.


\>writeln(povdifference(c1,c2));


Sekarang tambahkan tiga sumbu.


\>writeAxis(-1.2,1.2,axis=1); ...  
\>   writeAxis(-1.2,1.2,axis=2); ...  
\>   writeAxis(-1.2,1.2,axis=4); ...  
\>   povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

# Fungsi Implisit

Povray dapat memplot himpunan di mana f(x,y,z)=0, sama seperti
parameter implisit pada plot3d. Namun, hasilnya terlihat jauh lebih
baik.


Sintaks untuk fungsi-fungsi tersebut sedikit berbeda. Anda tidak dapat
menggunakan keluaran (output) dari Maxima atau ekspresi Euler.


\>povstart(angle=70°,height=50°,zoom=4);

\>c=0.1; d=0.1; ...  
\>   writeln(povsurface("(pow(pow(x,2)+pow(y,2)-pow(c,2),2)+pow(pow(z,2)-1,2))\*(pow(pow(y,2)+pow(z,2)-pow(c,2),2)+pow(pow(x,2)-1,2))\*(pow(pow(z,2)+pow(x,2)-pow(c,2),2)+pow(pow(y,2)-1,2))-d",povlook(red))); ...  
\>   povend();


    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

\>povstart(angle=25°,height=10°); 

\>writeln(povsurface("pow(x,2)+pow(y,2)\*pow(z,2)-1",povlook(blue),povbox(-2,2,"")));

\>povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

\>povstart(angle=70°,height=50°,zoom=4);


Buat permukaan implisit tersebut. Perhatikan sintaks yang berbeda
dalam ekspresi tersebut.


\>writeln(povsurface("pow(x,2)\*y-pow(y,3)-pow(z,2)",povlook(green))); ...  
\>   writeAxes(); ...  
\>   povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

# Objek Mesh

Dalam contoh ini, kita akan menunjukkan cara membuat objek mesh, dan
menggambarnya dengan informasi tambahan.


Kita ingin memaksimalkan xy dengan syarat x+y=1 serta
mendemonstrasikan persinggungan garis-garis ketinggian (level lines).


\>povstart(angle=-10°,center=[0.5,0.5,0.5],zoom=7);


Kita tidak dapat menyimpan objek tersebut di dalam string seperti
sebelumnya, karena ukurannya terlalu besar. Jadi, kita mendefinisikan
objek tersebut di dalam file Povray menggunakan #declare. Fungsi
povtriangle() melakukan hal ini secara otomatis. Fungsi ini dapat
menerima vektor normal sama seperti pov3d().


Kode berikut mendefinisikan objek mesh, dan langsung menuliskannya ke
dalam file.


\>x=0:0.02:1; y=x'; z=x\*y; vx=-y; vy=-x; vz=1;

\>mesh=povtriangles(x,y,z,"",vx,vy,vz);


Sekarang kita mendefinisikan dua cakram (disc), yang akan dipotongkan
(intersected) dengan permukaan tersebut.


\>cl=povdisc([0.5,0.5,0],[1,1,0],2); ...  
\>   ll=povdisc([0,0,1/4],[0,0,1],2);


Tuliskan permukaan tersebut dikurangi kedua cakram.


\>writeln(povdifference(mesh,povunion([cl,ll]),povlook(green)));


Tuliskan kedua perpotongan (intersection) tersebut.


\>writeln(povintersection([mesh,cl],povlook(red))); ...  
\>   writeln(povintersection([mesh,ll],povlook(gray)));


Tuliskan sebuah titik pada nilai maksimumnya.


\>writeln(povpoint([1/2,1/2,1/4],povlook(gray),size=2\*defaultpointsize));


Tambahkan sumbu-sumbu dan selesaikan.


\>writeAxes(0,1,0,1,0,1,d=0.015); ...  
\>   povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

# Anaglyph di Povray

Untuk menghasilkan gambar anaglyph untuk kacamata merah/sian
(red/cyan), Povray harus dijalankan dua kali dari posisi kamera yang
berbeda. Proses ini menghasilkan dua file Povray dan dua file PNG,
yang kemudian dimuat menggunakan fungsi loadanaglyph().


Tentu saja, Anda memerlukan kacamata merah/sian untuk melihat
contoh-contoh berikut dengan baik.


Fungsi pov3d() memiliki sakelar (parameter) sederhana untuk
menghasilkan anaglyph.


\>pov3d("-exp(-x^2-y^2)/2",r=2,height=45°,\>anaglyph, ...  
\>     center=[0,0,0.5],zoom=3.5);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Jika Anda membuat sebuah adegan (scene) dengan berbagai objek, Anda
perlu memasukkan pembuatan adegan tersebut ke dalam sebuah fungsi,
lalu menjalankannya dua kali dengan nilai yang berbeda untuk parameter
anaglyph.


\>function myscene ...


      s=povsphere(povc,1);
      cl=povcylinder(-povz,povz,0.5);
      clx=povobject(cl,rotate=xrotate(90°));
      cly=povobject(cl,rotate=yrotate(90°));
      c=povbox([-1,-1,0],1);
      un=povunion([cl,clx,cly,c]);
      obj=povdifference(s,un,povlook(red));
      writeln(obj);
      writeAxes();
    endfunction
</pre>
Fungsi povanaglyph() melakukan semua hal ini. Parameternya seperti
gabungan dari parameter yang ada di povstart() dan povend().


\>povanaglyph("myscene",zoom=4.5);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povanaglyph:
        povray(currentfile,w,h,aspect,exit); 

# Mendefinisikan Objek Sendiri

Antarmuka Povray pada Euler memuat banyak sekali objek. Namun, Anda
tidak terbatas hanya pada objek-objek tersebut. Anda dapat membuat
objek sendiri, yang menggabungkan objek lain, atau berupa objek yang
sepenuhnya baru.


Kita akan mendemonstrasikan sebuah torus. Perintah Povray untuk objek
ini adalah "torus". Jadi, kita mengembalikan sebuah string berisi
perintah ini beserta parameter-parameternya. Perhatikan bahwa torus
selalu berpusat di titik asal (origin).


\>function povdonat (r1,r2,look="") ...


      return "torus {"+r1+","+r2+look+"}";
    endfunction
</pre>
Ini adalah torus pertama kita.


\>t1=povdonat(0.8,0.2)


    torus {0.8,0.2}

Mari kita gunakan objek ini untuk membuat torus kedua, yang
ditranslasikan (digeser) dan dirotasikan (diputar).


\>t2=povobject(t1,rotate=xrotate(90°),translate=[0.8,0,0])


    object { torus {0.8,0.2}
     rotate 90 *x 
     translate &lt;0.8,0,0&gt;
     }

Sekarang kita menempatkan objek-objek ini ke dalam sebuah adegan
(scene). Untuk tampilannya, kita menggunakan Phong Shading.


\>povstart(center=[0.4,0,0],angle=0°,zoom=3.8,aspect=1.5); ...  
\>   writeln(povobject(t1,povlook(green,phong=1))); ...  
\>   writeln(povobject(t2,povlook(green,phong=1))); ...  
\>  
&gt;povend();


memanggil program Povray. Namun, jika terjadi kesalahan (error),
program tersebut tidak


menampilkan pesan kesalahannya. Oleh karena itu, Anda sebaiknya
menggunakan


 &gt;povend(&lt;exit);  

jika ada sesuatu yang tidak berfungsi. Ini akan membiarkan jendela
Povray tetap terbuka.


\>povend(h=320,w=480);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Berikut adalah contoh yang lebih terperinci. Kita menyelesaikan


dan menampilkan titik-titik yang layak (feasible) serta nilai
optimumnya dalam sebuah plot 3D.


\>A=[10,8,4;5,6,8;6,3,2;9,5,6];

\>b=[10,10,10,10]';

\>c=[1,1,1];


Pertama-tama, mari kita periksa apakah contoh ini memiliki solusi atau
tidak.


\>x=simplex(A,b,c,\>max,\>check)'


    [0,  1,  0.5]

Ya, ada.


Selanjutnya kita mendefinisikan dua objek. Yang pertama adalah bidang


\>function oneplane (a,b,look="") ...


      return povplane(a,b,look)
    endfunction
</pre>
Kemudian kita mendefinisikan irisan (intersection) dari semua setengah
ruang (half space) dan sebuah kubus.


\>function adm (A, b, r, look="") ...


      ol=[];
      loop 1 to rows(A); ol=ol|oneplane(A[#],b[#]); end;
      ol=ol|povbox([0,0,0],[r,r,r]);
      return povintersection(ol,look);
    endfunction
</pre>
Sekarang kita dapat memplot adegan (scene) tersebut.


\>povstart(angle=120°,center=[0.5,0.5,0.5],zoom=3.5); ...  
\>   writeln(adm(A,b,2,povlook(green,0.4))); ...  
\>   writeAxes(0,1.3,0,1.6,0,1.5); ...  
\>  
Berikut ini adalah sebuah lingkaran di sekitar nilai optimum.


\>writeln(povintersection([povsphere(x,0.5),povplane(c,c.x')], ...  
\>     povlook(red,0.9)));


Dan kesalahan dalam arah optimum.


\>writeln(povarrow(x,c\*0.5,povlook(red)));


Kita menambahkan teks ke layar. Teks hanyalah sebuah objek 3D. Kita
perlu menempatkan dan memutarnya sesuai dengan sudut pandang kita.


\>writeln(povtext("Linear Problem",[0,0.2,1.3],size=0.05,rotate=5°)); ...  
\>   povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

\>load povray;

\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine64.exe";


    load povray;
    povstart(angle=-10°,center=[0.5,0.5,0.5],zoom=7);
    x=0:0.02:1; y=x'; z=x*y; vx=-y; vy=-x; vz=1;
    mesh=povtriangles(x,y,z,"",vx,vy,vz);
    cl=povdisc([0.5,0.5,0],[1,1,0],2); ll=povdisc([0,0,1/4],[0,0,1],2);
    writeln(povdifference(mesh,povunion([cl,ll]),povlook(green)));
    writeln(povintersection([mesh,cl],povlook(red))); writeln(povintersection([mesh,ll],povlook(gray)));
    writeln(povpoint([1/2,1/2,1/4],povlook(gray),size=2*defaultpointsize));
    writeAxes(0,1,0,1,0,1,d=0.015); povend();

# Contoh Lainnya

Anda dapat menemukan beberapa contoh lainnya untuk Povray di Euler
pada berkas-berkas berikut.


Lihat: Examples/Dandelin Spheres


Lihat: Examples/Donat Math


Lihat: Examples/Trefoil Knot


Lihat: Examples/Optimization by Affine Scaling


Visualisasi Objek Mesh dan Optimasi Bersyarat (Pengali Lagrange)


Masalah Matematika:


Memaksimumkan fungsi objektif:




dengan kendala (syarat) berupa persamaan garis pada bidang-xy:


Penyelesaian Analitik:


Menggunakan metode pengali Lagrange diperoleh titik maksimum pada:




dengan nilai maksimum:


Penjelasan Visualisasi 3D:


1. Permukaan hijau adalah fungsi pelana z = xy yang dibentuk sebagai
objek mesh segitiga halus (povtriangles).


2. Kurva merah adalah perpotongan permukaan dengan bidang kendala x +
y = 1.


3. Kurva abu-abu adalah garis ketinggian (level line) pada ketinggian
z = 1/4.


4. Titik bola abu-abu di (1/2, 1/2, 1/4) menunjukkan titik puncak di
mana garis ketinggian bersinggungan tepat dengan kurva kendala.


    load povray;
    povstart(angle=-10°,center=[0.5,0.5,0.5],zoom=7);
    x=0:0.02:1; y=x'; z=x*y; vx=-y; vy=-x; vz=1;
    mesh=povtriangles(x,y,z,"",vx,vy,vz);
    cl=povdisc([0.5,0.5,0],[1,1,0],2); ll=povdisc([0,0,1/4],[0,0,1],2);
    writeln(povdifference(mesh,povunion([cl,ll]),povlook(green)));
    writeln(povintersection([mesh,cl],povlook(red))); writeln(povintersection([mesh,ll],povlook(gray)));
    writeln(povpoint([1/2,1/2,1/4],povlook(gray),size=2*defaultpointsize));
    writeAxes(0,1,0,1,0,1,d=0.015); povend();

load povray;


povstart(angle=-10°,center=[0.5,0.5,0.5],zoom=7);


x=0:0.02:1; y=x'; z=x*y; vx=-y; vy=-x; vz=1;


mesh=povtriangles(x,y,z,"",vx,vy,vz);


cl=povdisc([0.5,0.5,0],[1,1,0],2); ll=povdisc([0,0,1/4],[0,0,1],2);


writeln(povdifference(mesh,povunion([cl,ll]),povlook(green)));


writeln(povintersection([mesh,cl],povlook(red)));
writeln(povintersection([mesh,ll],povlook(gray)));


writeln(povpoint([1/2,1/2,1/4],povlook(gray),size=2*defaultpointsize));


writeAxes(0,1,0,1,0,1,d=0.015); povend(); 


\>load povray:


    Could not open povray:!
    Error in:
    load povray: ...
                ^

\>\>load povray;


    Syntax error in expression, or unfinished expression!
    Error in:
     &gt;load povray; ...
    ^

\>povstart(angle=-10°,center=[0.5,0.5,0.5],zoom=7);

\>x=0:0.02:1; y=x'; z=x\*y; vx=-y; vy=-x; vz=1;

\>mesh=povtriangles(x,y,z,"",vx,vy,vz);


    Index 4 out of bounds!
     %writeTrianglesAndNormals:
        write(povxyz(x{i,j},y{i,j},z{i,j}));
    writeTriangleMesh:
        %writeTrianglesAndNormals(x,y,z,xv,yv,zv);
    Try "trace errors" to inspect local variables after errors.
    povtriangles:
        writeTriangleMesh(x,y,z,look,xv,yv,zv,simple);

\>cl=povdisc([0.5,0.5,0],[1,1,0],2); ll=povdisc([0,0,1/4],[0,0,1],2);

\>writeln(povdifference(mesh,povunion([cl,ll]),povlook(green)));

\>writeln(povintersection([mesh,cl],povlook(red))); writeln(povintersection([mesh,ll],povlook(gray)));


\>writeln(povpoint([1/2,1/2,1/4],povlook(gray),size=2\*defaultpointsize));


    writeAxes(0,1,0,1,0,1,d=0.015); povend();
    Space between commands expected!
    Found: 
    writeAxes(0,1,0,1,0,1,d=0.015); povend(); (character 10)
    You can disable this in the Options menu.
    Error in:
    ... 1/2,1/4],povlook(gray),size=2*defaultpointsize));
    writeAxes(0, ...
                                                         ^

Contoh Visualisasi 3D (Permukaan Paraboloida Elips dan Kurva Kontur)


Masalah Matematika:


Menampilkan grafik permukaan tiga dimensi dan garis ketinggian (level
curves) dari fungsi dua variabel:


Penjelasan Visualisasi:


1. Grafik pertama (plot3d) memperlihatkan bentuk paraboloida elips
terbuka ke atas dengan titik minimum global di koordinat (0, 0, 0).


2. Warna gradasi (hue) menunjukkan perubahan ketinggian nilai z dari
nilai terendah (biru) hingga tertinggi (merah).


3. Grafik kedua (contour) menampilkan proyeksi garis-garis ketinggian
pada bidang-xy berupa lingkaran-lingkaran konsentris dengan persamaan
x^2 + y^2 = c.


\>plot3d("x^2 + y^2", -2, 2, -2, 2, \>hue, title="Permukaan 3D Paraboloida z = x^2 + y^2"):

\>plot3d("x^2 + y^2", -2, 2, -2, 2, \>contour, \>hue, title="Garis Ketinggian (Contour) z = x^2 + y^2"):


plot3d("x^2 + y^2", -2, 2, -2, 2, &gt;hue, title="Permukaan 3D
Paraboloida z = x^2 + y^2"):


plot3d("x^2 + y^2", -2, 2, -2, 2, &gt;contour, &gt;hue, title="Garis
Ketinggian (Contour) z = x^2 + y^2"):


Contoh Visualisasi 3D POV-Ray (Permukaan Gelombang Sinus-Kosinus)


Masalah Matematika:


Menampilkan visualisasi permukaan halus beresolusi tinggi dengan
pencahayaan realistis menggunakan POV-Ray untuk fungsi dua variabel:


Penjelasan Visualisasi:


Fungsi pov3d() secara otomatis membangun grid permukaan 3D beserta
vektor normal dan pencahayaan POV-Ray, sehingga puncak-puncak bukit
dan lembah permukaan gelombang terlihat jelas secara spasial.


\>load povray;

\>pov3d("sin(x)\*cos(y)", xmin=-pi, xmax=pi, ymin=-pi, ymax=pi, zmin=-1, zmax=1, zoom=3.5):


    Argument zmin not in parameter list of function pov3d.
    
    Parameters:
    x, y, z, xmin, xmax, ymin, ymax, r, n, file, axis, look,  ..
    axiscolor, zoom, distance, angle, height, light, lightcolor,  ..
    background, povray, w, h, shadow, center, fade, xv, yv,  ..
    zv, level, dlevel, levellook, add, loadimg, anaglyph, fscale,  ..
    scale
    
    Error in:
    ... pi, ymin=-pi, ymax=pi, zmin=-1, zmax=1, zoom=3.5): ...
                                                         ^

Contoh 1: Visualisasi 3D Permukaan Hati (Heart Surface)


Masalah Matematika:


Membentuk permukaan tertutup berbentuk hati (love) dalam ruang tiga
dimensi menggunakan sistem persamaan parametrik dengan parameter u dan
v:




untuk batas parameter:


Penjelasan Visualisasi:


Persamaan parametrik di atas memetakan grid dua dimensi (u, v) menjadi
permukaan tertutup simetris berbentuk hati tiga dimensi yang halus
pada ruang koordinat R^3.


\>u=linspace(0,2\*pi,60); v=linspace(0,pi,60)';

\>X=sin(v)\*(15\*sin(u)-4\*sin(3\*u));

\>Y=8\*cos(v)\*ones(size(u));

\>Z=sin(v)\*(15\*cos(u)-5\*cos(2\*u)-2\*cos(3\*u)-cos(4\*u));

\>plot3d(X,Y,Z,\>hue,title="Permukaan Hati (Love) 3D"):


Contoh 2: Visualisasi 3D Permukaan Bunga (5 Kelopak)


Masalah Matematika:


Menampilkan permukaan tiga dimensi menyerupai kelopak bunga mekar
menggunakan fungsi periodik kombinasi sinus dan kosinus:




pada domain:


Penjelasan Visualisasi:


1. Suku pertama membentuk kelengkungan dasar kelopak di sekitar pusat
bunga (0,0).


2. Suku kedua menggunakan fungsi sudut polar atan2(y,x) dikalikan 5
untuk membentuk 5 lekukan kelopak bunga yang simetris secara radial.


\>plot3d("cos(sqrt(x^2+y^2)) + 0.4\*sin(5\*atan2(y,x))\*sqrt(x^2+y^2)", -4, 4, -4, 4, \>hue, title="Permukaan Bunga 3D (5 Kelopak)"):


Contoh 3: Visualisasi 3D Cincin Donat (Torus)


Masalah Matematika:


Membentuk permukaan torus (cincin berongga) dengan jari-jari utama R =
3 dan jari-jari tabung r = 1 melalui persamaan parametrik:




dengan batas sudut:


Penjelasan Visualisasi:


Permukaan torus dihasilkan dari pemutaran sebuah lingkaran
berjari-jari r = 1 mengelilingi sumbu-z pada jarak R = 3 dari titik
asal, membentuk geometri donat 3D yang mulus.


\>u=linspace(0,2\*pi,60); v=linspace(0,2\*pi,40)';

\>X=(3+cos(v))\*cos(u);


\>Y=(3+cos(v))\*sin(u);

\>Z=sin(v)\*ones(size(u));

\>plot3d(X,Y,Z,\>hue,title="Permukaan Cincin Donat (Torus) 3D"):


Contoh 4: Visualisasi 3D Cangkang Keong (Seashell Spiral)


Masalah Matematika:


Memodelkan bentuk cangkang kerang spiral logaritmik tiga dimensi
menggunakan persamaan parametrik:




untuk parameter:


Penjelasan Visualisasi:


Persamaan ini memadukan gerak melingkar dengan penyusutan jari-jari
secara linear terhadap sudut putar v sehingga membentuk struktur
spiral kerucut menyerupai cangkang siput laut.


\>u=linspace(0,2\*pi,40); v=linspace(0,2\*pi,80)';

\>X=(1-v/(2\*pi))\*cos(2\*v)\*(1+cos(u))+0.1\*cos(2\*v)\*ones(size(u));

\>Y=(1-v/(2\*pi))\*sin(2\*v)\*(1+cos(u))+0.1\*sin(2\*v)\*ones(size(u));

\>Z=(v/pi)\*ones(size(u))+(1-v/(2\*pi))\*sin(u);

\>plot3d(X,Y,Z,\>hue,title="Permukaan Cangkang Keong (Seashell) 3D"):


