
# ==🔴1. Selection Sorting==

### ==🔴**Günlük Hayattan Sezgi (En Basit Hali)**==

Elinde karışık 5 iskambil kartı olduğunu düşün: `[64, 25, 12, 22, 11]`.
Selection Sort'un tek kuralı şudur:

> **"Kalan kartların içinde EN KÜÇÜĞÜNÜ bul, en başa koy."**

1. Hepsine bak → en küçük **`11`**. `64` ile yer değiştir → `[11 | 25, 12, 22, 64]` _(11 artık kesin yerinde!)_
2. Kalanlara (`25, 12, 22, 64`) bak → en küçük **`12`**. `25` ile yer değiştir → `[11, 12 | 25, 22, 64]`
3. Kalanlara (`25, 22, 64`) bak → en küçük **`22`**. `25` ile yer değiştir → `[11, 12, 22 | 25, 64]`
4. Kalanlara (`25, 64`) bak → en küçük **`25`**, zaten yerinde → `[11, 12, 22, 25 | 64]`
5. Son tek eleman (`64`) zaten en büyük olduğu için biter!

Yani dizi sürekli iki bölgeden oluşur: **Sol taraf (sıralı kısım)** + **Sağ taraf (henüz sıralanmamış kısım)** .Her turda sağdan en küçüğü _seçip_ ("Selection") sola eklersin.

```python

def selection_sort(arr: list[int]) -> list[int]:
	n = len(arr)  
	for i in range(n-1):  # Soldaki elemana bakmıyoruz çünkü yerinde kalır
	  min_index = i  
	  
	  for j in range(i+1, n):  # Sağdaki sıralanmamış kısmı tara
	     if arr[j] < arr[min_index]:  
	       min_index = j  
	  
	  # Tur bittiğinde en küçüğü i. yere taşı (swap)
	  arr[i], arr[min_index] = arr[min_index], arr[i]
	
	return arr
```

---
# ==🔴2. Binary Search Algorithm==

Binary search is an efficient algorithm for finding an item from a sorted list by repeatedly dividing the search interval in half.

```python

def binary_search(arr, target):
    low = 0
    high = len(arr) - 1

    while low <= high:
        mid = (low + high) // 2
        
        if arr[mid] == target:
            return mid  # Target found, return its index
        elif arr[mid] < target:
            low = mid + 1  # Discard left half
        else:
            high = mid - 1  # Discard right half
            
    return -1  # Target not found

```

- **Time Complexity:** Log time O(log n) meaning it stays fast even on massive datasets. For example, searching through 1,000,000 sorted items takes at most **20 comparisons**.

- **Space Complexity:** O(1) for an iterative loop, or O(log n) if written recursively due to the call stack.

---
# ==🔴3. Pointer Algorithm==

### ==🔴Two Pointers (İki İşaretçi)==

İki işaretçinin dizide nasıl hareket ettiğine göre 3 ana kalıba ayrılır:

#### ==🔴1. Zıt Yönlü (Opposite Ends / İki Uçtan Ortaya)==

- **Mekanik:** `left = 0` baştan, `right = len(arr) - 1` sondan başlar; `while left < right:` koşuluyla birbirlerine doğru yaklaşırlar.
    
- **Ne zaman kullanılır?**
    
    - **Simetrik işlemler:** Dizi ters çevirme (`reverseString`) veya palindrom kontrolü.
        
    - **Sıralı dizide çift arama:** Örneğin sıralı bir dizide toplamı hedef sayıya (`target`) eşit iki eleman bulma (_Two Sum II_). Toplam hedeften küçükse `left += 1` (sayıyı büyüt), büyükse `right -= 1` (sayıyı küçült). Bu sayede $O(n^2)$ yerine $O(n)$ zamanda çözülür.
        

#### ==🔴2. Aynı Yönlü (Same Direction / Read-Write veya Fast-Slow)==

- **Mekanik:** İki işaretçi de `0`'dan başlar ama farklı hızlarda ilerler.
    
    - **`fast` (okuyucu):** Her turda 1 adım ilerleyip diziyi tarar.
        
    - **`slow` (yazıcı):** Yalnızca aranan koşul sağlandığında veriyi yazar ve 1 adım ilerler.
        
- **Ne zaman kullanılır?** Ekstra dizi açmadan yerinde filtreleme veya sıkıştırma (_in-place compaction_) yaparken. Örneğin bir diziden belirli bir değeri silme, sıfırları sona taşıma (_Move Zeroes_) veya sıralı dizideki tekrarları temizleme.
    
- _(Not: Linked List sorularında aynı mantık `slow` 1 adım, `fast` 2 adım şeklinde orta elemanı veya döngüyü bulmak için kullanılır.)_
    

#### ==🔴3. İki Ayrı Dizi Üzerinde (Parallel Pointers)==

- **Mekanik:** `i` birinci diziyi, `j` ikinci diziyi takip eder. Her turda `arr1[i]` ile `arr2[j]` karşılaştırılır ve koşula göre yalnızca biri (veya ikisi) ilerletilir.
    
- **Ne zaman kullanılır?** İki sıralı diziyi birleştirme, kesişimlerini bulma veya bir string'in diğerinin alt dizisi (_subsequence_) olup olmadığını kontrol etme.
    

### ==🔴Three Pointers (Üç İşaretçi)==

İki işaretçinin yetmediği, üçüncü bir konumu veya sınırı takip etmen gereken durumlarda devreye girer. 3 yaygın kalıbı vardır:

#### ==🔴1. İki Okuyucu + Bir Yazıcı (Back-Merge)==

- **Mekanik:** İki diziden okuma yapan iki işaretçinin (`p1`, `p2`) yanına, sonucun yazılacağı hedef konumu tutan üçüncü bir işaretçi (`write` / `last`) eklenir.
    
- **Ne zaman kullanılır?** _Merge Sorted Array_ (LC 88) gibi, iki ayrı veriyi üçüncü bir alana (veya mevcut dizinin boş kısmına) veriyi ezmeden yazman gerektiğinde.
    

#### ==🔴2. Sabit Çapa + İki İşaretçi (Fixed Anchor + Two Pointers)==

- **Mekanik:** Dizi önce sıralanır. Dış döngüde birinci işaretçi (`i`) bir elemana sabitlenir; dizinin geri kalanında (`left = i + 1`, `right = n - 1`) klasik zıt yönlü Two Pointers çalıştırılır.
    
- **Ne zaman kullanılır?** Üçlü kombinasyon sorularında (en ünlüsü **3Sum**: toplamı 0 olan 3 sayı bulma). Üç iç içe döngüyle $O(n^3)$ sürecek işi **$O(n^2)$**'ye düşürür.
    

#### ==🔴3. Üçlü Bölümleme (3-Way Partitioning / Dutch National Flag)==

- **Mekanik:** `low`, `mid` ve `high` işaretçileri kullanılır. `mid` diziyi tararken küçük elemanları `low` bölgesine (başa), büyük elemanları `high` bölgesine (sona) takas eder; ortanca elemanlar kendiliğinden ortada kalır.
    
- **Ne zaman kullanılır?** Bir diziyi tek geçişte ($O(n)$ zaman, $O(1)$ bellek) 3 farklı kategoriye ayırman gerektiğinde (örneğin yalnızca `0, 1, 2`'lerden oluşan bir diziyi sıralama — _Sort Colors_).
    

### ==🔴Soruda Bu Teknikleri Tetikleyen Sinyaller==

|**Soru Metnindeki İpucu**|**İlk Düşünmen Gereken Kalıp**|
|---|---|
|_"Sıralı dizi (sorted array)"_ + çift/toplam bulma|Zıt yönlü Two Pointers|
|_"Yerinde değiştir (in-place)"_ + eleman silme/kaydırma|Aynı yönlü Read/Write Two Pointers|
|_"Palindrom"_ veya _"ters çevir"_|Zıt yönlü Two Pointers|
|_"İki sıralı diziyi birleştir / karşılaştır"_|İki dizili Two Pointers (in-place ise 3. yazıcı ekle)|
|_"Üç elemanlı grup (triplet) bul"_|Sırala + Sabit çapa + Two Pointers|
|_"3 farklı değer/kategoriye ayır"_|3-Way Partitioning (`low`, `mid`, `high`)|
