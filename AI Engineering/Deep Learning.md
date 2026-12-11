**Tarih:** 05.12.2026
**Kaynak:** [3Blue1brown Deep Learning serisi](https://youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi&si=-OhA4Pi5voxMNb7z) 

----

## ==🔵Neural Network Nedir==

Neural Network, bilgisayarlara verileri insan beyninden esinlenerek işlemeyi öğreten bir yapay zeka yöntemidir. Bu da insan beynine benzeyen katmanlı bir yapıda birbirine bağlı nöronları kullanan, deep learning adı verilen bir tür makine öğrenimi sürecidir.

==🔴**Nöron:**== Nöron, biyolojik bir metaforun ötesinde sadece bir sayı tutan bir değişkendir. Bu sayıya **aktivasyon** denir. Ağa verilen inputa göre içindeki sayı değiştiği için; matematiksel olarak nöron bir önceki katmandaki tüm çıktıları ($x_1, x_2, \dots, x_n$) girdi olarak alan ve tek bir reel sayı döndüren bir fonksiyondur.

Temel bir Neural Network üç katmanda birbirine bağlı yapay nöronlara sahiptir:

==🔴**Katmanlar (Layers):**==

- ==🔴**Giriş Katmanı (Input Layer):**== Ham veriyi alan ilk katman. (Örn 28x28 pixellik bir fotoğraf için 784 nöron)
- ==🔴**Gizli Katmanlar (Hidden Layers):**== Gizli katmanlar, girdilerini girdi katmanından ya da diğer gizli katmanlardan alır. Yapay sinir ağlarında çok sayıda gizli katman bulunabilir. Her bir gizli katman, bir önceki katmandaki çıktıları analiz eder, daha ayrıntılı şekilde işler ve bir sonraki katmana aktarır.
- ==🔴**Çıkış Katmanı (Output Layer):**== Modelin tahminini veren son katman. Problemin türüne göre çıktı katmanının düğüm sayısı değişebilir.

==🔴**Neden Katmanlı Yapı?**== Amaç veriyi soyutlama seviyelerine bölmektir: pikseller $\to$ küçük kenarlar $\to$ döngü/çizgi gibi alt parçalar $\to$ rakam. Bir katmandaki aktivasyonlar bir sonraki katmanın girdisi olur.

==🔴**Ağırlık (Weight):**== İki nöron arasındaki bağlantının katsayısıdır . Bir nöron, önceki katmandaki tüm aktivasyonların bu katsayılarla çarpılıp toplanmasıyla (ağırlıklı toplam) hesaplanır. Pozitif ağırlıklar belirli bir örüntüyü destekler, negatif ağırlıklar bastırır.

==🔴**Sapma (Bias):**== Ağırlıklı toplama eklenen sabit bir kaydırma terimidir . Nöronun aktifleşmesi için ağırlıklı toplamın aşması gereken eşik değerini ayarlar.

==🔴**Parametreler ve "Öğrenme":**== Yapay sinir ağlarında parametreler, ağın verilerden öğrendiği iç sayısal değerlerdir; öğrenme (eğitim) ise tahmin hatalarını azaltmak için bu parametrelerin adım adım güncellenmesi sürecidir. Temel bir sinir ağında parametreler yalnızca **ağırlıklar ($W$)** ve **biaslardır**. 

>Ek bilgi: 

- ==🔴**Parametre Vektörü ($\theta$):**== Ağın farklı katmanlarındaki tüm ağırlık matrisleri ve bias vektörlerinin, matematiksel gösterimi sadeleştirmek için uç uca eklenip tek bir dev sütun vektörü olarak temsil edilmesidir:
    
    $$\theta = [w_1, w_2, \dots, w_k, b_1, b_2, \dots, b_m]^T \in \mathbb{R}^P$$
    
    _(Burada $P$ toplam parametre sayısıdır.)_
    
    - ==🔴**Neden kullanılır?**== Bellekte ağırlıklar hâlâ katman matrisleri halinde tutulur; ancak maliyet fonksiyonunu ve güncelleme kuralını her katman için ayrı ayrı yazmak yerine tek bir $\theta$ sembolüyle ($C(\theta)$ ve $\theta_{\text{yeni}} = \theta_{\text{eski}} - \eta \nabla C(\theta_{\text{eski}})$) göstermek için kullanılır.
        
- ==🔴**Hiperparametre (Hyperparameter):**== Eğitimden önce mühendisin belirlediği, modelin öğrenme sırasında kendi kendine değiştirmediği ayarlardır (katman sayısı, nöron sayısı, öğrenme oranı $\eta$, mini-batch boyutu, epoch sayısı).

==🔴**Aktivasyon fonksiyonu (activation function)**:== Yapay sinir ağlarında bir nöronun girdilerinin ağırlıklı toplamını alıp sonraki katmana iletilecek çıktıyı hesaplayan matematiksel fonksiyondur. En temel görevi modele doğrusal olmayan (non-linear) esneklik kazandırarak karmaşık ilişkileri öğrenmesini sağlamaktır.

==🔴**Aktivasyon Fonksiyonları ve Güncel Standartlar:**==

- ==🔴**Sigmoid:**== Derin ağlarda gizli katmanlarda artık kullanılmaz (_vanishing gradient_ — türev $0$'a yaklaştığı için öğrenme durur).
    
- ==🔴**ReLU / GELU / SwiGLU:**== Gizli katmanlarda güncel standart (klasik ağlarda ReLU, modern Transformer/LLM'lerde GELU ve SwiGLU).
    
- ==🔴**Softmax:**== Çok sınıflı sınıflandırmada ve dil modellerinde çıkış katmanındaki ham sayıları (_logits_) toplamı $1$ olan olasılık dağılımına çevirmek için kullanılır.


![[Pasted image 20261205015834.png]]

---

## ==🔵Yapay Sinir Ağlarında Öğrenme Süreci==

### ==🔴Döngü Öncesi (Hazırlık — Sadece 1 Kez Yapılır)==

- ==🔴**Veri Ayrımı:**==
    
    - ==🔴**Train (Eğitim):**== Parametrelerin ($\theta$) güncellendiği veri seti.
        
    - **==🔴Validation (Doğrulama)==:** Hiperparametre ayarı ve ezberleme (_overfitting_) takibi için kullanılır.
        
    - ==🔴**Test:**== Eğitim bittikten sonra modelin hiç görmediği verilerdeki genelleme (_generalization_) başarısını ölçer.
        
- ==🔴**Parametre Başlatma (Initialization):**==
    
    - Ağırlıklar sıfırla başlatılmaz (tüm nöronlar özdeş davranır, simetri kırılmaz).
        
    - **==🔴Sıfırdan eğitimde==:** Katman boyutuna göre ölçeklendirilmiş rastgele değerler (**Kaiming/He** veya **Xavier** başlatması).
        
    - ==🔴**Fine-tuning'de:**== Rastgele başlatma yapılmaz; önceden eğitilmiş (_pretrained_) parametrelerle başlanır.

---
### ==🔴Çekirdek Öğrenme Döngüsü (4 Adım — Her Mini-Batch'te Tekrarlanır)==

==🔴**1. İleri Yayılım (Forward Pass)**==

- Eğitim verisinden küçük bir paket (**Mini-Batch**, örn. 32 veya 64 örnek) ağa verilir.
    
- Her katmanda doğrusal işlem ve aktivasyon sırayla uygulanır:
    
    $$z^{(l)} = W^{(l)} a^{(l-1)} + b^{(l)}, \qquad a^{(l)} = \varphi\left(z^{(l)}\right)$$
    
- Çıkış katmanında tahmin ($\hat{y}$) elde edilir.

![[Pasted image 20261205160414.png]]


==🔴**2. Kayıp / Maliyet Hesaplama (Loss / Cost Function)**==

- Tahmin ($\hat{y}$) ile gerçek etiket ($y$) arasındaki hata tek bir skaler sayıya indirgenir.
($y$: gerçek hedef (sınıflandırmada genelde _one-hot_ vektör), $\hat{y}$: modelin tahmini ($a^{(L)}$)

- Maliyet fonksiyonu, parametre vektörünü alıp tek bir hata skoru döndüren bir fonksiyondur ($C: \mathbb{R}^P \to \mathbb{R}$). Türevlenebilir olması gerektiği için nöron aktivasyonları sürekli reel değerler alır.

>==🔴**Cost function (maliyet fonksiyonu)**==, bir modelin belirli bir veri kümesi üzerindeki tahminlerinin gerçek değerlerden ne kadar saptığını tek bir reel sayı (skaler) olarak ölçen matematiksel fonksiyondur.

Temel görevi, "öğrenme" sürecini soyut bir kavram olmaktan çıkarıp bir **minimizasyon (optimizasyon) problemine** dönüştürmektir. Bilgisayara "daha iyi tahmin yap" diyemezsin; bunun yerine "bu fonksiyonun çıktısını olabildiğince sıfıra yaklaştır" dersin.
    
- ==🔴**Kayıp fonksiyonu seçimi:**==
    
    - **MSE (Regresyon / Videodaki temel örnek):** $L_{\text{MSE}} = \frac{1}{n} \sum_{i} (\hat{y}_i - y_i)^2$
        
    - **Cross-Entropy Loss (Sınıflandırma ve LLM — Güncel standart):** $L_{\text{CE}} = -\sum_{i} y_i \log(\hat{y}_i)$
	    ($\hat{y}_i$ değerleri matematikte **olasılık** (Softmax çıktısı) olmak zorundadır; ham doğrusal çıktıya doğrudan $\log$ alınmaz. *Pratik PyTorch notu:* `nn.CrossEntropyLoss()` kendi içinde Softmax'ı otomatik uyguladığı için koda olasılık değil doğrudan ham **logits** verilir.)
- _(Tek örnek hatasına genelde Loss, mini-batch veya veri seti ortalamasına Cost denir; pratikte ikisi için de çoğunlukla "loss" kullanılır.)_

==🔴**3. Gradyan Hesaplama (Geri Yayılım / Backpropagation)**== 

- Maliyet fonksiyonunun her bir parametreye göre kısmi türevlerinden oluşan **gradyan vektörü** hesaplanır:
    
    $$\nabla C(\theta) = \left[ \frac{\partial C}{\partial w_1}, \frac{\partial C}{\partial w_2}, \dots, \frac{\partial C}{\partial b_m} \right]^T$$
    
- $\nabla C(\theta)$ maliyeti en hızlı artıran yönü, **$-\nabla C(\theta)$** ise en hızlı azaltan yönü verir.
    
- Her bileşenin **işareti** parametrenin artırılıp azaltılacağını, **mutlak büyüklüğü** ise maliyeti düşürmedeki etkisini gösterir.
    
- _(Altta daha detaylı ele alınıyor)_

 **==🔴Gradyanda Artan ve Azalan Yönler Ne İşe Yarar?==**

Çok değişkenli analizde bir $C(\theta)$ fonksiyonunun belirli bir noktadaki gradyanı $\nabla C(\theta)$, o noktada fonksiyonun çıktısını (yani **hatayı**) **en hızlı artıran** yönü verir. Bizim amacımız hatayı artırmak değil düşürmek olduğu için, bu yönü bulup tam tersine (**negatif gradyan, $-\nabla C(\theta)$**) gideriz.

Tek bir ağırlık ($w$) üzerinden somutlaştıralım. Güncelleme kuralı $w_{\text{yeni}} = w_{\text{eski}} - \eta \frac{\partial C}{\partial w}$ şeklindedir:

- ==🔴**Kısmi türev pozitifse ($\frac{\partial C}{\partial w} > 0$):**== Bu ağırlığı artırdığında hata **artıyor** (yokuş yukarı çıkıyorsun) demektir. Hatayı azaltmak için $w$'yi küçültmen gerekir. Formüldeki eksi işareti bunu otomatik yapar: $w$'den pozitif bir sayı çıkarılır.
    
- ==🔴**Kısmi türev negatifse ($\frac{\partial C}{\partial w} < 0$):**== Bu ağırlığı artırdığında hata **azalıyor** (yokuş aşağı iniyorsun) demektir. Hatayı daha da azaltmak için $w$'yi büyütmen gerekir. Formülde eksi ile eksinin çarpımı artı olacağından $w$'ye pozitif bir sayı eklenir.
    
- ==🔴**Kısmi türev sıfırsa ($\frac{\partial C}{\partial w} = 0$):**== Eğim düzleşmiştir (yerel minimum, maksimum veya eyer noktası); güncelleme durur.
    

Özetle: "Artan yön" ($+\nabla C$) hatayı büyüten yönü tespit etmemizi sağlar; biz ağırlıkları bunun tersi olan "azaltan yöne" ($-\nabla C$) çekerek her adımda hatayı düşürürüz.

==🔴**4. Optimizasyon ve Parametre Güncelleme (Optimization)**==

- Maliyetin minimumu analitik olarak ($\nabla C = 0$) çözülemediği için $-\nabla C$ yönünde küçük adımlar atılır:
    
    $$\theta_{\text{yeni}} = \theta_{\text{eski}} - \eta \cdot \nabla C(\theta_{\text{eski}})$$
    
- ==🔴**Öğrenme Oranı ($\eta$ — Learning Rate):**== Adım boyutudur. Çok büyükse minimum aşılır (_divergence_), çok küçükse eğitim ilerlemez. Güncel pratikte sabit bırakılmaz; **Learning Rate Scheduler** (_Warmup_ + _Cosine Decay_) ile dinamik ayarlanır.
    
- ==🔴**Optimizer Seçimi:**==
    
    - _Batch Gradient Descent (Teorik):_ Her adımda tüm veriyi tarar, büyük veride uygulanamaz.
        
    - _Mini-Batch SGD:_ Her mini-batch sonrasında güncelleme yapar.
        
    - _Adam / AdamW (Güncel standart):_ Geçmiş gradyan istatistikleriyle her parametreye özel adım boyutu ayarlar; **AdamW** ek olarak ağırlıkların aşırı büyümesini engelleyen _weight decay_ içerir.

---

**==🔴Döngü Sonu ve Kontrol (Eğitim Yönetimi)==**

- ==🔴**İterasyon ve Epoch:**== 4 adımlık döngünün bir kez çalışması **1 İterasyon (step)**, tüm eğitim verisinin modelden 1 kez geçmesi **1 Epoch**'tur.
    
- ==🔴**Ezberleme (Overfitting) Takibi:**== Train Loss ve Validation Loss birlikte düşüyorsa model genelleme yapıyordur. Train Loss düşerken Validation Loss yükselmeye başlarsa model veriyi ezberlemeye başlamıştır; eğitim durdurulur (_early stopping_) veya düzenlileştirme artırılır.
    
- ==🔴**Optimizasyon Yüzeyi:**== Küçük modellerde yerel minimumlara takılma riski konuşulsa da, modern yüksek boyutlu ağlarda asıl yavaşlatıcı engel **eyer noktaları (saddle points)** ve düz platolardır; ulaşılan farklı yerel minimumlar çoğunlukla benzer kalitededir.
    
- ==🔴**Genelleme Sınırı:**== Test doğruluğunun yüksek olması modelin kavramı insan gibi anladığı anlamına gelmez; eğitim dağılımı dışındaki (örneğin rastgele gürültü) girdilerde model yüksek özgüvenle yanlış sonuç üretebilir.

---

#### ==🔴Geri Yayılım (Backpropagation) — Sezgisel Mantık==

Geri yayılım, çekirdek öğrenme döngüsünün 3. adımı olan **gradyan vektörünün ($\nabla C$) nasıl hesaplandığını** belirleyen algoritmadır.

##### ==🔴1. Tek Bir Örnekle Başlama (Örn: "2" Rakamı)==

Ağa tek bir "2" görüntüsü verildiğinde ve ağ henüz eğitilmediği için çıkış katmanında rastgele sayılar (örneğin `0.5, 0.8, 0.2...`) ürettiğinde:

* Hedef, "2" nöronunun aktivasyonunun **artması** ($1$'e yaklaşması), diğer 9 nöronun aktivasyonunun **azalmasıdır** ($0$'a yaklaşması).
* Her nöron için istenen değişimin büyüklüğü, mevcut değerin hedefe olan uzaklığıyla orantılıdır.
* Çıkış nöronlarının değerini doğrudan değiştiremeyiz; kontrol edebildiğimiz tek parametreler **ağırlıklar ($W$)** ve **biaslardır ($b$)**.

##### ==🔴2. Bir Çıkış Nöronunu Değiştirmenin 3 Yolu==

Çıkıştaki "2" nöronunun değerini artırmak için, bu nöronun hesabına ($a = \varphi(\sum w_i a_{\text{önceki}, i} + b)$) etki eden 3 yol vardır:

1. ==🔴**Bias'ı ($b$) artırmak:**== Doğrudan toplamı yukarı kaydırır.
2. ==🔴**Ağırlıkları ($w_i$) artırmak:**== Her ağırlığın etkisi eşit değildir. Bir önceki katmandaki **en parlak (aktivasyonu en yüksek)** nöronlara bağlı ağırlıkları artırmak sonucu en çok etkiler, çünkü $w_i \cdot a_{\text{önceki}, i}$ çarpımında $a_{\text{önceki}, i}$ büyüktür. Bu nedenle en aktif giriş nöronlarına bağlı ağırlıklar daha büyük güncelleme alır.
3. ==🔴**Önceki katmandaki aktivasyonları ($a_{\text{önceki}, i}$) değiştirmek:**== "2" nöronuna **pozitif ağırlıkla** bağlı önceki nöronların daha büyük, **negatif ağırlıkla** bağlı olanların daha küçük olması istenir. Ağırlığın mutlak değeri ne kadar büyükse, o önceki nöronu değiştirmek o kadar fazla etki yaratır.

##### ==🔴3. Geriye Doğru Yayılım (Backpropagation)==

Önceki katmandaki aktivasyonları da doğrudan değiştiremeyiz; yalnızca ne yönde değişmelerini istediğimizi not alırız.

* Bu isteği sadece "2" nöronu yapmaz; çıkıştaki **diğer 9 nöronun her biri** de kendi aktivasyonunu düşürmek için sondan bir önceki katmana farklı istekler gönderir.
* Sondan bir önceki katmandaki her bir nöron için, çıkıştaki 10 nörondan gelen tüm bu istekler **toplanır**.
* Böylece sondan bir önceki katmanın nasıl değişmesi gerektiğine dair net bir liste oluşur. Aynı 3 adım (bias, ağırlık, bir önceki katman aktivasyonu) **geriye doğru** giriş katmanına kadar tekrarlanır. Hatanın sorumluluğu sondan başa doğru katman katman dağıtıldığı için bu algoritmaya **Geri Yayılım** denir.

##### ==🔴4. Tüm Örneklerin Ortalaması ve Mini-Batch (SGD)==

* Yukarıdaki işlem sadece tek bir "2" görüntüsünün istekleridir. Ağı yalnızca buna göre güncelleseydik, model gördüğü her şeyi "2" olarak sınıflandırır. Bu yüzden işlem tüm eğitim örnekleri için uygulanıp her ağırlık ve bias için istenen değişimlerin **ortalaması** alınır. Bu ortalama, **negatif gradyan vektörünü ($-\nabla C$)** verir.

* **Stochastic Gradient Descent (SGD) ve Mini-Batch:** Her güncelleme adımı için tüm eğitim örneklerinden geçmek hesaplama açısından aşırı yavaştır. Bunun yerine veri seti karıştırılır ve küçük paketlere (**Mini-Batch**, örn. 32, 64 veya 100 örnek) bölünür.

* Her mini-batch için ortalama gradyan hesaplanıp hemen bir adım atılır. Bu yön, tüm verinin gerçek gradyanı kadar kusursuz değildir (gürültülüdür), ancak hesaplamayı büyük ölçüde hızlandırır ve minimuma çok daha çabuk yakınsar.

---
#### ==🔴Geri Yayılım (Backpropagation) — Matematiksel Çerçeve==

Geri yayılımın arka planındaki matematik, çok değişkenli **zincir kuralından (chain rule)** ibarettir.

##### ==🔴1. Sadeleştirilmiş Durum: Her Katmanda 1 Nöron==

Her katmanda yalnızca 1 nöron olduğunu varsayalım. Üst indisler ($L$, $L-1$) üs değil, **katman numarasıdır**.

Tek bir eğitim örneği için son katmandaki akış 3 bağımlı denklemden oluşur:

1. ==🔴**Doğrusal işlem:**== $z^{(L)} = w^{(L)} a^{(L-1)} + b^{(L)}$
2. ==🔴**Aktivasyon:**== $a^{(L)} = \sigma\left(z^{(L)}\right)$
3. ==🔴**Tek örnek maliyeti:**== $C_0 = \left(a^{(L)} - y\right)^2$

Bağımlılık zinciri:


$$w^{(L)}, \; b^{(L)}, \; a^{(L-1)} \longrightarrow z^{(L)} \longrightarrow a^{(L)} \longrightarrow C_0$$

##### ==🔴A. Maliyetin Ağırlığa Göre Türevi ($\frac{\partial C_0}{\partial w^{(L)}}$)==

$w^{(L)}$'deki küçük bir değişimin $C_0$'a etkisini bulmak için zincir kuralı uygulanır:

$$\frac{\partial C_0}{\partial w^{(L)}} = \frac{\partial z^{(L)}}{\partial w^{(L)}} \cdot \frac{\partial a^{(L)}}{\partial z^{(L)}} \cdot \frac{\partial C_0}{\partial a^{(L)}}$$

**==🔴Her parçanın türevi:==**

* $\frac{\partial C_0}{\partial a^{(L)}} = 2\left(a^{(L)} - y\right)$ $\longrightarrow$ Mevcut çıktının hedefe uzaklığı (hedefe ne kadar uzaksa güncelleme o kadar büyük olur).
* $\frac{\partial a^{(L)}}{\partial z^{(L)}} = \sigma'\left(z^{(L)}\right)$ $\longrightarrow$ Aktivasyon fonksiyonunun $z^{(L)}$ noktasındaki türevi.
* $\frac{\partial z^{(L)}}{\partial w^{(L)}} = a^{(L-1)}$ $\longrightarrow$ Önceki nöronun aktivasyonu (en aktif nöronun ağırlığı en çok değişir).

Birleştirildiğinde:


$$\frac{\partial C_0}{\partial w^{(L)}} = a^{(L-1)} \cdot \sigma'\left(z^{(L)}\right) \cdot 2\left(a^{(L)} - y\right)$$

Bu yalnızca tek bir örnek ($C_0$) içindir. Tüm veri setinin (veya mini-batch'in) gradyanı için ifade $n$ örnek üzerinden ortalanır:


$$\frac{\partial C}{\partial w^{(L)}} = \frac{1}{n} \sum_{k=0}^{n-1} \frac{\partial C_k}{\partial w^{(L)}}$$

##### ==🔴B. Maliyetin Bias'a Göre Türevi ($\frac{\partial C_0}{\partial b^{(L)}}$)==

Zincirin yalnızca ilk halkası değişir; $z^{(L)} = w^{(L)} a^{(L-1)} + b^{(L)}$ ifadesinin $b^{(L)}$'ye göre türevi $1$'dir:


$$\frac{\partial C_0}{\partial b^{(L)}} = \underbrace{\frac{\partial z^{(L)}}{\partial b^{(L)}}}_{1} \cdot \sigma'\left(z^{(L)}\right) \cdot 2\left(a^{(L)} - y\right)$$

##### ==🔴C. Geriye Yayılımı Başlatan Halka: Önceki Aktivasyona Göre Türev ($\frac{\partial C_0}{\partial a^{(L-1)}}$)==

Önceki katmana geçebilmek için maliyetin $a^{(L-1)}$'e duyarlılığı hesaplanır. İlk halka $\frac{\partial z^{(L)}}{\partial a^{(L-1)}} = w^{(L)}$ olur:


$$\frac{\partial C_0}{\partial a^{(L-1)}} = w^{(L)} \cdot \sigma'\left(z^{(L)}\right) \cdot 2\left(a^{(L)} - y\right)$$

$a^{(L-1)}$ doğrudan değiştirilemez, ancak $\frac{\partial C_0}{\partial a^{(L-1)}}$ elde edildiği için aynı zincir kuralı bir önceki katmanın ağırlık ($w^{(L-1)}$) ve biasına ($b^{(L-1)}$) uygulanarak giriş katmanına kadar geri gidilir.

---

##### ==🔴2. Gerçek Ağ: Her Katmanda Birden Fazla Nöron==

Katmanlarda birden fazla nöron olduğunda formüllerin mantığı değişmez; yalnızca hangi nörondan hangisine gidildiğini göstermek için alt indis eklenir:

* **$k$:** Önceki katmandaki ($L-1$) nöron indisi.
* **$j$:** Mevcut katmandaki ($L$) nöron indisi.
* **$w_{jk}^{(L)}$:** $(L-1)$'deki $k$-inci nörondan $L$'deki $j$-inci nörona giden ağırlık.
* **Tek örnek maliyeti:** $C_0 = \sum_{j=0}^{n_L - 1} \left(a_j^{(L)} - y_j\right)^2$

##### ==🔴Ağırlık ve Bias Türevleri (Değişmeyen Kısım)==

$w_{jk}^{(L)}$ ağırlığı yalnızca $z_j^{(L)}$'yi, o da yalnızca $a_j^{(L)}$'yi etkilediği için zincir tek bir yoldan geçer ve formül aynı kalır:


$$\frac{\partial C_0}{\partial w_{jk}^{(L)}} = \frac{\partial z_j^{(L)}}{\partial w_{jk}^{(L)}} \cdot \frac{\partial a_j^{(L)}}{\partial z_j^{(L)}} \cdot \frac{\partial C_0}{\partial a_j^{(L)}} = a_k^{(L-1)} \cdot \sigma'\left(z_j^{(L)}\right) \cdot 2\left(a_j^{(L)} - y_j\right)$$

$$\frac{\partial C_0}{\partial b_j^{(L)}} = 1 \cdot \sigma'\left(z_j^{(L)}\right) \cdot 2\left(a_j^{(L)} - y_j\right)$$

##### ==🔴Önceki Aktivasyon Türevi (Değişen Tek Yer: Toplam İşareti)==

Önceki katmandaki bir $a_k^{(L-1)}$ nöronu, bir sonraki katmandaki **tüm** nöronlara ($j = 0, 1, \dots, n_L - 1$) bağlıdır. Maliyeti birden fazla paralel yoldan etkilediği için çok değişkenli zincir kuralı gereği tüm yollardan gelen etkiler toplanır:

$$\frac{\partial C_0}{\partial a_k^{(L-1)}} = \sum_{j=0}^{n_L - 1} w_{jk}^{(L)} \cdot \sigma'\left(z_j^{(L)}\right) \cdot 2\left(a_j^{(L)} - y_j\right)$$

---

### ==🔴`micrograd` ve PyTorch (`autograd`) Köprüsü==

* Yukarıdaki gösterimde tüm katman tek bir toplu formülde yazılır.

* `micrograd` ve PyTorch (`autograd`), bu zinciri her temel işlem (`+`, `*`, `tanh`, matris çarpımı) için ayrı birer düğüm (**Hesaplama Grafiği / Computational Graph**) olarak tutar.

* Her düğüm yalnızca kendi yerel türevini bilir; geriden gelen gradyanı kendi yerel türeviyle çarpıp bir önceki düğüme aktarır (*reverse-mode automatic differentiation*).

- **Batch Matris Çarpımı:** Teoride tek örnek sütun vektörü olarak $z = Wx + b$ yazılır; PyTorch (`nn.Linear`) birden fazla örneği satır bazlı (_batch_) işlediği için $Z = XW^T + b$ kullanır.

- **Gradyan Sıfırlama (`zero_grad`):** `micrograd` ve PyTorch gradyanları her adımda otomatik sıfırlamaz, üstüne biriktirir. Bu yüzden kod tarafında 4 adımlık döngüde her geri yayılımdan önce gradyanların sıfırlanması gerekir.


## ==🔵Genel Özet — Neural Networks & Backprop (Hızlı Tekrar)==

### ==🔴1. Ağın Yapısı ve Temel Taşlar==

- **Nöron ve Katmanlar:** Nöron, önceki katmanın çıktılarını alıp tek bir aktivasyon sayısı üreten fonksiyondur. Ağ; ham veriyi alan **Giriş**, soyutlama/özellik çıkarımı yapan **Gizli** ve tahmini üreten **Çıkış** katmanlarından oluşur.
    
- **Parametre vs. Hiperparametre:** Eğitimde güncellenen ağırlık ($W$) ve biaslar ($b$) **parametre**dir ve tek bir $\theta \in \mathbb{R}^P$ vektörü olarak temsil edilir. Katman/nöron sayısı, öğrenme oranı ($\eta$), batch boyutu ve epoch ise mühendisin belirlediği **hiperparametre**lerdir.
    
- **Aktivasyon Fonksiyonu ($\varphi$):** Ağa doğrusal olmayan (_non-linear_) esneklik kazandırır. Gizli katmanlarda güncel standart **ReLU / GELU / SwiGLU** (Sigmoid _vanishing gradient_ yüzünden kullanılmaz), çok sınıflı ve LLM çıkışlarında olasılık dağılımı için **Softmax**'tır.
    

### ==🔴2. Çekirdek Öğrenme Döngüsü (4 Adım — Her Mini-Batch)==

1. **İleri Yayılım (Forward Pass):** Girdi paketi katmanlardan geçirilerek ($z^{(l)} = W^{(l)} a^{(l-1)} + b^{(l)}$, $a^{(l)} = \varphi(z^{(l)})$) tahmin ($\hat{y}$) üretilir.
    
2. **Kayıp / Maliyet Hesaplama (Loss / Cost):** Tahmin ($\hat{y}$) ile gerçek etiket ($y$) arasındaki sapma tek bir türevlenebilir skaler hataya indirgenir (regresyonda **MSE**, sınıflandırma/LLM'de Softmax sonrası **Cross-Entropy**).
    
3. **Geri Yayılım (Backpropagation):** Maliyetin her parametreye göre kısmi türevlerinden oluşan gradyan vektörü ($\nabla C(\theta)$) hesaplanır; $-\nabla C(\theta)$ hatayı en hızlı azaltan yönü, bileşen büyüklükleri ise parametrenin duyarlılığını verir.
    
4. **Optimizasyon (Optimization):** Minimum analitik olarak ($\nabla C = 0$) çözülemediği için $-\nabla C$ yönünde adım atılır ($\theta_{\text{yeni}} = \theta_{\text{eski}} - \eta \nabla C$). Güncel standart **AdamW** ve dinamik **Learning Rate Scheduler** (_Warmup + Cosine Decay_)'dır.
    

### ==🔴3. Geri Yayılımın Özü (Sezgi + Matematik)==

- **Sezgisel Mekanizma:** Bir nöronun çıktısı bias ($b$), önceki en aktif nöronlara bağlı ağırlıklar ($w$) ve önceki katman aktivasyonları üzerinden değişir. Çıkıştaki tüm nöronların önceki katmandan istediği değişimler toplanarak girişe kadar geriye aktarılır; hesaplama hızı için tüm veri yerine **Mini-Batch (SGD)** ortalaması alınır.
    
- **Matematiksel Temel:** Çok değişkenli **zincir kuralı** ($w, b, a^{(L-1)} \to z^{(L)} \to a^{(L)} \to C_0$). Ağırlık ve bias türevleri tek yoldan giderken, önceki katmandaki bir nöron ($a_k^{(L-1)}$) sonraki katmandaki tüm nöronları etkilediği için türevi tüm paralel yolların toplamıdır ($\sum_j$).
    

### ==🔴4. Hazırlık ve Eğitim Kontrolü==

- **Başlatma ve Veri Ayrımı:** Veri **Train / Validation / Test** olarak bölünür. Ağırlıklar sıfırla başlatılmaz; sıfırdan eğitimde **Kaiming/Xavier**, fine-tuning'de **pretrained** ağırlıklar kullanılır.
    
- **İterasyon, Epoch ve Sınırlar:** 4 adımın bir kez çalışması **1 İterasyon**, tüm verinin bir kez geçmesi **1 Epoch**'tur. Train Loss düşerken Validation Loss artıyorsa **overfitting** başlamıştır. Yüksek boyutlu ağlarda asıl yavaşlatıcı unsur yerel minimumlar değil **eyer noktaları (saddle points)** ve düz platolardır; yüksek test doğruluğu dağılım dışı gürültüde doğru davranılacağını garanti etmez.
    

### ==🔴5. Kod ve PyTorch (`autograd` / `micrograd`) Köprüsü==

- **Hesaplama Grafiği:** `micrograd` ve PyTorch, her temel işlemi (`+`, `*`, `tanh`, matris çarpımı) bir düğüm olarak tutar; her düğüm yerel türevini geriden gelen gradyanla çarpıp aktarır (_reverse-mode automatic differentiation_).
    
- **Pratik Farklar:** PyTorch (`nn.Linear`) veriyi satır bazlı batch olarak işlediği için $Z = XW^T + b$ kullanır ve gradyanlar her adımda biriktiği için geri yayılım öncesi **`zero_grad()`** ile sıfırlanır.

---

## ==🔵Transformer Mimarisi (3Blue1Brown — GPT Görsel Giriş)==

> **Büyük Resim Hiyerarşisi:** Yapay Zekâ (AI) $\supset$ Machine Learning $\supset$ Deep Learning (Sinir Ağları) $\supset$ **Transformer** $\supset$ LLM (GPT, Qwen, Llama, Claude).
> Yani Transformer, 2017'de (*"Attention Is All You Need"*) ortaya çıkan ve modern LLM'lerin temel iskeletini oluşturan bir **Deep Learning mimarisidir**.

### ==🔴1. Temel Yapı Taşları: Tensor ve Tunable Parameters==

- ==🔴**Tensor (Tensör):**== Verilerin ve ağırlıkların tutulduğu çok boyutlu sayı dizileridir. $0$B skaler (tek sayı), $1$B vektör (liste), $2$B matris (tablo), $3$B ve üzeri ise küp/yüksek boyutlu tensördür. Deep learning'de tüm veriler ve ağırlıklar tensörler üzerinden akar.

- ==🔴**Tunable Parameters (Ayarlanabilir Parametreler):**== Modelin eğitim sırasında veriden öğrendiği ve sürekli güncellediği ağırlık/bias sayılarıdır (ör. `Qwen2.5-1.5B`'de 1.5 milyar sayı). Modelin tüm "bilgisi" bu parametre matrislerinin içinde saklanır.

### ==🔴2. Metin Modele Nasıl Girer? (Tokenization & Embedding)==

1. ==🔴**Tokenization:**== Metin küçük parçalara (**token** — kelime veya kelime parçaları) bölünür ve her parça sözlükteki tekil bir tamsayı ID'sine çevrilir.
2. ==🔴**Embedding Matrisi ($W_E$):**== Her token ID, yüksek boyutlu bir sayı vektörüne (embedding) dönüştürülür. Bu uzayda **yönler anlam taşır** (ör. *kral − erkek + kadın ≈ kraliçe* gibi anlamsal ilişkiler vektör yönleri olarak kodlanır).
3. ==🔴**Positional Encoding:**== Transformer cümledeki tüm tokenları sırayla değil **aynı anda (paralel)** işler. Kelime sırasının (*"Ali Veli'yi gördü"* vs. *"Veli Ali'yi gördü"*) kaybolmaması için her token vektörüne cümledeki konumunu kodlayan bir bilgi eklenir.

### ==🔴3. Blokların Çalışma Sırası (Attention → MLP Döngüsü)==

Girdi tokenlarının vektörlerinden oluşan matris, art arda dizilmiş özdeş **Transformer Bloklarından** geçer (ör. 28–32 katman). Her blokta iki ana aşama belirli bir sırayla çalışır:

1. ==🔴**Attention Bloğu (*İletişim*):**== Token vektörleri birbirleriyle bilgi alışverişi yapar; her kelime etrafındaki bağlama bakarak kendi vektörünü günceller.
2. ==🔴**MLP / Feed-Forward Bloğu (*Düşünme*):**== Her token vektörü diğerlerinden bağımsız olarak kendi içinde işlenir (vektör önce genişletilir, doğrusal olmayan aktivasyondan geçer, tekrar eski boyutuna indirilir; modelin öğrendiği olgusal bilgilerin büyük kısmı bu katmanlarda tutulur).
- Bu iki adımın etrafında **LayerNorm** (sayıların ölçeğini dengede tutar) ve **Residual Connection** (bloğun girdisini çıktısına ekler; derin ağlarda bilgi ve gradyan kaybolmasını önler) bulunur.

### ==🔴4. Çıkış Katmanı: Unembedding ve Softmax with Temperature==

- ==🔴**Unembedding Matrisi ($W_U$):**== Tüm katmanlardan geçip en zengin bağlama ulaşan **son token vektörü**, modelin tüm kelime dağarcığıyla (ör. 50.000–150.000 token) çarpılarak her olası sonraki kelime için ham birer puan (**logits**) üretir. Embedding kelimeden vektöre giderken, **Unembedding** vektörden tekrar kelime skorlarına döner.
- ==🔴**Softmax:**== Unembedding'den çıkan ham skorları (negatif veya çok büyük olabilir) hepsi $0$ ile $1$ arasında ve toplamı $1$ olan bir **olasılık dağılımına** çevirir:
  $$\text{Softmax}(z_i) = \frac{e^{z_i}}{\sum_j e^{z_j}}$$
- ==🔴**Softmax with Temperature ($T$):**== Olasılık dağılımının ne kadar keskin veya çeşitli olacağını kontrol eden hiperparametredir ($\text{Softmax}(z_i / T)$):
  - **$T \to 0$ (düşük sıcaklık):** En yüksek skorlu kelime neredeyse %100 olasılık alır → **deterministik, tutarlı ve güvenli** cevaplar (RAG ve değerlendirme için ideal).
  - **$T$ büyüdükçe (ör. $T = 1.0+$):** Düşük skorlu kelimelerin seçilme şansı artar → daha **yaratıcı ama daha riskli/rastgele** çıktılar.

---

## ==🔵Attention Mekanizması (3Blue1Brown — Görsel Anlatım)==

### ==🔴1. Neden Attention'a İhtiyaç Var?==

Embedding katmanından ilk çıkan vektör **bağlamdan habersizdir**. Örneğin *"banka"* kelimesi cümlede *"kredi çekmek"* ile mi yoksa *"parkta oturmak"* ile mi geçiyor, başlangıç vektörü bunu bilmez. Attention'ın görevi, cümledeki diğer kelimelerin bu vektöre bağlam aktararak anlamını netleştirmesidir.

### ==🔴2. Query, Key, Value ve Attention Pattern==

Her token vektörü, öğrenilmiş 3 ayrı matrisle ($W_Q, W_K, W_V$) çarpılarak üç farklı role ayrılır:

- ==🔴**Query ($Q$ — Sorgu):**== *"Ben hangi bilgiyi arıyorum?"* (Örn. bir isim, kendinden önce gelen ve kendisini niteleyen sıfatları arar.)
- ==🔴**Key ($K$ — Anahtar):**== *"Bende hangi bilgi var?"* (Örn. bir sıfatın *"ben bir sıfatım ve şu konumdayım"* etiketi.)
- ==🔴**Value ($V$ — Değer):**== *"Eğer bana dikkat edersen, senin vektörüne ekleyeceğim asıl anlam güncellemesi."*

### ==🔴3. Attention Bloğu Adım Adım Nasıl Çalışır?==

1. ==🔴**Eşleşme Skorları ($Q \cdot K^T$):**== Cümledeki her kelimenin **Query**'si diğer tüm kelimelerin **Key**'leriyle iç çarpıma sokulur. Yüksek skor, o iki kelimenin birbirine güçlü şekilde alakalı olduğunu gösterir.
2. ==🔴**Ölçekleme ($/\sqrt{d_k}$):**== İç çarpım sayıları aşırı büyüyüp Softmax'ı kilitlemesin (türev sıfırlanmasın) diye boyutun kareköküne bölünür.
3. ==🔴**Masking (Causal Mask):**== GPT/Qwen gibi metin üreten modellerde bir kelime **kendisinden sonraki (gelecek) kelimelere bakıp kopya çekemesin** diye ileriye bakan hücrelere $-\infty$ konur.
4. ==🔴**Attention Pattern (Dikkat Deseni — Softmax):**== Skor matrisine satır bazlı Softmax uygulanır ($-\infty$ olan gelecek hücreler $0$ olur). Ortaya çıkan bu $T \times T$ olasılık tablosuna **Attention Pattern** denir: her kelimenin önceki kelimelere yüzde kaç ağırlık verdiğini gösterir.
5. ==🔴**Vektör Güncellemesi ($\times V$ ve Toplama):**== Her kelime, Attention Pattern'deki yüzdelerle ilgili kelimelerin **Value ($V$)** vektörlerinin ağırlıklı toplamını alır ve bunu kendi mevcut embedding'ine ekler. Artık *"banka"* vektörü *"kredi"*den gelen bilgiyle finans anlamı kazanmıştır.

### ==🔴4. Multi-Head Attention (Çok Kafalı Dikkat)==

Tek bir dikkat mekanizması aynı anda yalnızca tek bir ilişki tipine odaklanabilir. Bu yüzden Attention bloğu paralel olarak onlarca farklı **"kafa" (head)** çalıştırır (ör. 12 veya 32 head):
- Bir kafa sıfat–isim ilişkisine bakarken, diğeri zamir–özne bağlantısını, bir başkası cümlenin soru/olumsuzluk tonunu yakalayabilir.
- Tüm kafaların ürettiği güncellemeler birleştirilip çıkış matrisinden geçirilerek tek bir zenginleştirilmiş vektöre dönüştürülür.

---

## ==🔵Deep Learning → Transformer & Attention (Hızlı Tekrar Özeti)==

* **Konumu:** Yapay Zekâ $\supset$ Machine Learning $\supset$ Deep Learning $\supset$ **Transformer** $\supset$ LLM. Transformer, sıralı verileri paralel işlemek için tasarlanmış bir Deep Learning mimarisidir.
* **Öğrenme Motoru (`micrograd` özeti):** Girdi ağırlıklarla çarpılır (**Forward**), hata ölçülür (**Loss**), zincir kuralıyla sondan başa türev alınır (**Backprop**) ve ayarlanabilir parametreler (**Tunable Parameters**) hatayı azaltan yöne güncellenir.
* **Giriş (Tokenization + Embedding + Position):** Metin tokenlara bölünür, her token bir sayı vektörüne (**Embedding**) çevrilip konum bilgisi eklenir; böylece cümle bir **tensör/matris** haline gelir.
* **Self-Attention & Attention Pattern:** Her token **Query** (*ne arıyorum?*), **Key** (*bende ne var?*) ve **Value** (*ne aktaracağım?*) rollerine ayrılır. $Q \cdot K^T / \sqrt{d_k}$ + **Causal Mask** + **Softmax** ile hangi kelimenin hangisine yüzde kaç odaklandığını gösteren **Attention Pattern** çıkar; bu ağırlıklarla $V$'lerin ortalaması alınarak token vektörü bağlamla güncellenir. **Multi-Head Attention** bunu paralel birçok kafayla yapar.
* **Transformer Bloğu:** `[Multi-Head Attention (iletişim) → MLP (düşünme)]` sırasıyla (LayerNorm + Residual Connection ile) onlarca katman üst üste çalışır.
* **Çıkış (Unembedding + Softmax with Temperature):** Son katmandaki vektör **Unembedding** ile sözlükteki tüm kelimeler için skorlara (*logits*) dönüşür; **Softmax** bunları olasılık yapar, **Temperature** ise cevabın deterministik ($T \to 0$) ya da yaratıcı (yüksek $T$) olmasını belirler.

