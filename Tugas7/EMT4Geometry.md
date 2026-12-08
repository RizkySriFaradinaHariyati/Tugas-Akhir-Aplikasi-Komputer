# EMT4Geometry
Nama: Rizky Sri Faradina Hariyati


NIM: 25030630002


Kelas: Matematika B 2025


# Visualisasi dan Perhitungan Geometri dengan EMT

Euler menyediakan beberapa fungsi untuk melakukan visualisasi dan
perhitungan geometri, baik secara numerik maupun analitik (seperti
biasanya tentunya, menggunakan Maxima). Fungsi-fungsi untuk
visualisasi dan perhitungan geometeri tersebut disimpan di dalam file
program "geometry.e", sehingga file tersebut harus dipanggil sebelum
menggunakan fungsi-fungsi atau perintah-perintah untuk geometri.


\>load geometry


    Numerical and symbolic geometry.

## Fungsi-fungsi Geometri

Fungsi-fungsi untuk Menggambar Objek Geometri:


  defaultd:=textheight()*1.5: nilai asli untuk parameter d  
  setPlotrange(x1,x2,y1,y2): menentukan rentang x dan y pada bidang koordinat  
  setPlotRange(r): pusat bidang koordinat (0,0) dan batas-batas sumbu-x dan y adalah -r sd r  
  plotPoint (P, "P"): menggambar titik P dan diberi label "P"  
  plotSegment (A,B, "AB", d): menggambar ruas garis AB, diberi label "AB" sejauh d  
  plotLine (g, "g", d): menggambar garis g diberi label "g" sejauh d  
  plotCircle (c,"c",v,d): Menggambar lingkaran c dan diberi label "c"  
  plotLabel (label, P, V, d): menuliskan label pada posisi P  

Fungsi-fungsi Geometri Analitik (numerik maupun simbolik):


  turn(v, phi): memutar vektor v sejauh phi  
  turnLeft(v):   memutar vektor v ke kiri  
  turnRight(v):  memutar vektor v ke kanan  
  normalize(v): normal vektor v  
  crossProduct(v, w): hasil kali silang vektorv dan w.  
  lineThrough(A, B): garis melalui A dan B, hasilnya [a,b,c] sdh. ax+by=c.  
  lineWithDirection(A,v): garis melalui A searah vektor v  
  getLineDirection(g): vektor arah (gradien) garis g  
  getNormal(g): vektor normal (tegak lurus) garis g  
  getPointOnLine(g):  titik pada garis g  
  perpendicular(A, g):  garis melalui A tegak lurus garis g  
  parallel (A, g):  garis melalui A sejajar garis g  
  lineIntersection(g, h):  titik potong garis g dan h  
  projectToLine(A, g):   proyeksi titik A pada garis g  
  distance(A, B):  jarak titik A dan B  
  distanceSquared(A, B):  kuadrat jarak A dan B  
  quadrance(A, B): kuadrat jarak A dan B  
  areaTriangle(A, B, C):  luas segitiga ABC  
  computeAngle(A, B, C):   besar sudut &lt;ABC  
  angleBisector(A, B, C): garis bagi sudut &lt;ABC  
  circleWithCenter (A, r): lingkaran dengan pusat A dan jari-jari r  
  getCircleCenter(c):  pusat lingkaran c  
  getCircleRadius(c):  jari-jari lingkaran c  
  circleThrough(A,B,C):  lingkaran melalui A, B, C  
  middlePerpendicular(A, B): titik tengah AB  
  lineCircleIntersections(g, c): titik potong garis g dan lingkran c  
  circleCircleIntersections (c1, c2):  titik potong lingkaran c1 dan c2  
  planeThrough(A, B, C):  bidang melalui titik A, B, C  

Fungsi-fungsi Khusus Untuk Geometri Simbolik:


  getLineEquation (g,x,y): persamaan garis g dinyatakan dalam x dan y  
  getHesseForm (g,x,y,A): bentuk Hesse garis g dinyatakan dalam x dan y dengan titik A pada  
  sisi positif (kanan/atas) garis  
  quad(A,B): kuadrat jarak AB  
  spread(a,b,c): Spread segitiga dengan panjang sisi-sisi a,b,c, yakni sin(alpha)^2 dengan  
  alpha sudut yang menghadap sisi a.  
  crosslaw(a,b,c,sa): persamaan 3 quads dan 1 spread pada segitiga dengan panjang sisi a, b, c.  
  triplespread(sa,sb,sc): persamaan 3 spread sa,sb,sc yang memebntuk suatu segitiga  
  doublespread(sa): Spread sudut rangkap Spread 2*phi, dengan sa=sin(phi)^2 spread a.  

## Contoh 1: Luas, Lingkaran Luar, Lingkaran Dalam Segitiga

Untuk menggambar objek-objek geometri, langkah pertama adalah menentukan rentang sumbu-sumbu
koordinat. Semua objek geometri akan digambar pada satu bidang koordinat, sampai didefinisikan
bidang koordinat yang baru.


\>setPlotRange(-0.5,2.5,-0.5,2.5); // mendefinisikan bidang koordinat baru 


Sekarang tetapkan tiga titik dan plot titik-titik tersebut.


\>A=[1,0]; plotPoint(A,"A"); // definisi dan gambar tiga titik

\>B=[0,1]; plotPoint(B,"B");

\>C=[2,2]; plotPoint(C,"C");


Kemudian tiga segmen.


\>plotSegment(A,B,"c"); // c=AB

\>plotSegment(B,C,"a"); // a=BC

\>plotSegment(A,C,"b"); // b=AC


Fungsi geometri mencakup fungsi untuk membuat garis dan lingkaran.
Format untuk garis adalah $[a,b,c]$, yang merepresentasikan garis
dengan persamaan $ax+by=c$.


\>lineThrough(B,C) // garis yang melalui B dan C


    [-1,  2,  2]

Hitung garis tegak lurus yang melalui $A$ pada $BC$.


\>h=perpendicular(A,lineThrough(B,C)); // garis h tegak lurus BC melalui A


Dan titik potongnya dengan $BC$.


\>D=lineIntersection(h,lineThrough(B,C)); // D adalah titik potong h dan BC


Plot ini.


\>plotPoint(D,value=1); // koordinat D ditampilkan

\>aspect(1); plotSegment(A,D): // tampilkan semua gambar hasil plot...()


Hitung luas ABC:


\>norm(A-D)\*norm(B-C)/2 // AD=norm(A-D), BC=norm(B-C)


    1.5

Bandingkan dengan rumus determinan.


\>areaTriangle(A,B,C) // hitung luas segitiga langusng dengan fungsi


    1.5

Cara lain menghitung luas segitigas ABC:


\>distance(A,D)\*distance(B,C)/2


    1.5

Sudut di C.


\>degprint(computeAngle(B,C,A))


    36°52'11.63''

Sekarang lingkaran luar dari segitiga tersebut.


\>c=circleThrough(A,B,C); // lingkaran luar segitiga ABC

\>R=getCircleRadius(c); // jari2 lingkaran luar 

\>O=getCircleCenter(c); // titik pusat lingkaran c 

\>plotPoint(O,"O"); // gambar titik "O"

\>plotCircle(c,"Lingkaran luar segitiga ABC"):


Tampilkan koordinat titik pusat dan jari-jari lingkaran luar.


\>O, R


    [1.16667,  1.16667]
    1.17851130198

Sekarang akan digambar lingkaran dalam segitiga ABC. Titik pusat lingkaran dalam adalah
titik potong garis-garis bagi sudut.


\>l=angleBisector(A,C,B); // garis bagi <ACB

\>g=angleBisector(C,A,B); // garis bagi <CAB

\>P=lineIntersection(l,g) // titik potong kedua garis bagi sudut


    [0.86038,  0.86038]

Tambahkan semuanya ke dalam grafik (plot).


\>color(5); plotLine(l); plotLine(g); color(1); // gambar kedua garis bagi sudut

\>plotPoint(P,"P"); // gambar titik potongnya

\>r=norm(P-projectToLine(P,lineThrough(A,B))) // jari-jari lingkaran dalam


    0.509653732104

\>plotCircle(circleWithCenter(P,r),"Lingkaran dalam segitiga ABC"): // gambar lingkaran dalam


## Latihan

1. Tentukan ketiga titik singgung lingkaran dalam dengan sisi-sisi
segitiga ABC.


2. Gambar segitiga dengan titik-titik sudut ketiga titik singgung
tersebut. Merupakan segitiga apakah itu?


3. Hitung luas segitiga tersebut.


4. Tunjukkan bahwa garis bagi sudut yang ke tiga juga melalui titik
pusat lingkaran dalam.


5. Gambar jari-jari lingkaran dalam.


6. Hitung luas lingkaran luar dan luas lingkaran dalam segitiga ABC.
Adakah hubungan antara luas kedua lingkaran tersebut dengan luas
segitiga ABC?


# Contoh 2: Geometri Smbolik

Kita dapat menghitung geometri eksak dan simbolik menggunakan Maxima.


Berkas \texttt{geometry.e} menyediakan fungsi-fungsi yang sama (dan
lebih banyak lagi) di dalam Maxima. Namun, sekarang kita dapat
menggunakan komputasi simbolik.


\>A &= [1,0]; B &= [0,1]; C &= [2,2]; // menentukan tiga titik A, B, C


Fungsi-fungsi untuk garis dan lingkaran bekerja persis seperti fungsi
pada Euler, tetapi menyediakan komputasi simbolik.


\>c &= lineThrough(B,C) // c=BC


    
                                 [- 1, 2, 2]
    

Kita dapat memperoleh persamaan suatu garis dengan mudah.


\>$getLineEquation(c,x,y), $solve(%,y) | expand // persamaan garis c

\>$getLineEquation(lineThrough([x1,y1],[x2,y2]),x,y), $solve(%,y) // persamaan garis melalui(x1, y1) dan (x2, y2)

\>$getLineEquation(lineThrough(A,[x1,y1]),x,y) // persamaan garis melalui A dan (x1, y1)

\>h &= perpendicular(A,lineThrough(B,C)) // h melalui A tegak lurus BC


    
                                  [2, 1, 2]
    

\>Q &= lineIntersection(c,h) // Q titik potong garis c=BC dan h


    
                                     2  6
                                    [-, -]
                                     5  5
    

\>$projectToLine(A,lineThrough(B,C)) // proyeksi A pada BC

\>$distance(A,Q) // jarak AQ

\>cc &= circleThrough(A,B,C); $cc // (titik pusat dan jari-jari) lingkaran melalui A, B, C

\>r&=getCircleRadius(cc); $r , $float(r) // tampilkan nilai jari-jari

\>$computeAngle(A,C,B) // nilai <ACB

\>$solve(getLineEquation(angleBisector(A,C,B),x,y),y)[1] // persamaan garis bagi <ACB

\>P &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A)); $P // titik potong 2 garis bagi sudut

\>P() // hasilnya sama dengan perhitungan sebelumnya


    [0.86038,  0.86038]

## Perpotongan Garis dan Lingkaran

Tentu saja, kita juga dapat mencari perpotongan antara garis dengan
lingkaran, serta antara lingkaran dengan lingkaran.


\>A &:= [1,0]; c=circleWithCenter(A,4);

\>B &:= [1,2]; C &:= [2,1]; l=lineThrough(B,C);

\>setPlotRange(5); plotCircle(c); plotLine(l);


Perpotongan antara sebuah garis dan sebuah lingkaran menghasilkan dua
titik beserta jumlah titik potongnya.


\>{P1,P2,f}=lineCircleIntersections(l,c);

\>P1, P2, f


    [4.64575,  -1.64575]
    [-0.645751,  3.64575]
    2

\>plotPoint(P1); plotPoint(P2):


Hal yang sama di dalam Maxima.


\>c &= circleWithCenter(A,4) // lingkaran dengan pusat A jari-jari 4


    
                                  [1, 0, 4]
    

\>l &= lineThrough(B,C) // garis l melalui B dan C


    
                                  [1, 1, 3]
    

\>$lineCircleIntersections(l,c) | radcan, // titik potong lingkaran c dan garis l


Akan ditunjukkan bahwa sudut-sudut yang menghadap bsuusr yang sama adalah sama besar.


\>C=A+normalize([-2,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>C=A+normalize([-4,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>insimg;


## Garis Sumbu

Berikut adalah langkah-langkah menggambar garis sumbu ruas garis AB:


1. Gambar lingkaran dengan pusat A melalui B.


2. Gambar lingkaran dengan pusat B melalui A.


3. Tarik garis melallui kedua titik potong kedua lingkaran tersebut. Garis ini merupakan
garis sumbu (melalui titik tengah dan tegak lurus) AB.


\>A=[2,2]; B=[-1,-2];

\>c1=circleWithCenter(A,distance(A,B));

\>c2=circleWithCenter(B,distance(A,B));

\>{P1,P2,f}=circleCircleIntersections(c1,c2);

\>l=lineThrough(P1,P2);

\>setPlotRange(5); plotCircle(c1); plotCircle(c2);

\>plotPoint(A); plotPoint(B); plotSegment(A,B); plotLine(l):


Selanjutnya, kita melakukan hal yang sama di dalam Maxima dengan
koordinat umum.


\>A &= [a1,a2]; B &= [b1,b2];

\>c1 &= circleWithCenter(A,distance(A,B));

\>c2 &= circleWithCenter(B,distance(A,B));

\>P &= circleCircleIntersections(c1,c2); P1 &= P[1]; P2 &= P[2];


Persamaan-persamaan untuk titik potong tersebut cukup rumit. Namun,
kita dapat menyederhanakannya jika kita menyelesaikannya terhadap $y$.


\>g &= getLineEquation(lineThrough(P1,P2),x,y);

\>$solve(g,y)


Ini memang sama dengan garis sumbu (garis tegak lurus tengah), yang
dihitung dengan cara yang sama sekali berbeda.


\>$solve(getLineEquation(middlePerpendicular(A,B),x,y),y)

\>h &=getLineEquation(lineThrough(A,B),x,y);

\>$solve(h,y)


Perhatikan hasil kali gradien garis g dan h adalah:


Artinya kedua garis tegak lurus.


# Contoh 3: Rumus Heron

Rumus Heron menyatakan bahwa luas segitiga dengan panjang sisi-sisi a, b dan c adalah:


atau bisa ditulis dalam bentuk lain:


Untuk membuktikan hal ini kita misalkan C(0,0), B(a,0) dan A(x,y), b=AC, c=AB. Luas segitiga
ABC adalah


Nilai y didapat dengan menyelesaikan sistem persamaan:


\>setPlotRange(-1,10,-1,8); plotPoint([0,0], "C(0,0)"); plotPoint([5.5,0], "B(a,0)");  ...  
\>    plotPoint([7.5,6], "A(x,y)");

\>plotSegment([0,0],[5.5,0], "a",25); plotSegment([5.5,0],[7.5,6],"c",15);  ...  
\>   plotSegment([0,0],[7.5,6],"b",25); 

\>plotSegment([7.5,6],[7.5,0],"t=y",25):

\>&assume(a\>0); sol &= solve([x^2+y^2=b^2,(x-a)^2+y^2=c^2],[x,y])


    
                                      []
    

Ekstrak penyelesaian y.


\>ysol &= y with sol[2][2]; $'y=sqrt(factor(ysol^2))


    Maxima said:
    part: invalid index of list or matrix.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ysol &amp;= y with sol[2][2]; $'y=sqrt(factor(ysol^2)) ...
                            ^

Kita memperoleh rumus Heron.


\>function H(a,b,c) &= sqrt(factor((ysol\*a/2)^2)); $'H(a,b,c)=H(a,b,c)

\>$'Luas=H(2,5,6) // luas segitiga dengan panjang sisi-sisi 2, 5, 6


Tentu saja, setiap segitiga siku-siku adalah kasus yang sudah dikenal
luas.


\>H(3,4,5) //luas segitiga siku-siku dengan panjang sisi 3, 4, 5


    Variable or function ysol not found.
    Try "trace errors" to inspect local variables after errors.
    H:
        useglobal; return a*abs(ysol)/2 
    Error in:
    H(3,4,5) //luas segitiga siku-siku dengan panjang sisi 3, 4, 5 ...
            ^

Dan juga terlihat jelas bahwa ini adalah segitiga dengan luas maksimum
yang memiliki dua sisi 3 dan 4.


\>aspect (1.5); plot2d(&H(3,4,x),1,7): // Kurva luas segitiga sengan panjang sisi 3, 4, x (1<= x <=7)


    Variable or function ysol not found.
    Error in expression: 3*abs(ysol)/2
     %ploteval:
        y0=f$(x[1],args());
    adaptiveevalone:
        s=%ploteval(g$,t;args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n,auto;args());

Kasus umumnya juga berlaku.


\>$solve(diff(H(a,b,c)^2,c)=0,c)


    Maxima said:
    diff: second argument must be a variable; found [1,0,4]
     -- an error. To debug this try: debugmode(true);
    
    Error in:
     $solve(diff(H(a,b,c)^2,c)=0,c) ...
                                  ^

Sekarang mari kita cari himpunan semua titik di mana $b+c=d$ untuk
suatu konstanta d. Sudah diketahui secara umum bahwa himpunan ini
membentuk sebuah elips.


\>s1 &= subst(d-c,b,sol[2]); $s1


    Maxima said:
    part: invalid index of list or matrix.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    s1 &amp;= subst(d-c,b,sol[2]); $s1 ...
                             ^

Dan buatlah fungsi-fungsi dari ini.


\>function fx(a,c,d) &= rhs(s1[1]); $fx(a,c,d), function fy(a,c,d) &= rhs(s1[2]); $fy(a,c,d)


Sekarang kita dapat menggambar himpunan tersebut. Sisi $b$ bervariasi
dari 1 hingga 4. Sudah diketahui secara umum bahwa kita akan
memperoleh sebuah elips.


\>aspect(1); plot2d(&fx(3,x,5),&fy(3,x,5),xmin=1,xmax=4,square=1):


Kita dapat memeriksa persamaan umum untuk elips ini, yaitu


$$\frac{(x-x_m)^2}{u^2}+\frac{(y-y_m)^2}{v^2}=1,$$


di mana $(x_m,y_m)$ adalah titik pusatnya, serta $u$ dan $v$ adalah
setengah sumbu-sumbunya.


\>$ratsimp((fx(a,c,d)-a/2)^2/u^2+fy(a,c,d)^2/v^2 with [u=d/2,v=sqrt(d^2-a^2)/2])


Kita melihat bahwa tinggi, dan dengan demikian luas segitiga tersebut,
mencapai nilai maksimum untuk $x=0$. Oleh karena itu, luas segitiga
dengan $a+b+c=d$ mencapai nilai maksimum apabila segitiga tersebut
sama sisi. Kita ingin menurunkan hal ini secara analitis.


\>eqns &= [diff(H(a,b,d-(a+b))^2,a)=0,diff(H(a,b,d-(a+b))^2,b)=0]; $eqns


Kita memperoleh beberapa nilai minimum, yang berkaitan dengan segitiga
dengan salah satu sisinya bernilai $0$, serta penyelesaian
$a=b=c=\frac{d}{3}$.


\>$solve(eqns,[a,b])


Terdapat juga metode Lagrange, yakni memaksimumkan $H(a,b,c)^2$
terhadap kendala $a+b+c=d$.


\>&solve([diff(H(a,b,c)^2,a)=la,diff(H(a,b,c)^2,b)=la, ...  
\>      diff(H(a,b,c)^2,c)=la,a+b+c=d],[a,b,c,la])


    Maxima said:
    diff: second argument must be a variable; found [1,0,4]
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... la,    diff(H(a,b,c)^2,c)=la,a+b+c=d],[a,b,c,la]) ...
                                                         ^

Kita dapat membuat plot dari situasi tersebut.


Pertama, tentukan titik-titiknya di dalam Maxima.


\>A &= at([x,y],sol[2]); $A


    Maxima said:
    part: invalid index of list or matrix.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    A &amp;= at([x,y],sol[2]); $A ...
                         ^

\>B &= [0,0]; $B, C &= [a,0]; $C


Kemudian tentukan rentang plot, dan plot titik-titik tersebut.


\>setPlotRange(0,5,-2,3); ...  
\>   a=4; b=3; c=2; ...  
\>   plotPoint(mxmeval("B"),"B"); plotPoint(mxmeval("C"),"C"); ...  
\>   plotPoint(mxmeval("A"),"A"):


    Variable a1 not found!
    Use global variables or parameters for string evaluation.
    Error in Evaluate, superfluous characters found.
    Try "trace errors" to inspect local variables after errors.
    mxmeval:
        return evaluate(mxm(s));
    Error in:
    ... otPoint(mxmeval("C"),"C"); plotPoint(mxmeval("A"),"A"): ...
                                                         ^

Plot segmen-segmen garis tersebut.


\>plotSegment(mxmeval("A"),mxmeval("C")); ...  
\>   plotSegment(mxmeval("B"),mxmeval("C")); ...  
\>   plotSegment(mxmeval("B"),mxmeval("A")):


    Variable a1 not found!
    Use global variables or parameters for string evaluation.
    Error in Evaluate, superfluous characters found.
    Try "trace errors" to inspect local variables after errors.
    mxmeval:
        return evaluate(mxm(s));
    Error in:
    plotSegment(mxmeval("A"),mxmeval("C")); plotSegment(mxmeval("B ...
                            ^

Hitung garis sumbu (garis tegak lurus di titik tengah) di dalam
Maxima.


\>h &= middlePerpendicular(A,B); g &= middlePerpendicular(B,C);


Dan titik pusat dari lingkaran luar tersebut.


\>U &= lineIntersection(h,g);


Kita memperoleh rumus untuk jari-jari lingkaran luar segitiga
tersebut.


\>&assume(a\>0,b\>0,c\>0); $distance(U,B) | radcan


Mari kita tambahkan lingkaran luar ini ke dalam plot.


\>plotPoint(U()); ...  
\>   plotCircle(circleWithCenter(mxmeval("U"),mxmeval("distance(U,C)"))):


    Variable a2 not found!
    Use global variables or parameters for string evaluation.
    Error in ^
    Error in expression: [a/2,(a2^2+a1^2-a*a1)/(2*a2)]
    Error in:
    plotPoint(U()); plotCircle(circleWithCenter(mxmeval("U"),mxmev ...
                 ^

Dengan menggunakan geometri, kita menurunkan rumus sederhana


$$\frac{a}{\sin(\alpha)}=2r$$


untuk jari-jari tersebut. Kita dapat memeriksa apakah rumus ini
benar-benar berlaku dengan Maxima. Maxima akan memfaktorkannya hanya
jika kita menguadratkannya.


\>$c^2/sin(computeAngle(A,B,C))^2  | factor


*Contoh 4: Garis Euler dan Parabola


Garis Euler adalah garis yang ditentukan dari sembarang segitiga yang
tidak sama sisi. Garis ini merupakan garis pusat dari segitiga
tersebut, dan melalui beberapa titik penting yang ditentukan dari
segitiga, termasuk titik tinggi (\textit{orthocenter}), titik pusat
lingkaran luar (\textit{circumcenter}), titik berat
(\textit{centroid}), titik Exeter, dan titik pusat lingkaran sembilan
titik dari segitiga tersebut.


Sebagai demonstrasi, kita menghitung dan memplot garis Euler pada
sebuah segitiga.


Pertama, kita mendefinisikan titik-titik sudut segitiga di dalam
Euler. Kita menggunakan definisi yang dapat terlihat di dalam ekspresi
simbolis.


\>A::=[-1,-1]; B::=[2,0]; C::=[1,2];


Untuk memplot objek-objek geometris, kita menyiapkan area plot, lalu
menambahkan titik-titik ke dalamnya. Semua plot objek geometris
ditambahkan ke plot yang sedang aktif.


\>setPlotRange(3); plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C");


Kita juga dapat menambahkan sisi-sisi dari segitiga tersebut.


\>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,A,""):


Berikut adalah luas segitiga dengan menggunakan rumus determinan.
Tentu saja, kita harus mengambil nilai mutlak dari hasil ini.


\>$areaTriangle(A,B,C)


Kita dapat menghitung koefisien-koefisien dari sisi $c$.


\>c &= lineThrough(A,B)


    
                                [- 1, 3, - 2]
    

Dan juga mendapatkan rumus untuk garis ini.


\>$getLineEquation(c,x,y)


Untuk bentuk normal Hesse, kita perlu menentukan sebuah titik
sedemikian rupa sehingga titik tersebut berada di sisi positif dari
bentuk Hesse. Memasukkan titik tersebut akan menghasilkan jarak
positif ke garis tersebut.


\>$getHesseForm(c,x,y,C), $at(%,[x=C[1],y=C[2]])


Sekarang kita menghitung lingkaran luar dari segitiga $ABC$.


\>LL &= circleThrough(A,B,C); $getCircleEquation(LL,x,y)

\>O &= getCircleCenter(LL); $O


Plot lingkaran dan titik pusatnya. $Cu$ dan $U$ bersifat simbolis.
Kita mengevaluasi ekspresi-ekspresi ini untuk Euler.


\>plotCircle(LL()); plotPoint(O(),"O"):


Kita dapat menghitung perpotongan garis-garis tinggi pada segitiga
$ABC$ (titik tinggi atau \textit{orthocenter}) secara numerik dengan
perintah berikut.


\>H &= lineIntersection(perpendicular(A,lineThrough(C,B)),...  
\>     perpendicular(B,lineThrough(A,C))); $H


Sekarang kita dapat menghitung garis Euler dari segitiga tersebut.


\>el &= lineThrough(H,O); $getLineEquation(el,x,y)


Tambahkan garis tersebut ke dalam plot kita.


\>plotPoint(H(),"H"); plotLine(el(),"Garis Euler"):


Titik berat (\textit{gravitational center}) seharusnya berada pada
garis ini.


\>M &= (A+B+C)/3; $getLineEquation(el,x,y) with [x=M[1],y=M[2]]

\>plotPoint(M(),"M"): // titik berat


Teori menyatakan bahwa MH = 2*MO. Kita perlu menyederhanakannya
menggunakan \texttt{radcan} untuk membuktikan hal ini.


\>$distance(M,H)/distance(M,O)|radcan


Fungsi-fungsi tersebut juga mencakup fungsi untuk sudut.


\>$computeAngle(A,C,B), degprint(%())


    60°15'18.43''

Persamaan untuk pusat lingkaran dalam (\textit{incircle}) tersebut
tidak terlalu bagus.


\>Q &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A))|radcan; $Q


Mari kita hitung juga ekspresi untuk jari-jari lingkaran dalam
(\textit{inscribed circle}).


\>r &= distance(Q,projectToLine(Q,lineThrough(A,B)))|ratsimp; $r

\>LD &=  circleWithCenter(Q,r); // Lingkaran dalam


Mari kita tambahkan ini ke dalam plot.


\>color(5); plotCircle(LD()):


## Parabola

Selanjutnya akan dicari persamaan tempat kedudukan titik-titik yang berjarak sama ke titik C
dan ke garis AB.


\>p &= getHesseForm(lineThrough(A,B),x,y,C)-distance([x,y],C); $p='0


Persamaan tersebut dapat digambar menjadi satu dengan gambar sebelumnya.


\>plot2d(p,level=0,add=1,contourcolor=6):


Ini seharusnya merupakan suatu fungsi, tetapi penyelesai bawaan dari
Maxima hanya dapat menemukan solusinya jika kita menguadratkan
persamaan tersebut. Akibatnya, kita mendapatkan solusi palsu.


\>akar &= solve(getHesseForm(lineThrough(A,B),x,y,C)^2-distance([x,y],C)^2,y)


    
            [y = - 3 x - sqrt(70) sqrt(9 - 2 x) + 26, 
                                  y = - 3 x + sqrt(70) sqrt(9 - 2 x) + 26]
    

Solusi pertama adalah


maxima: akar[1]


Menambahkan solusi pertama ke dalam plot menunjukkan bahwa solusi
tersebut memang merupakan lintasan yang kita cari. Teori menyatakan
bahwa kurva tersebut adalah parabola yang diputar.


\>plot2d(&rhs(akar[1]),add=1):

\>function g(x) &= rhs(akar[1]); $'g(x)= g(x)// fungsi yang mendefinisikan kurva di atas

\>T &=[-1, g(-1)]; // ambil sebarang titik pada kurva tersebut

\>dTC &= distance(T,C); $fullratsimp(dTC), $float(%) // jarak T ke C

\>U &= projectToLine(T,lineThrough(A,B)); $U // proyeksi T pada garis AB 

\>dU2AB &= distance(T,U); $fullratsimp(dU2AB), $float(%) // jatak T ke AB


Ternyata jarak T ke C sama dengan jarak T ke AB. Coba Anda pilih titik T yang lain dan
ulangi perhitungan-perhitungan di atas untuk menunjukkan bahwa hasilnya juga sama.


# Contoh 5: Trigonometri Rasional

Hal ini terinspirasi oleh ceramah N.J. Wildberger. Dalam bukunya
"Divine Proportions", Wildberger mengusulkan untuk mengganti konsep
klasik jarak dan sudut dengan kuadrans dan sebaran. Dengan menggunakan
keduanya, sangat mungkin untuk menghindari fungsi trigonometri dalam
banyak contoh, dan tetap bersifat "rasional".


Berikut ini, saya memperkenalkan konsep-konsep tersebut, dan
menyelesaikan beberapa soal. Saya menggunakan komputasi simbolis
Maxima di sini, yang menyembunyikan keunggulan utama dari trigonometri
rasional bahwa perhitungannya dapat dilakukan hanya dengan kertas dan
pensil. Anda dipersilakan untuk memeriksa hasilnya tanpa komputer.


Intinya adalah bahwa komputasi rasional simbolis sering kali
menghasilkan hasil yang sederhana. Sebaliknya, trigonometri klasik
menghasilkan bentuk trigonometri yang rumit, yang hanya dapat
dievaluasi menjadi aproksimasi numerik.


\>load geometry;


Sebagai pengantar pertama, kita menggunakan segitiga siku-siku dengan
proporsi Mesir yang terkenal yaitu 3, 4, dan 5. Perintah-perintah
berikut adalah perintah Euler untuk menggambar geometri bidang yang
terdapat dalam berkas Euler "geometry.e".


\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg(30);


Tentu saja,


di mana wa adalah sudut di A. Cara umum untuk menghitung sudut ini
adalah dengan mengambil invers dari fungsi sinus. Hasilnya adalah
sudut yang rumit, yang hanya dapat dicetak secara aproksimasi.


\>wa := arcsin(3/5); degprint(wa)


    36°52'11.63''

Trigonometri rasional berusaha menghindari hal ini.


Konsep pertama dari trigonometri rasional adalah kuadrans, yang
menggantikan jarak. Faktanya, kuadrans hanyalah jarak yang
dikuadratkan. Berikut ini, a, b, dan c menyatakan kuadrans dari
sisi-sisinya.


Teorema Pythagoras kemudian menjadi sangat sederhana, yaitu a+b=c.


\>a &= 3^2; b &= 4^2; c &= 5^2; &a+b=c


    
                                   25 = 25
    

Konsep kedua dari trigonometri rasional adalah sebaran. Sebaran
mengukur bukaan di antara garis-garis. Nilainya adalah 0 jika
garis-garisnya sejajar, dan 1 jika garis-garisnya tegak lurus. Sebaran
merupakan kuadrat dari sinus sudut di antara kedua garis tersebut.


Sebaran dari garis AB dan AC pada gambar di atas didefinisikan sebagai


di mana a dan c adalah kuadrans dari sebarang segitiga siku-siku
dengan salah satu sudutnya di A.


\>sa &= a/c; $sa


Tentu saja, ini lebih mudah dihitung daripada sudut. Namun, Anda
kehilangan sifat di mana sudut-sudut dapat dijumlahkan dengan mudah.


Tentu saja, kita dapat mengonversi nilai aproksimasi kita untuk sudut
wa menjadi sebuah sebaran, dan mencetaknya sebagai pecahan.


\>fracprint(sin(wa)^2)


    9/25

Hukum kosinus dari trigonometri klasik diterjemahkan menjadi "hukum
silang" berikut ini.


Di sini a, b, dan c adalah kuadrans dari sisi-sisi segitiga, dan sa
adalah sebaran di sudut A. Seperti biasa, sisi a berhadapan dengan
sudut A.


Hukum-hukum ini diimplementasikan di dalam berkas geometry.e yang
telah kita muat ke dalam Euler.


\>$crosslaw(aa,bb,cc,saa)


Dalam kasus kita, kita mendapatkan


\>$crosslaw(a,b,c,sa)


Mari kita gunakan hukum silang ini untuk mencari sebaran di A. Untuk
melakukannya, kita menyusun hukum silang untuk kuadrans a, b, dan c,
lalu menyelesaikannya untuk sebaran sa yang tidak diketahui.


Anda dapat melakukannya dengan tangan secara mudah, tetapi saya
menggunakan Maxima. Tentu saja, kita mendapatkan hasil yang sudah kita
peroleh sebelumnya.


\>$crosslaw(a,b,c,x), $solve(%,x)


Kita sudah mengetahui hal ini. Definisi dari sebaran adalah kasus
khusus dari hukum silang.


Kita juga dapat menyelesaikannya untuk a, b, dan c secara umum.
Hasilnya adalah sebuah rumus yang menghitung sebaran suatu sudut pada
segitiga jika diketahui kuadrans dari ketiga sisinya.


\>$solve(crosslaw(aa,bb,cc,x),x)


Kita dapat membuat sebuah fungsi dari hasil tersebut. Fungsi semacam
itu sudah didefinisikan di dalam berkas geometry.e pada Euler.


\>$spread(a,b,c)


Sebagai contoh, kita dapat menggunakannya untuk menghitung sudut dari
sebuah segitiga dengan sisi-sisi


Hasilnya bersifat rasional, yang tidak begitu mudah didapatkan jika
kita menggunakan trigonometri klasik.


\>$spread(a,a,4\*a/7)


Ini adalah sudut dalam derajat.


\>degprint(arcsin(sqrt(6/7)))


    67°47'32.44''

## Contoh Lain

Sekarang, mari kita coba contoh yang lebih lanjut.


Kita menetapkan tiga titik sudut dari sebuah segitiga sebagai berikut.


\>A&:=[1,2]; B&:=[4,3]; C&:=[0,4]; ...  
\>   setPlotRange(-1,5,1,7); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


Dengan menggunakan Pythagoras, mudah untuk menghitung jarak antara dua
titik. Pertama-tama saya menggunakan fungsi distance dari berkas Euler
untuk geometri. Fungsi distance tersebut menggunakan geometri klasik.


\>$distance(A,B)


Euler juga memuat fungsi-fungsi untuk menghitung kuadrans antara dua
titik.


Pada contoh berikut, karena c+b tidak sama dengan a, segitiga tersebut
bukan segitiga siku-siku.


\>c &= quad(A,B); $c, b &= quad(A,C); $b, a &= quad(B,C); $a,


Pertama-tama, mari kita hitung sudut tradisionalnya. Fungsi
computeAngle menggunakan metode biasa yang didasarkan pada hasil kali
titik dari dua vektor. Hasilnya berupa aproksimasi bilangan titik
mengambang.


\>wb &= computeAngle(A,B,C); $wb, $(wb/pi\*180)()


    32.4711922908

Dengan menggunakan pensil dan kertas, kita dapat melakukan hal yang
sama dengan hukum silang. Kita memasukkan kuadrans a, b, dan c ke
dalam hukum silang tersebut dan menyelesaikannya untuk x.


\>$crosslaw(a,b,c,x), $solve(%,x), //(b+c-a)^=4b.c(1-x)


Itulah yang dilakukan oleh fungsi spread yang didefinisikan di dalam
"geometry.e".


\>sb &= spread(b,a,c); $sb


Maxima mendapatkan hasil yang sama menggunakan trigonometri biasa,
jika kita memaksanya. Maxima menyederhanakan suku sin(arccos(...))
menjadi hasil pecahan. Kebanyakan siswa tidak akan mampu melakukan hal
ini.


\>$sin(computeAngle(A,B,C))^2


Setelah kita mendapatkan sebaran di B, kita dapat menghitung tinggi ha
pada sisi a. Ingatlah bahwa


berdasarkan definisinya.


\>ha &= c\*sb; $ha


Gambar berikut dibuat menggunakan program geometri C.a.R., yang dapat
menggambar kuadrans dan sebaran.


image: (20) Rational_Geometry_CaR.png


Berdasarkan definisinya, panjang dari ha adalah akar kuadrat dari
kuadransnya.


\>$sqrt(ha)


Sekarang kita dapat menghitung luas segitiga tersebut. Jangan lupa
bahwa kita sedang berurusan dengan kuadrans!


\>$sqrt(ha)\*sqrt(a)/2


Rumus determinan yang biasa memberikan hasil yang sama.


\>$areaTriangle(B,A,C)


## Rumus Heron

Sekarang, mari kita selesaikan masalah ini secara umum!


\>&remvalue(a,b,c,sb,ha);


Pertama-tama kita hitung sebaran di B untuk sebuah segitiga dengan
sisi-sisi a, b, dan c. Kemudian kita hitung kuadrat dari luasnya
("kuadrea"?), memfaktorkannya dengan Maxima, dan kita mendapatkan
rumus Heron yang terkenal.


Harus diakui, hal ini sulit dilakukan dengan pensil dan kertas.


\>$spread(b^2,c^2,a^2), $factor(%\*c^2\*a^2/4)


## Aturan Sebaran Tiga

Kelemahan dari sebaran adalah bahwa nilainya tidak lagi dijumlahkan
secara sederhana seperti halnya sudut.


Namun, ketiga sebaran dari sebuah segitiga memenuhi aturan "sebaran
tiga" berikut ini.


\>&remvalue(sa,sb,sc); $triplespread(sa,sb,sc)


Aturan ini berlaku untuk tiga sudut mana pun yang jumlahnya sama
dengan 180°.


Karena sebaran dari


adalah sama, aturan sebaran tiga ini juga berlaku, jika


Karena sebaran dari sudut negatif nilainya sama, aturan sebaran tiga
ini juga tetap berlaku, jika


Sebagai contoh, kita dapat menghitung sebaran dari sudut 60°. Nilainya
adalah 3/4. Namun, persamaan-persamaan tersebut memiliki solusi kedua,
di mana semua sebarannya bernilai 0.


\>$solve(triplespread(x,x,x),x)


Sebaran dari 90° jelas bernilai 1. Jika dua sudut berjumlah 90°,
sebarannya menyelesaikan persamaan sebaran tiga dengan a, b, 1.
Melalui perhitungan berikut ini, kita mendapatkan a + b = 1.


\>$triplespread(x,y,1), $solve(%,x)


Karena sebaran dari 180°-t sama dengan sebaran dari t, rumus sebaran
tiga juga berlaku jika salah satu sudutnya merupakan jumlah atau
selisih dari dua sudut lainnya.


Dengan demikian, kita dapat mencari sebaran dari sudut ganda.
Perhatikan bahwa terdapat dua solusi lagi. Kita jadikan ini sebagai
sebuah fungsi.


\>$solve(triplespread(a,a,x),x), function doublespread(a) &= factor(rhs(%[1]))


    
                                - 4 (a - 1) a
    

## Garis Bagi Sudut

Ini adalah situasi yang sudah kita ketahui.


\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


Mari kita hitung panjang garis bagi sudut di A. Namun, kita ingin
menyelesaikannya untuk a, b, dan c secara umum.


\>&remvalue(a,b,c);


Jadi pertama-tama kita hitung sebaran dari sudut yang dibagi dua di A,
menggunakan rumus sebaran tiga.


Masalah pada rumus ini muncul kembali. Rumus ini memiliki dua solusi.
Kita harus memilih solusi yang benar. Solusi lainnya merujuk pada
sudut yang dibagi dua sebesar 180°-wa.


\>$triplespread(x,x,a/(a+b)), $solve(%,x), sa2 &= rhs(%[1]); $sa2


Mari kita periksa untuk persegi panjang Mesir (segitiga siku-siku
3-4-5).


\>$sa2 with [a=3^2,b=4^2]


Kita dapat mencetak sudutnya di Euler, setelah mengubah sebaran
tersebut menjadi radian.


\>wa2 := arcsin(sqrt(1/10)); degprint(wa2)


    18°26'5.82''

Titik P adalah perpotongan antara garis bagi sudut tersebut dengan
sumbu-y.


\>P := [0,tan(wa2)\*4]


    [0,  1.33333]

\>plotPoint(P,"P"); plotSegment(A,P):


Mari kita periksa sudut-sudut pada contoh spesifik kita.


\>computeAngle(C,A,P), computeAngle(P,A,B)


    0.321750554397
    0.321750554397

Sekarang kita hitung panjang garis bagi AP.


Kita menggunakan teorema sinus pada segitiga APC. Teorema ini
menyatakan bahwa


berlaku pada segitiga mana pun. Jika dikuadratkan, persamaan ini
diterjemahkan menjadi apa yang disebut "hukum sebaran" (spread law)


di mana a, b, c menyatakan kuadrans.


Karena sebaran CPA adalah 1-sa2, dari hukum tersebut kita memperoleh
bisa/1=b/(1-sa2) dan dapat menghitung bisa (kuadrans dari garis bagi
sudut tersebut).


\>&factor(ratsimp(b/(1-sa2))); bisa &= %; $bisa


Mari kita periksa rumus ini untuk nilai-nilai Mesir kita.


\>sqrt(mxmeval("at(bisa,[a=3^2,b=4^2])")), distance(A,P)


    4.21637021356
    4.21637021356

Kita juga dapat menghitung P menggunakan rumus sebaran.


\>py&=factor(ratsimp(sa2\*bisa)); $py


Nilainya sama dengan yang kita dapatkan menggunakan rumus
trigonometri.


\>sqrt(mxmeval("at(py,[a=3^2,b=4^2])"))


    1.33333333333

## Sudut Tali Busur

Perhatikan situasi berikut ini.


\>setPlotRange(1.2); ...  
\>   color(1); plotCircle(circleWithCenter([0,0],1)); ...  
\>   A:=[cos(1),sin(1)]; B:=[cos(2),sin(2)]; C:=[cos(6),sin(6)]; ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   color(3); plotSegment(A,B,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   color(1); O:=[0,0];  plotPoint(O,"0"); ...  
\>   plotSegment(A,O); plotSegment(B,O); plotSegment(C,O,"r"); ...  
\>   insimg;


Kita dapat menggunakan Maxima untuk menyelesaikan rumus sebaran tiga
bagi sudut-sudut di titik pusat O untuk mencari r. Dengan demikian,
kita mendapatkan rumus bagi kuadrat jari-jari lingkaran luar
(pericircle) dalam bentuk kuadrans dari sisi-sisinya.


Kali ini, Maxima menghasilkan beberapa akar (nol) kompleks, yang kita
abaikan.


\>&remvalue(a,b,c,r); // hapus nilai-nilai sebelumnya untuk perhitungan baru

\>rabc &= rhs(solve(triplespread(spread(b,r,r),spread(a,r,r),spread(c,r,r)),r)[4]); $rabc


Kita dapat menjadikannya sebuah fungsi Euler.


\>function periradius(a,b,c) &= rabc;


Mari kita periksa hasilnya untuk titik-titik A, B, dan C kita.


\>\\a:=quadrance(B,C); b:=quadrance(A,C); c:=quadrance(A,B);


    Syntax error in expression, or unfinished expression!
    Error in:
    \a:=quadrance(B,C); b:=quadrance(A,C); c:=quadrance(A,B); ...
    ^

Jari-jarinya memang 1.


\>periradius(a,b,c)


    Wrong argument!
    
    Cannot combine a symbolic expression here.
    Did you want to create a symbolic expression?
    Then start with &amp;.
    
    This function can only use real or complex values!
    Try "trace errors" to inspect local variables after errors.
    periradius:
        useglobal; return -a*b*c/(c^2-2*b*c+a*(-2*c-2*b)+b^2+a^2) 
    Error in:
    periradius(a,b,c) ...
                     ^

Faktanya adalah, sebaran CBA hanya bergantung pada b dan c. Ini adalah
teorema sudut tali busur.


\>$spread(b,a,c)\*rabc | ratsimp


Faktanya sebarannya adalah b/(4r), dan kita melihat bahwa sudut tali
busur dari tali busur b adalah setengah dari sudut pusatnya.


\>$doublespread(b/(4\*r))-spread(b,r,r) | ratsimp


# Contoh 6: Jarak Minimal pada Bidang

## Catatan pendahuluan

Fungsi yang memetakan suatu titik M pada bidang ke jarak AM antara
titik tetap A dan M memiliki garis-garis ketinggian (level lines) yang
cukup sederhana: yaitu lingkaran-lingkaran yang berpusat di A.


\>&remvalue();

\>A=[-1,-1];

\>function d1(x,y):=sqrt((x-A[1])^2+(y-A[2])^2)

\>fcontour("d1",xmin=-2,xmax=0,ymin=-2,ymax=0,hue=1, ...  
\>   title="If you see ellipses, please set your window square"):


dan grafiknya juga cukup sederhana: bagian atas dari sebuah kerucut:


\>plot3d("d1",xmin=-2,xmax=0,ymin=-2,ymax=0):


Tentu saja nilai minimum 0 tercapai di titik A.


## Dua titik

Sekarang kita tinjau fungsi MA+MB dengan A dan B adalah dua titik
(tetap). Merupakan sebuah "fakta yang sudah dikenal luas" bahwa
kurva-kurva ketinggiannya adalah elips, dengan titik-titik fokusnya
adalah A dan B; kecuali untuk nilai minimum AB yang bernilai konstan
pada ruas garis [AB]:


\>B=[1,-1];

\>function d2(x,y):=d1(x,y)+sqrt((x-B[1])^2+(y-B[2])^2)

\>fcontour("d2",xmin=-2,xmax=2,ymin=-3,ymax=1,hue=1):


Grafiknya lebih menarik:


\>plot3d("d2",xmin=-2,xmax=2,ymin=-3,ymax=1):


Pembatasannya pada garis (AB) jauh lebih terkenal:


\>plot2d("abs(x+1)+abs(x-1)",xmin=-3,xmax=3):


## Tiga titik

Sekarang situasinya menjadi tidak begitu sederhana: Sedikit kurang
dikenal bahwa MA+MB+MC mencapai nilai minimumnya pada satu titik di
bidang, namun untuk menentukannya tidaklah sesederhana itu:


1) Jika salah satu sudut dari segitiga ABC lebih besar dari 120°
(katakanlah di A), maka nilai minimumnya tercapai tepat di titik
tersebut (yaitu AB+AC).


Contoh:


\>C=[-4,1];

\>function d3(x,y):=d2(x,y)+sqrt((x-C[1])^2+(y-C[2])^2)

\>plot3d("d3",xmin=-5,xmax=3,ymin=-4,ymax=4);

\>insimg;

\>fcontour("d3",xmin=-4,xmax=1,ymin=-2,ymax=2,hue=1,title="The minimum is on A");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


2) Namun jika semua sudut pada segitiga ABC kurang dari 120°, nilai
minimumnya berada pada suatu titik F di bagian dalam segitiga, yang
merupakan satu-satunya titik yang memandang sisi-sisi ABC dengan sudut
yang sama (yaitu masing-masing 120°):


\>C=[-0.5,1];

\>plot3d("d3",xmin=-2,xmax=2,ymin=-2,ymax=2):

\>fcontour("d3",xmin=-2,xmax=2,ymin=-2,ymax=2,hue=1,title="The Fermat point");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


Merupakan kegiatan yang menarik untuk merealisasikan gambar di atas
menggunakan perangkat lunak geometri; misalnya, saya mengetahui sebuah
perangkat lunak yang ditulis dalam Java yang memiliki instruksi "garis
kontur" (contour lines)...


Semua hal di atas telah ditemukan oleh seorang hakim asal Prancis
bernama Pierre de Fermat; ia menulis surat-surat kepada para pemerhati
matematika amatir (dilettant) lainnya seperti pendeta Marin Mersenne
dan Blaise Pascal yang bekerja di bidang pajak penghasilan. Oleh
karena itu, titik unik F sedemikian rupa sehingga FA+FB+FC bernilai
minimal disebut sebagai titik Fermat dari segitiga tersebut. Namun
tampaknya beberapa tahun sebelumnya, ilmuwan Italia Torricelli telah
menemukan titik ini lebih dulu sebelum Fermat! Bagaimanapun juga,
tradisinya adalah menotasikan titik ini sebagai F...


## Empat titik

Langkah berikutnya adalah menambahkan titik ke-4 yaitu D dan mencoba
meminimalkan MA+MB+MC+MD; katakanlah Anda adalah seorang operator TV
kabel dan ingin mencari di ladang mana Anda harus meletakkan antena
Anda sehingga Anda dapat menyalurkan siaran ke empat desa dengan
menggunakan panjang kabel sesedikit mungkin!


\>D=[1,1];

\>function d4(x,y):=d3(x,y)+sqrt((x-D[1])^2+(y-D[2])^2)

\>plot3d("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5):

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],points=1,add=1,color=12);

\>insimg;


Nilai minimumnya tetap ada dan tidak tercapai pada satu pun titik
sudut A, B, C, maupun D:


\>function f(x):=d4(x[1],x[2])

\>neldermin("f",[0.2,0.2])


    [0.142858,  0.142857]

Tampaknya dalam kasus ini, koordinat dari titik optimal tersebut
merupakan bilangan rasional atau mendekati rasional...


Sekarang ABCD adalah sebuah persegi, kita mengharapkan bahwa titik
optimalnya adalah titik pusat dari ABCD:


\>C=[-1,1];

\>plot3d("d4",xmin=-1,xmax=1,ymin=-1,ymax=1):

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],add=1,color=12,points=1);

\>insimg;


# Contoh 7: Bola Dandelin dengan Povray

Anda dapat menjalankan demonstrasi ini, jika Anda telah menginstal
Povray, dan pvengine.exe berada di dalam jalur program (program path).


Pertama-tama kita hitung jari-jari bola tersebut.


Jika Anda melihat gambar di bawah ini, Anda akan melihat bahwa kita
membutuhkan dua buah lingkaran yang menyinggung dua garis yang
membentuk kerucut, dan satu garis yang membentuk bidang yang memotong
kerucut.


Kita menggunakan berkas geometry.e dari Euler untuk hal ini.


\>load geometry;


Pertama, dua garis yang membentuk kerucut.


\>g1 &= lineThrough([0,0],[1,a])


    
                                 [- a, 1, 0]
    

\>g2 &= lineThrough([0,0],[-1,a])


    
                                [- a, - 1, 0]
    

Kemudian garis ketiga.


\>g &= lineThrough([-1,0],[1,1])


    
                                 [- 1, 2, 1]
    

Kita memplot semuanya sejauh ini.


\>setPlotRange(-1,1,0,2);

\>color(black); plotLine(g(),"")

\>a:=2; color(blue); plotLine(g1(),""), plotLine(g2(),""):


Sekarang kita mengambil sebuah titik sembarang pada sumbu-y.


\>P &= [0,u]


    
                                    [0, u]
    

Hitung jarak ke g1.


\>d1 &= distance(P,projectToLine(P,g1)); $d1


Hitung jarak ke g.


\>d &= distance(P,projectToLine(P,g)); $d


Dan temukan titik pusat dari kedua lingkaran tersebut, di mana
jarak-jaraknya sama.


\>sol &= solve(d1^2=d^2,u); $sol


Terdapat dua solusi.


Kita mengevaluasi solusi simbolik tersebut, serta menemukan kedua
titik pusat dan kedua jaraknya.


\>u := sol()


    [0.333333,  1]

\>dd := d()


    [0.149071,  0.447214]

Plot lingkaran ke dalam gambar.


\>color(red);

\>plotCircle(circleWithCenter([0,u[1]],dd[1]),"");

\>plotCircle(circleWithCenter([0,u[2]],dd[2]),"");

\>insimg;


## Plot dengan Povray

Selanjutnya kita memplot semuanya menggunakan Povray. Perhatikan bahwa
Anda dapat mengubah perintah apa pun dalam urutan perintah Povray
berikut, dan menjalankan ulang semua perintah dengan Shift-Return.


Pertama-tama kita memuat fungsi-fungsi povray.


\>load povray;

\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

Kita mengatur adegan (scene) dengan sesuai.


\>povstart(zoom=11,center=[0,0,0.5],height=10°,angle=140°);


Selanjutnya kita menuliskan kedua bola tersebut ke dalam berkas
Povray.


\>writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));

\>writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));


Dan kerucutnya, transparan.


\>writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));


Kita membuat sebuah bidang yang dibatasi pada kerucut.


\>gp=g();

\>pc=povcone([0,0,0],0,[0,0,a],1,"");

\>vp=[gp[1],0,gp[2]]; dp=gp[3];

\>writeln(povplane(vp,dp,povlook(blue,0.5),pc));


Sekarang kita membuat dua titik pada lingkaran, tempat bola-bola
tersebut menyinggung kerucut.


\>function turnz(v) := return [-v[2],v[1],v[3]]

\>P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);

\>writeln(povpoint(P1,povlook(yellow)));

\>P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);

\>writeln(povpoint(P2,povlook(yellow)));


Kemudian kita membuat dua titik tempat bola-bola tersebut menyinggung
bidang. Titik-titik ini adalah fokus dari elips tersebut.


\>P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];

\>writeln(povpoint(P3,povlook(yellow)));

\>P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];

\>writeln(povpoint(P4,povlook(yellow)));


Selanjutnya kita menghitung perpotongan P1P2 dengan bidang tersebut.


\>t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)\*(P2-P1);

\>writeln(povpoint(P5,povlook(yellow)));


Kita menghubungkan titik-titik tersebut dengan segmen garis.


\>writeln(povsegment(P1,P2,povlook(yellow)));

\>writeln(povsegment(P5,P3,povlook(yellow)));

\>writeln(povsegment(P5,P4,povlook(yellow)));


Sekarang kita membuat pita abu-abu, tempat bola-bola tersebut
menyinggung kerucut.


\>pcw=povcone([0,0,0],0,[0,0,a],1.01);

\>pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc1],povlook(gray)));

\>pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc2],povlook(gray)));


Mulai jalankan program Povray.


\>povend();


    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

To get an Anaglyph of this we need to put everything into a scene
function. This function will be used twice later.


\>function scene () ...


    global a,u,dd,g,g1,defaultpointsize;
    writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));
    writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));
    writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));
    gp=g();
    pc=povcone([0,0,0],0,[0,0,a],1,"");
    vp=[gp[1],0,gp[2]]; dp=gp[3];
    writeln(povplane(vp,dp,povlook(blue,0.5),pc));
    P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);
    writeln(povpoint(P1,povlook(yellow)));
    P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);
    writeln(povpoint(P2,povlook(yellow)));
    P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];
    writeln(povpoint(P3,povlook(yellow)));
    P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];
    writeln(povpoint(P4,povlook(yellow)));
    t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)*(P2-P1);
    writeln(povpoint(P5,povlook(yellow)));
    writeln(povsegment(P1,P2,povlook(yellow)));
    writeln(povsegment(P5,P3,povlook(yellow)));
    writeln(povsegment(P5,P4,povlook(yellow)));
    pcw=povcone([0,0,0],0,[0,0,a],1.01);
    pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);
    writeln(povintersection([pcw,pc1],povlook(gray)));
    pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);
    writeln(povintersection([pcw,pc2],povlook(gray)));
    endfunction
</pre>
kamu membutuhkan kacamata merah/sian (red/cyan) untuk menikmati efek
berikut ini.


\>povanaglyph("scene",zoom=11,center=[0,0,0.5],height=10°,angle=140°);


    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povanaglyph:
        povray(currentfile,w,h,aspect,exit); 

# Contoh 8: Geometri Bumi

Dalam buku catatan (notebook) ini, kita ingin melakukan beberapa
perhitungan bola (sferis). Fungsi-fungsinya terdapat dalam berkas
"spherical.e" di folder contoh (examples). Kita perlu memuat berkas
tersebut terlebih dahulu.


\>load "spherical.e";


Untuk memasukkan posisi geografis, kita menggunakan vektor dengan dua
koordinat dalam radian (utara dan timur, nilai negatif untuk selatan
dan barat). Berikut adalah koordinat untuk Kampus FMIPA UNY.


\>FMIPA=[rad(-7,-46.467),rad(110,23.05)]


    [-0.13569,  1.92657]

Anda dapat mencetak posisi ini menggunakan sposprint (spherical
position print / cetak posisi sferis).


\>sposprint(FMIPA) // posisi garis lintang dan garis bujur FMIPA UNY


    S 7°46.467' E 110°23.050'

Mari kita tambahkan dua kota lagi, yaitu Solo dan Semarang.


\>Solo=[rad(-7,-34.333),rad(110,49.683)]; Semarang=[rad(-6,-59.05),rad(110,24.533)];

\>sposprint(Solo), sposprint(Semarang),


    S 7°34.333' E 110°49.683'
    S 6°59.050' E 110°24.533'

Pertama, kita menghitung vektor dari satu titik ke titik lainnya pada
sebuah bola ideal. Vektor ini berbentuk [arah (heading), jarak
(distance)] dalam radian. Untuk menghitung jarak di bumi, kita
mengalikannya dengan jari-jari bumi pada garis lintang 7°.


\>br=svector(FMIPA,Solo); degprint(br[1]), br[2]\*rearth(7°)-\>km // perkiraan jarak FMIPA-Solo


    65°20'26.60''
    53.8945384608

Ini adalah pendekatan yang baik. Rutin-rutin berikut menggunakan
pendekatan yang bahkan lebih baik lagi. Pada jarak yang sependek itu,
hasilnya hampir sama.


\>esdist(FMIPA,Semarang)-\>" km" // perkiraan jarak FMIPA-Semarang


    Commands must be separated by semicolon or comma!
    Found:  // perkiraan jarak FMIPA-Semarang (character 32)
    You can disable this in the Options menu.
    Error in:
    esdist(FMIPA,Semarang)-&gt;" km" // perkiraan jarak FMIPA-Semaran ...
                                 ^

Terdapat sebuah fungsi untuk arah (heading) yang memperhitungkan
bentuk elips dari bumi. Sekali lagi, kita mencetaknya dengan cara yang
lebih canggih.


\>sdegprint(esdir(FMIPA,Solo))


         65.34°

Jumlah sudut segitiga melebihi 180° pada permukaan bola.


\>asum=sangle(Solo,FMIPA,Semarang)+sangle(FMIPA,Solo,Semarang)+sangle(FMIPA,Semarang,Solo); degprint(asum)


    180°0'10.77''

Hal ini dapat digunakan untuk menghitung luas segitiga. Catatan: Untuk
segitiga yang kecil, cara ini tidak akurat karena galat (kesalahan)
pengurangan pada asum-pi.


\>(asum-pi)\*rearth(48°)^2-\>" km^2" // perkiraan luas segitiga FMIPA-Solo-Semarang


    Commands must be separated by semicolon or comma!
    Found:  // perkiraan luas segitiga FMIPA-Solo-Semarang (character 32)
    You can disable this in the Options menu.
    Error in:
    (asum-pi)*rearth(48°)^2-&gt;" km^2" // perkiraan luas segitiga FM ...
                                    ^

Terdapat sebuah fungsi untuk hal ini, yang menggunakan rata-rata garis
lintang dari segitiga tersebut untuk menghitung jari-jari bumi, serta
mengatasi galat (kesalahan) pembulatan untuk segitiga yang sangat
kecil.


\>esarea(Solo,FMIPA,Semarang)-\>" km^2", //perkiraan yang sama dengan fungsi esarea()


    2123.64310526 km^2

Kita juga dapat menambahkan vektor ke posisi. Sebuah vektor berisi
arah (*heading*) dan jarak (*distance*), keduanya dalam radian. Untuk
mendapatkan sebuah vektor, kita menggunakan `svector`. Untuk
menambahkan vektor ke sebuah posisi, kita menggunakan `saddvector`.


\>v=svector(FMIPA,Solo); sposprint(saddvector(FMIPA,v)), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

TFungsi-fungsi ini mengasumsikan sebuah bola ideal. Begitu pula halnya
pada bumi.


\>sposprint(esadd(FMIPA,esdir(FMIPA,Solo),esdist(FMIPA,Solo))), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

Let us turn to a larger example, Tugu Jogja dan Monas Jakarta
(menggunakan Google Earth untuk mencari koordinatnya).


\>Tugu=[-7.7833°,110.3661°]; Monas=[-6.175°,106.811944°];

\>sposprint(Tugu), sposprint(Monas)


    S 7°46.998' E 110°21.966'
    S 6°10.500' E 106°48.717'

Menurut Google Earth, jaraknya adalah 429,66 km. Kita mendapatkan
pendekatan yang baik.


\>esdist(Tugu,Monas)-\>" km" // perkiraan jarak Tugu Jogja - Monas Jakarta


    Commands must be separated by semicolon or comma!
    Found:  // perkiraan jarak Tugu Jogja - Monas Jakarta (character 32)
    You can disable this in the Options menu.
    Error in:
    esdist(Tugu,Monas)-&gt;" km" // perkiraan jarak Tugu Jogja - Mona ...
                             ^

Arahnya (heading) sama dengan yang dihitung di Google Earth.


\>degprint(esdir(Tugu,Monas))


    294°17'2.85''

Namun, kita tidak lagi mendapatkan posisi target yang tepat jika kita
menambahkan arah (heading) dan jarak (distance) ke posisi awal. Hal
ini terjadi karena kita tidak menghitung fungsi inversnya secara
eksak, melainkan mengambil pendekatan jari-jari bumi di sepanjang
lintasan tersebut.


\>sposprint(esadd(Tugu,esdir(Tugu,Monas),esdist(Tugu,Monas)))


    S 6°10.500' E 106°48.717'

Namun, kesalahannya tidaklah besar.


\>sposprint(Monas),


    S 6°10.500' E 106°48.717'

Tentu saja, kita tidak bisa berlayar dengan arah (heading) yang sama
dari satu tujuan ke tujuan lainnya jika ingin mengambil jalur
terpendek. Bayangkan Anda terbang ke arah timur laut (NE) mulai dari
titik mana pun di bumi. Maka Anda akan bergerak spiral menuju kutub
utara. Lingkaran besar (great circles) tidak mengikuti arah yang
konstan!


Perhitungan berikut menunjukkan bahwa kita akan meleset jauh dari
tujuan yang benar jika menggunakan arah (heading) yang sama selama
perjalanan kita.


\>dist=esdist(Tugu,Monas); hd=esdir(Tugu,Monas);


Sekarang kita menambahkan 10 kali sepersepuluh dari jarak tersebut,
dengan menggunakan arah (heading) ke Monas yang kita peroleh di Tugu.


\>p=Tugu; loop 1 to 10; p=esadd(p,hd,dist/10); end;


Hasilnya sangat meleset.


\>sposprint(p), skmprint(esdist(p,Monas))


    S 6°11.250' E 106°48.372'
         1.529km

Sebagai contoh lain, mari kita ambil dua titik di bumi yang berada
pada garis lintang yang sama.


\>P1=[30°,10°]; P2=[30°,50°];


Jalur terpendek dari P1 ke P2 bukanlah lingkaran lintang 30°,
melainkan jalur yang lebih pendek yang dimulai 10° lebih ke utara di
P1.


\>sdegprint(esdir(P1,P2))


         79.69°

Namun, jika kita mengikuti pembacaan kompas ini, kita akan bergerak
spiral menuju kutub utara! Jadi kita harus menyesuaikan arah (heading)
kita di sepanjang perjalanan. Untuk keperluan kasar, kita
menyesuaikannya setiap 1/10 dari total jarak.


\>p=P1;  dist=esdist(P1,P2); ...  
\>     loop 1 to 10; dir=esdir(p,P2); sdegprint(dir), p=esadd(p,dir,dist/10); end;


         79.69°
         81.67°
         83.71°
         85.78°
         87.89°
         90.00°
         92.12°
         94.22°
         96.29°
         98.33°

Jaraknya tidak tepat, karena kita akan menambahkan sedikit kesalahan
(error) jika mengikuti arah (heading) yang sama terlalu lama.


\>skmprint(esdist(p,P2))


         0.203km

Kita mendapatkan pendekatan yang baik jika kita menyesuaikan arah
(heading) kita setelah setiap 1/100 dari total jarak dari Tugu ke
Monas.


\>p=Tugu; dist=esdist(Tugu,Monas); ...  
\>     loop 1 to 100; p=esadd(p,esdir(p,Monas),dist/100); end;

\>skmprint(esdist(p,Monas))


         0.000km

Untuk keperluan navigasi, kita bisa mendapatkan rangkaian posisi GPS
di sepanjang lingkaran besar menuju Monas dengan fungsi navigate.


\>load spherical; v=navigate(Tugu,Monas,10); ...  
\>     loop 1 to rows(v); sposprint(v[#]), end;


    S 7°46.998' E 110°21.966'
    S 7°37.422' E 110°0.573'
    S 7°27.829' E 109°39.196'
    S 7°18.219' E 109°17.834'
    S 7°8.592' E 108°56.488'
    S 6°58.948' E 108°35.157'
    S 6°49.289' E 108°13.841'
    S 6°39.614' E 107°52.539'
    S 6°29.924' E 107°31.251'
    S 6°20.219' E 107°9.977'
    S 6°10.500' E 106°48.717'

Kita menulis sebuah fungsi yang memplot bumi, kedua posisi tersebut,
dan posisi-posisi di antaranya.


\>function testplot ...


    useglobal;
    plotearth;
    plotpos(Tugu,"Tugu Jogja"); plotpos(Monas,"Tugu Monas");
    plotposline(v);
    endfunction
</pre>
sekarang plot semuanya.


\>plot3d("testplot",angle=25, height=6,\>own,\>user,zoom=4):


Atau gunakan plot3d untuk mendapatkan tampilan anaglif (anaglyph view)
darinya. Ini terlihat sangat bagus dengan kacamata merah/sian
(red/cyan glasses).


\>plot3d("testplot",angle=25,height=6,distance=5,own=1,anaglyph=1,zoom=4):


\>load geometry;

\>function regpolygon (O, n, r) ...  
\>  
<pre class="udf">      if mod(n,2)==1 then phi0 = 90°; else phi0 = 0°; endif;
      step = 360°/n;
      pts = zeros(n,2);
      for k = 0 to n-1;
        ang = phi0 + k*step;
        pts[k+1] = O + r*[cos(ang), sin(ang)];
      end;
      return pts;
    endfunction
</pre>
\>function plotRegPolygon (O, n, r, label="") ...


      pts = regpolygon(O, n, r);
      setPlotRange(O[1]-1.3*r, O[1]+1.3*r, O[2]-1.3*r, O[2]+1.3*r);
      aspect(1);
      plotCircle(circleWithCenter(O, r), color=lightgray);
      plotPoint(O, "O");
      for k = 1 to n;
        plotPoint(pts[k], label+""+k);
        if k < n then plotSegment(pts[k], pts[k+1]); else plotSegment(pts[n], pts[1]); endif;
      end;
    endfunction
</pre>
Contoh 1: Segi-5 beraturan (n ganjil, titik sudut di atas)


\>plotRegPolygon([0,0], 5, 3, "V"):


Contoh 2: Segi-6 beraturan (n genap, titik sudut di kiri-kanan)


\>plotRegPolygon([0,0], 6, 3, "W"):

\>load geometry;

\>function regpolygon (O, n, r) ...  
\>  
<pre class="udf">      if mod(n,2)==1 then phi0 = 90°; else phi0 = 0°; endif;
      step = 360°/n;
      pts = zeros(n,2);
      for k = 0 to n-1;
        ang = phi0 + k*step;
        pts[k+1] = O + r*[cos(ang), sin(ang)];
      end;
      return pts;
    endfunction
</pre>
\>function plotRegPolygon (O, n, r, label="") ...


      pts = regpolygon(O, n, r);
      setPlotRange(O[1]-1.3*r, O[1]+1.3*r, O[2]-1.3*r, O[2]+1.3*r);
      aspect(1);
      plotCircle(circleWithCenter(O, r), color=lightgray);
      plotPoint(O, "O");
      for k = 1 to n;
        plotPoint(pts[k], label+""+k);
        if k < n then plotSegment(pts[k], pts[k+1]); else plotSegment(pts[n], pts[1]); endif;
      end;
    endfunction
</pre>
Contoh 1: Segi-5 beraturan (n ganjil, titik sudut di atas)


\>plotRegPolygon([0,0], 5, 3, "V"):


    Argument color not in parameter list of function plotCircle.
    
    Parameters:
    c, name, v, d
    
    Try "trace errors" to inspect local variables after errors.
    plotRegPolygon:
        plotCircle(circleWithCenter(O, r), color=lightgray);

Contoh 2: Segi-6 beraturan (n genap, titik sudut di kiri-kanan)


\>plotRegPolygon([0,0], 6, 3, "W"):


    Argument color not in parameter list of function plotCircle.
    
    Parameters:
    c, name, v, d
    
    Try "trace errors" to inspect local variables after errors.
    plotRegPolygon:
        plotCircle(circleWithCenter(O, r), color=lightgray);

# Latihan

1. Gambarlah segi-n beraturan jika diketahui titik pusat O, n, dan
jarak titik pusat ke titik-titik sudut segi-n tersebut (jari-jari
lingkaran luar segi-n), r.


Petunjuk:


* 
Besar sudut pusat yang menghadap masing-masing sisi segi-n adalah
* (360/n).

* 
Titik-titik sudut segi-n merupakan perpotongan lingkaran luar segi-n
* dan garis-garis yang melalui pusat dan saling membentuk sudut sebesar
* kelipatan (360/n).

* 
Untuk n ganjil, pilih salah satu titik sudut adalah di atas.

* 
Untuk n genap, pilih 2 titik di kanan dan kiri lurus dengan titik
* pusat.

* 
Anda dapat menggambar segi-3, 4, 5, 6, 7, dst beraturan.


2. Gambarlah suatu parabola yang melalui 3 titik yang diketahui.


Petunjuk:


- Misalkan persamaan parabolanya y= ax^2+bx+c.


- Substitusikan koordinat titik-titik yang diketahui ke persamaan
tersebut.


- Selesaikan SPL yang terbentuk untuk mendapatkan nilai-nilai a, b, c.


3. Gambarlah suatu segi-4 yang diketahui keempat titik sudutnya,
misalnya A, B, C, D.


   - Tentukan apakah segi-4 tersebut merupakan segi-4 garis singgung
(sisinya-sisintya merupakan garis singgung lingkaran yang sama yakni
lingkaran dalam segi-4 tersebut).


   - Suatu segi-4 merupakan segi-4 garis singgung apabila keempat
garis bagi sudutnya bertemu di satu titik.


   - Jika segi-4 tersebut merupakan segi-4 garis singgung, gambar
lingkaran dalamnya.


   - Tunjukkan bahwa syarat suatu segi-4 merupakan segi-4 garis
singgung apabila hasil kali panjang sisi-sisi yang berhadapan sama.


4. Gambarlah suatu ellips jika diketahui kedua titik fokusnya,
misalnya P dan Q. Ingat ellips dengan fokus P dan Q adalah tempat
kedudukan titik-titik yang jumlah jarak ke P dan ke Q selalu sama
(konstan).


5. Gambarlah suatu hiperbola jika diketahui kedua titik fokusnya,
misalnya P dan Q. Ingat ellips dengan fokus P dan Q adalah tempat
kedudukan titik-titik yang selisih jarak ke P dan ke Q selalu sama
(konstan).


\>load geometry;

\>x1=-1; y1=2; x2=1; y2=0; x3=3; y3=6;

\>eq1 &= a\*(x1)^2 + b\*(x1) + c = y1;

\>eq2 &= a\*(x2)^2 + b\*(x2) + c = y2;

\>eq3 &= a\*(x3)^2 + b\*(x3) + c = y3;

\>sol &= solve([eq1, eq2, eq3], [a, b, c]); $sol

\>a\_val = rhs(sol[1][1])(); b\_val = rhs(sol[1][2])(); c\_val = rhs(sol[1][3])();


    Variable a not found!
    Error in:
    a_val = rhs(sol[1][1])(); b_val = rhs(sol[1][2])(); c_val = rh ...
          ^

\>function f(x) := a\_val\*x^2 + b\_val\*x + c\_val;

\>setPlotRange(-3, 5, -2, 10);

\>plot2d("f", -3, 5);


    Variable val not found!
    Use global or local variables defined in function f.
    f:
        useglobal; return a_val*x^2 + b_val*x + c_val; 
     %ploteval:
        y0=f$(x[1],args());
    adaptiveevalone:
        s=%ploteval(g$,t;args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n,auto;args());

\>plotPoint([x1,y1], "P1"); plotPoint([x2,y2], "P2"); plotPoint([x3,y3], "P3"):


\>load geometry;


Uji pada layang-layang / segi-4 simetris terhadap sumbu-x yang memiliki lingkaran dalam


\>A=[4,0]; B=[0,3]; C=[-4,0]; D=[0,-3];

\>setPlotRange(-5, 5, -4, 4); aspect(1);

\>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); plotPoint(D,"D");

\>plotSegment(A,B); plotSegment(B,C); plotSegment(C,D); plotSegment(D,A);


Garis bagi sudut di A (&lt;DAB) dan di C (&lt;BCD)


\>bisA = angleBisector(D,A,B);

\>bisC = angleBisector(D,C,B);

\>I = lineIntersection(bisA, bisC);


    Determinant zero!
    Try "trace errors" to inspect local variables after errors.
    lineIntersection:
        return ([g[1],g[2];h[1],h[2]]\[g[3];h[3]])';
    Error in:
    I = lineIntersection(bisA, bisC); ...
                                    ^

\>plotPoint(I, "I");


    Function plotPoint needs a real for p
    Error in:
    plotPoint(I, "I"); ...
                     ^

\>color(3); plotLine(bisA); plotLine(bisC); color(1);


Jarak I ke sisi AB dan AD (jika sama, I adalah pusat lingkaran dalam)


\>r\_in = distance(I, projectToLine(I, lineThrough(A,B)));


    Variable in not found!
    Error in:
    r_in = distance(I, projectToLine(I, lineThrough(A,B))); ...
         ^

\>r\_in2 = distance(I, projectToLine(I, lineThrough(A,D)));


    Variable in2 not found!
    Error in:
    r_in2 = distance(I, projectToLine(I, lineThrough(A,D))); ...
          ^

\>r\_in3 = distance(I, projectToLine(I, lineThrough(B,C)));


    Variable in3 not found!
    Error in:
    r_in3 = distance(I, projectToLine(I, lineThrough(B,C))); ...
          ^

\>r\_in4 = distance(I, projectToLine(I, lineThrough(C,D)));


    Variable in4 not found!
    Error in:
    r_in4 = distance(I, projectToLine(I, lineThrough(C,D))); ...
          ^

\>r\_in, r\_in2, r\_in3, r\_in4


    Variable in not found!
    Error in:
    r_in, r_in2, r_in3, r_in4 ...
        ^

\>plotCircle(circleWithCenter(I, r\_in)):


    Variable in not found!
    Error in:
    plotCircle(circleWithCenter(I, r_in)): ...
                                       ^

Bandingkan hasil kali sisi berhadapan dan jumlah sisi berhadapan


\>AB=distance(A,B); BC=distance(B,C); CD=distance(C,D); DA=distance(D,A);

\>hasil\_kali\_1 = AB\*CD, hasil\_kali\_2 = BC\*DA


    Variable hasil not found!
    Error in:
    hasil_kali_1 = AB*CD, hasil_kali_2 = BC*DA ...
                ^

\>jumlah\_1 = AB+CD, jumlah\_2 = BC+DA


    Variable jumlah not found!
    Error in:
    jumlah_1 = AB+CD, jumlah_2 = BC+DA ...
             ^

\>load geometry;

\>P = [-3, 0]; Q = [3, 0]; // kedua titik fokus

\>konstanta = 10; // jumlah jarak MP + MQ = 2a = 10 -\> a = 5

\>setPlotRange(-6, 6, -5, 5); aspect(1);

\>plotPoint(P, "P"); plotPoint(Q, "Q");


Persamaan implisit tempat kedudukan: sqrt((x-Px)^2+(y-Py)^2) + sqrt((x-Qx)^2+(y-Qy)^2) - konstanta = 0


\>eq\_ellips &= sqrt((x - (-3))^2 + y^2) + sqrt((x - 3)^2 + y^2) - 10;


    Variable eq not found!
    Error in:
    eq_ellips &amp;= sqrt((x - (-3))^2 + y^2) + sqrt((x - 3)^2 + y^2)  ...
              ^

\>plot2d(eq\_ellips, level=0, add=1, contourcolor=blue):


    Variable eq not found!
    Error in:
    plot2d(eq_ellips, level=0, add=1, contourcolor=blue): ...
                    ^

Verifikasi pada satu titik M pada kurva bahwa MP + MQ = 10


\>a\_el = 5; c\_el = 3; b\_el = sqrt(a\_el^2 - c\_el^2);


    Variable a not found!
    Error in:
    a_el = 5; c_el = 3; b_el = sqrt(a_el^2 - c_el^2); ...
         ^

\>M = [0, b\_el]; plotPoint(M, "M");


    Variable b not found!
    Error in:
    M = [0, b_el]; plotPoint(M, "M"); ...
                ^

\>plotSegment(P, M); plotSegment(Q, M);


    Variable or function M not found.
    Error in:
    plotSegment(P, M); plotSegment(Q, M); ...
                    ^

\>distance(M, P) + distance(M, Q)


    Variable or function M not found.
    Error in:
    distance(M, P) + distance(M, Q) ...
              ^

\>load geometry;

\>P = [-4, 0]; Q = [4, 0]; // kedua titik fokus (c = 4)

\>selisih = 6; // |MP - MQ| = 2a = 6 -\> a = 3

\>setPlotRange(-7, 7, -6, 6); aspect(1);

\>plotPoint(P, "P"); plotPoint(Q, "Q");


Persamaan implisit: |sqrt((x+4)^2+y^2) - sqrt((x-4)^2+y^2)| - 6 = 0


\>eq\_hip &= abs(sqrt((x - (-4))^2 + y^2) - sqrt((x - 4)^2 + y^2)) - 6;


    Variable eq not found!
    Error in:
    eq_hip &amp;= abs(sqrt((x - (-4))^2 + y^2) - sqrt((x - 4)^2 + y^2) ...
           ^

\>plot2d(eq\_hip, level=0, add=1, contourcolor=red):


    Variable eq not found!
    Error in:
    plot2d(eq_hip, level=0, add=1, contourcolor=red): ...
                 ^

Verifikasi pada titik puncak kanan M = [3, 0]


\>M = [3, 0]; plotPoint(M, "M");

\>abs(distance(M, P) - distance(M, Q))


    6

\>load geometry;

\>x1=-1; y1=2; x2=1; y2=0; x3=3; y3=6;

\>eq1 &= a\*x1^2 + b\*x1 + c = y1;

\>eq2 &= a\*x2^2 + b\*x2 + c = y2;

\>eq3 &= a\*x3^2 + b\*x3 + c = y3;

\>sol &= solve([eq1, eq2, eq3], [a, b, c]); $sol

\>aval = rhs(sol[1][1])(); bval = rhs(sol[1][2])(); cval = rhs(sol[1][3])();


    Function rhs not found.
    Try list ... to find functions!
    Error in:
    aval = rhs(sol[1][1])(); bval = rhs(sol[1][2])(); cval = rhs(s ...
                         ^

\>aval, bval, cval


    Variable aval not found!
    Error in:
    aval, bval, cval ...
        ^

\>function f(x) := aval\*x^2 + bval\*x + cval;

\>setPlotRange(-3, 5, -2, 10);

\>plot2d("f", -3, 5);


    Variable aval not found!
    Use global or local variables defined in function f.
    f:
        useglobal; return aval*x^2 + bval*x + cval; 
     %ploteval:
        y0=f$(x[1],args());
    adaptiveevalone:
        s=%ploteval(g$,t;args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n,auto;args());

\>plotPoint([x1,y1], "P1"); plotPoint([x2,y2], "P2"); plotPoint([x3,y3], "P3"):

\>load geometry;

\>x1=-1; y1=2; x2=1; y2=0; x3=3; y3=6;

\>eq1 &= a\*x1^2 + b\*x1 + c = y1;

\>eq2 &= a\*x2^2 + b\*x2 + c = y2;

\>eq3 &= a\*x3^2 + b\*x3 + c = y3;

\>sol &= solve([eq1, eq2, eq3], [a, b, c]); $sol

\>aval = rhs(sol[1][1])(); bval = rhs(sol[1][2])(); cval = rhs(sol[1][3])();


    Function rhs not found.
    Try list ... to find functions!
    Error in:
    aval = rhs(sol[1][1])(); bval = rhs(sol[1][2])(); cval = rhs(s ...
                         ^

\>aval, bval, cval


    Variable aval not found!
    Error in:
    aval, bval, cval ...
        ^

\>function f(x) := aval\*x^2 + bval\*x + cval;

\>setPlotRange(-3, 5, -2, 10);

\>plot2d("f", -3, 5);


    Variable aval not found!
    Use global or local variables defined in function f.
    f:
        useglobal; return aval*x^2 + bval*x + cval; 
     %ploteval:
        y0=f$(x[1],args());
    adaptiveevalone:
        s=%ploteval(g$,t;args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n,auto;args());

\>plotPoint([x1,y1], "P1"); plotPoint([x2,y2], "P2"); plotPoint([x3,y3], "P3"):

\>load geometry;

\>A=[4,0]; B=[0,3]; C=[-4,0]; D=[0,-3];

\>setPlotRange(-5, 5, -4, 4); aspect(1);

\>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); plotPoint(D,"D");

\>plotSegment(A,B); plotSegment(B,C); plotSegment(C,D); plotSegment(D,A);


Garis bagi sudut di A (antara AB dan AD) dan di C (antara CB dan CD)


\>bisA = angleBisector(B,A,D);

\>bisC = angleBisector(B,C,D);

\>color(3); plotLine(bisA); plotLine(bisC); color(1);


Titik pusat lingkaran dalam I (pada belah ketupat simetris ini berada di [0,0])


\>I = [0,0];

\>plotPoint(I, "I");


Jarak I ke keempat sisi (AB, BC, CD, DA)


\>rin1 = distance(I, projectToLine(I, lineThrough(A,B)));

\>rin2 = distance(I, projectToLine(I, lineThrough(B,C)));

\>rin3 = distance(I, projectToLine(I, lineThrough(C,D)));

\>rin4 = distance(I, projectToLine(I, lineThrough(D,A)));

\>rin1, rin2, rin3, rin4


    2.4
    2.4
    2.4
    2.4

\>plotCircle(circleWithCenter(I, rin1)):


Panjang sisi, hasil kali sisi berhadapan, dan jumlah sisi berhadapan


\>AB=distance(A,B); BC=distance(B,C); CD=distance(C,D); DA=distance(D,A);

\>hasilkali1 = AB\*CD; hasilkali2 = BC\*DA;

\>hasilkali1, hasilkali2


    25
    25

\>jumlah1 = AB+CD; jumlah2 = BC+DA;

\>jumlah1, jumlah2


    10
    10

\>load geometry;

\>P = [-3, 0]; Q = [3, 0];

\>setPlotRange(-6, 6, -5, 5); aspect(1);

\>plotPoint(P, "P"); plotPoint(Q, "Q");

\>eqellips &= sqrt((x - (-3))^2 + y^2) + sqrt((x - 3)^2 + y^2) - 10;

\>plot2d(eqellips, level=0, add=1, contourcolor=blue):

\>ael = 5; cel = 3; bel = sqrt(ael^2 - cel^2);

\>M = [0, bel]; plotPoint(M, "M");

\>plotSegment(P, M); plotSegment(Q, M);

\>distance(M, P) + distance(M, Q)


    10

\>load geometry;

\>P = [-3, 0]; Q = [3, 0];

\>setPlotRange(-6, 6, -5, 5); aspect(1);

\>plotPoint(P, "P"); plotPoint(Q, "Q");

\>eqellips &= sqrt((x - (-3))^2 + y^2) + sqrt((x - 3)^2 + y^2) - 10;

\>plot2d(eqellips, level=0, add=1, contourcolor=blue):

\>ael = 5; cel = 3; bel = sqrt(ael^2 - cel^2);

\>M = [0, bel]; plotPoint(M, "M");

\>plotSegment(P, M); plotSegment(Q, M);

\>distance(M, P) + distance(M, Q)


    10

\>load geometry;

\>P = [-4, 0]; Q = [4, 0];

\>setPlotRange(-7, 7, -6, 6); aspect(1);

\>plotPoint(P, "P"); plotPoint(Q, "Q");

\>eqhip &= abs(sqrt((x - (-4))^2 + y^2) - sqrt((x - 4)^2 + y^2)) - 6;

\>plot2d(eqhip, level=0, add=1, contourcolor=red):

\>M = [3, 0]; plotPoint(M, "M");

\>abs(distance(M, P) - distance(M, Q))


    6

\>load geometry;

\>x1=-1; y1=2; x2=1; y2=0; x3=3; y3=6;

\>eq1 &= a\*x1^2 + b\*x1 + c = y1;

\>eq2 &= a\*x2^2 + b\*x2 + c = y2;

\>eq3 &= a\*x3^2 + b\*x3 + c = y3;

\>sol &= solve([eq1, eq2, eq3], [a, b, c]); $sol

\>aval = &rhs(sol[1][1])(); bval = &rhs(sol[1][2])(); cval = &rhs(sol[1][3])();


    Maxima said:
    part: invalid index of list or matrix.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    aval = &amp;rhs(sol[1][1])(); bval = &amp;rhs(sol[1][2])(); cval = &amp;rh ...
                          ^

\>aval, bval, cval


    Variable aval not found!
    Error in:
    aval, bval, cval ...
        ^

\>function f(x) := aval\*x^2 + bval\*x + cval;

\>setPlotRange(-3, 5, -2, 10);

\>plot2d("f", -3, 5);


    Variable aval not found!
    Use global or local variables defined in function f.
    f:
        useglobal; return aval*x^2 + bval*x + cval; 
     %ploteval:
        y0=f$(x[1],args());
    adaptiveevalone:
        s=%ploteval(g$,t;args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n,auto;args());

\>plotPoint([x1,y1], "P1"); plotPoint([x2,y2], "P2"); plotPoint([x3,y3], "P3"):


