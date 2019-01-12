Dobro dosli na stranicu dokumentacije **projekta Pregledac Testova** za predmet Razvoj Softvera, Matematickog Fakulteta u Beogradu!

U prilogu cemo vam pribliziti informacije o nasem projektu kao i objasniti funkcije koje smo koristili unutar istog.

Funkcije koriscene unutar projekta:


***

**imread**

imread(filename[, flags]);

* filename - ime fajla koji se loaduje

* flags - moze da primi sliku sa bojom, grayscale ili bilo koje dubine za konverziju


***

**Mat - tip** 

Mat je struktura koja sadrzi dva dela, 

* header - sadrzi informaciju o velicini matrice, metodu koja se koristi za cuvanje, na kojoj adresi je matrica sacuvana

* pokazivac na matricu koja sadrzi pixel vrednosti 

***

**GaussianBlur**

cvGaussianBlur(img, (x,y), 0);

* img - slika nad kojom se primenjuje blur

* (x,y) - dimenzije matrice kernela nad kojim treba da se primeni blur

***

**adaptiveThreshold**

 cv.adaptiveThreshold (src, dst, maxValue, adaptiveMethod, thresholdType, blockSize, C);

* src - slika na kojoj se primenjuje
*  dst - slika u koju  pretvaramo nasu, mora biti istog tipa i velicine
*  maxValue - ne 0 vrednost gustine piksela koje radi
*  adaptiveMethod - metoda na osnovu koje se racuna sta uzima u obzir ili ne, moze biti:
 	- cv.ADAPTIVE_THRESH_MEAN_C
 	- cv.ADAPTIVE_THRESH_GAUSSIAN_C
* thresholdType - tip integerske vrednosti koja reprezentuje threshold koji ce se koristiti
* blockSize - tip promenljive koji se koristi za reprezentaciju okoline u odnosu na koju se racuna da li da se primenjuje funkcija ili ne
* C - double promenljiva koja se koristi za algoritamsko izracunavanje

***

**cv::namedWindow**

void namedWindow(const string& name, int flags=WINDOW_AUTOSIZE)

* name - ime prozora koje ce biti setovano pri njegovom otvaranju
* flags - flegovi koje prozor podrzava
 	- WINDOW_NORMAL - korisnik moze da resizeuje sam prozor
 	- WINDOW_AUTOSIZE - prozor se automatski sam resizeuje da bude velicine slike koja treba da bude prikazana sa imgshow, ne moze da se promeni velicina prozora
* 	WINDOW_OPENGL - prozor koji se pravi ce biti napravljen sa opengl podrskom


***

**cv::resizeWindow**

void resizeWindow(const string& name, int width, int height);

* name - ime prozora koje ce biti setovano pri njegovom otvaranju
* width - sirina novog prozora 
* height - visina novog prozora


***

**imshow**

void imshow(const string& name, InputArray mat);

* name - ime prozora koje ce biti setovano pri njegovom otvaranju
* mat - slika koja se prikazuje


***

**waitkey**

int waitKey(int delay=0);

* delay - vrednost u milisekundama koja se ceka, 0 je specijalna vrednost koja oznacava beskonacno


***

**bitwise_not**

void bitwise_not(InputArray src, OutputArray dst, InputArray mask=noArray());

* src - ulazni niz
* dst - izlazni niz iste velicine kao ulazni
* mask - opciona operaciona maska koja podesava izlaz

***

**cv::Size - struktura**

Struktura koja sadrzi visinu i sirinu.


***
**sortirajCoskove**

Funkcija koja prima vektor tacaka koje odredjuju 4 coska okvira slike u kojoj treba da se detektuje kao i centralnu tacku na osnovu koje treba da sortira tacke.

void sortirajCoskove(std::vector<cv::Point2f>& coskovi cv::Point2f centar);

* coskovi - coskovi okvira koji koristimo
* center - centralna tacka koju koristimo za osnovu sortiranja

***

**HoughLines**

Koristi sistem Hough transformacije nad binarnom slikom. Parametri funkcije su sledeci:

HoughLinesP(dst, lines, rho, theta, threshold, minLineLength, maxLineGap);

* dst - izlaz detektora ivice slike
* lines - vektor koji cuva parametre za detektovane linije
* rho - rezolucija parametra r u pikselima, obicno koristimo 1 piksel
* theta - rezulucija parametra theta u radijanima, koristimo 1 stepen tako sto pozivamo CV_PI/180
* threshold - minimum broj preseka za 'detektovanje' linije
* minLinLength - minimum broj tacaka koje se racunaju kao linija, sve za manje tacaka se odbacuje
* maxLineGap - maximum rastojanje dve tacke se jos uvek smatra kao linija

HoughLines(dst, lines, rho, theta, threshold, srn, stn);

* stn - delitelj razlike distance rezolucije parametra theta
* srt - 

***

**cvtColor**

Funkcija koja konvertuje sliku iz jednog color spacea u drugi.
void cvtColor(InputArray src, OutputArray dst, int code, int dstCn = 0);
* src - slika ulaza 8/16 bitna unsigned slika
* dst - slika izlaza istih dimenzija
* code - color space konverzijski kod

mogucnosti:
1. 0 to 255 for CV_8U images
2. 0 to 65535 for CV_16U images
3. 0 to 1 for CV_32F images

* dstCn - broj kanala za destinacionu sliku, ako je stavljeno 0 sam izracuna na osnovu src i code

***

**line**

Funkcija koja iscrtava liniju izmedju dve tacke
void line(Mat& img, Point pt1, Point pt2, const Scalar& color, int thickness = 1, int lineType = 8, int shift = 0);

***

**boundingRect**

Izracunava gornji desni pravougaonik za datu matricu tacaka.

***

**cv::Mat::zeros**

Popunjava strukturu sa nulama.

***

**getPerspectiveTransform**

Izracunava perspektivu transformacije 4 para tacaka.
Mat getPerspectiveTransform(InputArray src, InputArray dst);
* src - koordinate soruce slike tj tacaka koje predstavljaju njenu perspektivu
* dst - koordinate destination slike tj tacaka koje predstavljaju njenu perspektivu

***

**warpPerspective**

void warpPerspective(InputArray src, OutputArray dst, InputArray M, Size dsize, int flags = INTER_LINEAR, int borderMode = BORDER_CONSTANT, const Scalar &borderValue = Scalar());

* src - ulazna slika
* dst - izlazna slika koja ima isti dsize kao i src
* M - transformaciona matrica
* dsize - velicina izlazne slike
* flags - kombinacija interpolacionih metoda INTER_LINEAR ili INTER_NEAREST i opcionog flaga WARP_INVERSE_MAP, onda setuje M kao inverznu transformaciju
* barMode - pixelna extrapolaciona metoda BORDER_CONST ili BORDER_REPLICATE
* border_value - vrednost za konstantan border, defaultno je 0

***

**HoughCircles**

Primenjuje se Hough transformacija nad krugovima.
HoughCircles(src_gray, circles, CV_HOUGH_GRADIENT, dp = 1, min_dist, param_1 = 200, param_2 = 100, min_radius = 0, max_radius = 0);

* srd - ulana slika, grayscale
* circles - vektor koji sadrzi x, y i r za svaki detektovani krug
* CV_HOUGH_GRADIENT - definise metodu detekcije kruga
* dp = 1 - inverzni odnos rezulucije
* min_dist = src_gray.rows/8 - minimalna destinacija izmedju detektovanih krugoba
* param_1 - gornja granica za interni edge detektor
* param_2 - limit za detekciju centra
* min_radius - minimalani radius koji moze da se detektuje, ukoliko je nepoznato stavimo 0
* max_radius - maksimalni radius koji moze da se detektuje, ukoliko je nepoznato stavimo 0

***

**cvRound**

Funkcija zaokruzuje vrednost na najblizu vrednost integera

***

**circle**

Funkcija koja iscrtava krug.

void circle(Mat& img, Point center, int radius, const Scalar& color, int thickness = 1, int lineType = 8, int shift = 0)

***

**countNonZero**

int countNonZero(InputArray src);

Elemente unutar datog niza koji nisu 0 broji.

***

**Rect**

Tamplate za klasu koja pravi 2D pravougaonike.


**Izracunaj presek**

Funkcija je preuzeta sa odgovora na stackoverflow, u prilogu je link:


http://answers.opencv.org/question/175145/im-trying-to-detect-edgeswalls-on-an-image-of-a-room/

***

**QFileDialog**

Widget koji koristimo unutar GUI da dobijemo FileExplorer za dati sistem. Prilikom rada sa Qt i Ubuntu sistemom postoji problem sa pokretanjem standardnog FileExplorera pa uz flag QFileDialog::DontUseNativeDialog kao poslednji argument funkcije da bi Qt pokrenuo svoj FileExplorer.


***
