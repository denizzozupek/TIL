**Tarih**: 20.11.2026
**Kaynak:** Cracking The Code Interview + AI 

---
# ==🔴(Big O)==

## ==🔴Time Complexity==

This is what the concept of asymptotic runtime, or big O time, means. We could describe the data transfer "algorithm" runtime as: 

**Electronic Transfer:** 0( s ), where s is the size of the file. This means that the time to transfer the file increases linearly with the size of the f ile. (Yes, this is a bit of a simplification, but that's okay for these purposes.)

**Airplane Transfer:** 0( 1) with respect to the size of the file. As the size of the file increases, it won't take any longer to get the file to your friend. The time is constant.

**Academics use big 0, big 0 (theta), and big O (omega) to describe runtimes.**

- **O (big 0):** In academia, big O describes an upper bound on the time. An algorithm that prints all the values in an array could be described as O(N), but it could also be described as O(N2), O(N3), or 0( 2N) (or many other big O times).

- **0 (big omega):** In academia, 0 is the equivalent concept but for lower bound. Printing the values in an array is O(N) as well as O(log N) and 0(1). After all, you know that it won't be faster than those runtimes. 

- **0 (big theta):** In academia, e means both O and 0. That is, an algorithm is 0(N) if it is both O(N) and 0( N). 0 gives a tight bound on runtime.

![[Pasted image 20261129182529.png]]
## ==🔴Space Complexity== 

Time is not the only thing that matters in an algorithm. We might also care about the amount of memory or space-required by an algorithm. Space complexity is a parallel concept to time complexity. If we need to create an array of size n, this will require 0( n) space. If we need a two-dimensional array of size nxn, this will require O( n^2) space.


>Big O yalnızca algoritmanın büyük girdilerde nasıl ölçekleneceğini gösterir. Sabitleri attığımız için $O(N)$ bir algoritmanın, her girdi boyutunda $O(N^2)$ bir algoritmadan mutlaka daha hızlı olacağı garanti edilemez. Küçük girdilerde veya $O(N)$ tarafındaki gizli sabit çok büyük olduğunda $O(N^2)$ daha hızlı çalışabilir.

>Big O özünde, bir fonksiyonun girdi büyüdükçe nasıl ölçeklendiğini gösteren matematiksel bir üst sınır notasyonudur. Aynı notasyonu kullanmalarına rağmen, bir algoritmanın zaman ve alan karmaşıklıkları birbirinden tamamen farklı olabilir:
>- **Min/Max örneği:** Dizinin tüm elemanlarını gezdiği için **Zaman Karmaşıklığı $O(N)$**'dir. Ancak dizi ne kadar büyürse büyüsün bellekte yalnızca `min` ve `max` için sabit yer ayırdığından **Alan Karmaşıklığı $O(1)$**'dir.
>- **Tekrar eden elemanı bulma örneği:** Bir dizide aynı elemandan iki tane olup olmadığını iç içe iki döngüyle kontrol edersen **Zaman $O(N^2)$**, **Alan $O(1)$** olur. Gördüğün elemanları bir Hash Set (küme) yapısında tutarak tek döngüde kontrol edersen **Zaman $O(N)$**'e düşer, fakat elemanları sakladığın için **Alan $O(N)$**'e çıkar.


>If your algorithm is in the form "do this, then, when you're all done, dothat"then you add the runtimes. If your algorithm is in the form "do this for each time you do that"then you multiply the runtimes. (Örneğin for içinde for ve normal for + for döngüleri)

## ==🔴Log N Runtimes==

We commonly see O(log N) in runtimes. Where does this come from?

Bu bölüm, algoritmalarda sıkça karşılaşılan **$O(\log N)$** karmaşıklığının matematiksel olarak nereden geldiğini **ikili arama (binary search)** örneği üzerinden açıklıyor.

### ==🔴1. İkili Arama (Binary Search) Mantığı==

$N$ elemanlı **sıralı** bir dizide bir $x$ değerini ararken her adımda ortadaki elemana bakılır:

- $x$ ortadaki elemana eşitse arama biter.
    
- $x$ ortadaki elemandan küçükse sadece sol yarıda, büyükse sadece sağ yarıda aramaya devam edilir.
    

Görseldeki `{1, 5, 8, 9, 11, 13, 15, 19, 21}` dizisinde `9` aranırken:

1. Ortadaki `11` ile karşılaştırılır; `9 < 11` olduğu için sağ taraf elenir ve `{1, 5, 8, 9, 11}` kalır.
    
2. Ortadaki `8` ile karşılaştırılır; `9 > 8` olduğu için sol taraf elenir ve `{9, 11}` kalır.
    
3. `9` ile karşılaştırılır ve eleman bulunur.
    

### ==🔴2. $\log N$ İfadesi Nereden Geliyor?==

Her adımda kalan eleman sayısı yarıya düşer: $N \to \frac{N}{2} \to \frac{N}{4} \dots$. İşlem, aranan değer bulunduğunda veya geriye tek bir eleman (1) kaldığında sonlanır.

Dolayısıyla toplam adım sayısı, **$N$ sayısını $1$'e ulaşana kadar kaç kez $2$'ye bölebileceğimize** eşittir. Örneğin $N = 16$ için:

$$16 \to 8 \to 4 \to 2 \to 1 \quad (\text{4 adım}) \text{[cite: 3]}$$

Buna tersten bakarsak, soru şuna dönüşür: **$1$'i $N$'e ulaşana kadar kaç kez $2$ ile çarpmamız gerekir?**

$$2^k = N \iff k = \log_2 N \text{[cite: 3]}$$

$N=16$ için $2^4 = 16$ olduğundan $k = \log_2 16 = 4$ adım gerekir.

### ==🔴3. Genel Kural ve İkinci Örnek==

>Bir problemde her adımda incelemen gereken eleman sayısı (problem uzayı) yarıya iniyorsa, çalışma zamanı büyük olasılıkla $O(\log N)$'dir.


| **İşlem**                | **list**        | **tuple / str**   | **collections.deque**   | **set / dict**                       |
| ------------------------ | --------------- | ----------------- | ----------------------- | ------------------------------------ |
| **Arama (`in`)**         | $O(N)$          | $O(N)$            | $O(N)$                  | Ort. $O(1)$ _(dict: anahtar)_        |
| **Erişim (`[]`)**        | $O(1)$          | $O(1)$            | $O(N)$ _(uçlar $O(1)$)_ | `set`: Yok / `dict`: Ort. $O(1)$     |
| **Sona Ekleme / Silme**  | Amortize $O(1)$ | Yok _(immutable)_ | $O(1)$                  | Ort. $O(1)$ _(sırasız ekleme/silme)_ |
| **Başa Ekleme / Silme**  | $O(N)$          | Yok _(immutable)_ | $O(1)$                  | —                                    |
| **Araya Ekleme / Silme** | $O(N)$          | Yok _(immutable)_ | $O(N)$                  | —                                    |
| **Bellek (Alan)**        | $O(N)$          | $O(N)$            | $O(N)$                  | $O(N)$                               |

---
# ==🔴The Recursion Mental Model==

- **Base Case (Durma Koşulu):** Fonksiyonun kendini çağırmayı bırakıp doğrudan değer döndürdüğü en küçük durum. Eksikse veya ona ulaşılamıyorsa sonsuz döngü oluşur.
    
- **Recursive Case (Küçültme Adımı):** Problemi her adımda base case'e kesin olarak yaklaştıran alt problem çağrısı ve sonucu birleştirme işlemi.
    
- **Call Stack (Çağrı Yığını):** Her özyinelemeli çağrıda mevcut işlem bitmeden bellekte beklemeye alınır (**push**). Base case'e ulaşılıp değer döndükçe bekleyen işlemler sondan başa doğru çözülür (**pop**).
    
- **`RecursionError` Sebebi:** Neredeyse her zaman Python'ın derinlik limitinin yetersizliğinden değil, eksik veya ulaşılamayan base case'ten kaynaklanır.
    
- **`sys.setrecursionlimit` Tuzağı:** Varsayılan limiti (~1000) artırmak hatalı bir recursion'ı düzeltmez; yalnızca gerçekten çok derin ama doğru çalışan ağaç/grafik geçişlerinde (DFS gibi) anlamlıdır.
    
- **Kod vs. Süreç Farkı:** Tek satırlık bir özyineleme (örn. `fib(n-1) + fib(n-2)`) her adımda ikiye dallandığı için çalışma zamanında milyarlarca çağrılık bir ağaca dönüşebilir. Bu darboğaz, Dynamic Programming ve Memoization konularının temel sebebidir.

### ==🔴Trust the Recursion==

- **Reduce and Delegate (Özyinelemeye Güvenmek):** Recursive kod yazarken tüm çağrı ağacını kafada en dibe kadar açmak yerine, alt çağrının zaten doğru sonuç döndürdüğünü varsayıp sadece "küçült + birleştir" adımına odaklanmak.
    
- **Tümevarım (Induction) Garantisi:** Base case'in doğru olması ve bir küçük alt problemin doğru çalıştığı varsayımıyla mevcut adımın kurulması, fonksiyonun tüm girdiler için doğruluğunu garanti eder.
    
- **4 Adımlı Standart Şablon:** Doğrulama (validate) $\to$ Base case $\to$ Küçültüp çağırma (reduce & recurse) $\to$ Birleştirip döndürme (combine & return).
    
- **İleri Konularla Bağı:** Tree DFS, Backtracking ve Top-down DP kalıplarının tamamı bu "küçült ve devret" mantığı üzerine kurulur.

### ==🔴Recursion Variants, Iteration vs. Recursion & Common Pitfalls==

- **Tree Recursion'da Zaman vs. Bellek:** Zaman karmaşıklığını çağrı ağacındaki **toplam düğüm sayısı**, bellek karmaşıklığını ise **maksimum derinlik** belirler (örn. saf Fibonacci: $\Theta(\phi^n)$ zaman, $\Theta(n)$ bellek).
    
- **Paylaşılan Mutable State Hatası:** Backtracking sorularında (Subsets, Permutations, N-Queens) listeler referansla taşınır. Sonuç listesine `result.append(path)` yerine kopya (`result.append(path[:])` veya `path.copy()`) eklenmelidir.
    
- **Ne Zaman Döngü, Ne Zaman Recursion:** Yapı doğrusalsa (faktöriyel gibi) veya derinlik birkaç bini aşacaksa **döngü (iteration)**; problemin doğası dallanıyorsa (ağaçlar, backtracking, böl-ve-yönet) **recursion** tercih edilir.
    
- **Base Case ve Off-by-One Hataları:** Her çağrı girdiyi base case'e kesin olarak yaklaştırmalıdır. `n - 2` gibi atlamalar base case'i pas geçebilir; `n == 0` yerine `n <= 0` gibi savunmacı sınırlar sonsuz özyinelemeyi önler.
    
- **Tail Recursion ve TCO Gerçeği:** Özyinelemeli çağrının son işlem olması (`return f(...)`) teoride belleği $\Theta(1)$'e düşürebilir; ancak Python, Java ve Go tail-call optimization (TCO) yapmaz, derinlik artınca stack overflow oluşur.
    
- **Tekrarlı Alt Problemler:** Ağaç özyinelemesinde aynı alt problemlerin defalarca hesaplanması (örn. `fib(2)`), memoization ve Dynamic Programming kullanımının temel sebebidir.

---
### ==🔴Python Language Idioms and Traps==

Twelve idioms across four languages.

| **Idiom**                        | **Python**                                            |
| -------------------------------- | ----------------------------------------------------- |
| **Counter / frequency map**      | `Counter(s)`                                          |
| **Default / grouping map**       | `collections.defaultdict(list)` or `defaultdict(int)` |
| **Safe dict lookup**             | `d.get(k, 0)` (`d[k]` raises `KeyError`)              |
| **Membership / visited set**     | `set()` (`x in seen` is $O(1)$)                       |
| **Stack / LIFO**                 | `list` with `append`/`pop`                            |
| **Queue / FIFO**                 | `collections.deque` (`append`/`popleft`)              |
| **Min-heap**                     | `heapq` (min by default)                              |
| **Max-heap**                     | negate values into `heapq`                            |
| **Sorted map / floor / ceiling** | `sortedcontainers.SortedDict` (third-party)           |
| **Iterate map (key, value)**     | `for k, v in m.items()`                               |
| **Iterate with index**           | `for i, v in enumerate(nums)`                         |
| **Parallel iteration**           | `for a, b in zip(l1, l2)`                             |
| **Slice (half-open `[lo, hi)`)** | `s[lo:hi]` (always copies, $O(k)$)                    |
| **Reverse a sequence**           | `s[::-1]` (copy) or `list.reverse()` (in-place)       |
| **Sort with comparator**         | `key=lambda x: (x[0], x[1])`                          |
| **Custom sort, stable**          | `list.sort` (always stable)                           |
| **String building ($O(n)$)**     | `"".join(parts)` (avoid `+=` in loops)                |
| **Mutate a string**              | `list(s)` then `"".join(...)` (strings are immutable) |
| **2D matrix initialization**     | `[[0] * m for _ in range(n)]` (never `[[0] * m] * n`) |
| **Hashable composite key**       | `tuple`, e.g. `(r, c)` for `set`/`dict` keys          |
| **Infinity bounds**              | `float('inf')` / `float('-inf')`                      |
| **Char to 0–25 index**           | `ord(c) - ord('a')` / `chr(...)`                      |
| **Binary search (sorted list)**  | `bisect.bisect_left` / `bisect_right`                 |
| **Top-down DP memoization**      | `@functools.cache` (or manual `dict`)                 |
| **Recursion depth limit**        | `sys.setrecursionlimit(10**6)` (default is `1000`)    |
|                                  |                                                       

The trap layer. The shape that bites between languages and is the leading source of "my code worked locally" anecdotes:

| **Trap**                           | **Python**                                                                                                                            |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| **Integer overflow**               | none (`int` is unbounded per PEP 237)                                                                                                 |
| **Default recursion depth**        | 1,000 (raise to `10**6` at module top)                                                                                                |
| **Hash-map iteration order**       | insertion order (3.7+)                                                                                                                |
| **`>>` on negative input**         | floor (`-5 >> 1 == -3`)                                                                                                               |
| **Sort stability default**         | stable                                                                                                                                |
| **Comparator overflow**            | none (arbitrary precision)                                                                                                            |
| **Map default for missing key**    | `KeyError` for `d[k]`, `None` for `d.get(k)`                                                                                          |
| **String mutability**              | immutable (need `list(s)` to mutate)                                                                                                  |
| **Slice / view aliasing**          | always copies                                                                                                                         |
| **Negative floor division (`//`)** | floors toward $-\infty$ (`-3 // 2 == -2`), not zero; use `int(a / b)` to truncate toward zero                                         |
| **Negative modulo (`%`)**          | takes divisor's sign (`-1 % 5 == 4`), unlike C++/Java (`-1`)                                                                          |
| **2D list multiplication**         | `[[0] * m] * n` aliases the same row reference; use `[[0] * m for _ in range(n)]`                                                     |
| **Shared mutable reference**       | `res.append(path)` stores a reference (backtracking bug); copy via `res.append(path[:])`                                              |
| **Mutable default arguments**      | `def f(path=[])` persists across calls; use `path=None` and initialize inside                                                         |
| **In-place method return value**   | `list.sort()` and `list.reverse()` return `None`; don't assign `a = a.sort()`                                                         |
| **Hidden $O(n)$ list operations**  | `list.pop(0)`, `list.insert(0, x)`, and `x in list` are $O(n)$; use `deque` or `set`                                                  |
| **Heap tuple tie-breaking**        | `heapq` compares the 2nd tuple item on ties; crashes (`TypeError`) on `ListNode`/`TreeNode` unless you add a counter `(val, i, node)` |

---

# ==🔴1. Linear Data Structures==

### ==🔴1.0 Arrays: static, dynamic, multi-dimensional==

### ==🔴Diziler (Arrays) ve Bellek Modeli==

- **Bitişik Bellek Modeli (Contiguous Memory):** Dizideki elemanlar RAM'de aralıksız yan yana durur. Herhangi bir `i`. elemanın adresi $\text{base} + i \times \text{sizeof(elem)}$ hesabıyla tek adımda bulunur. Bu özellik $O(1)$ rastgele erişim verir ve ekstra dizi açmadan yerinde (_in-place_) algoritmalar (ters çevirme, döndürme vb.) yazmayı mümkün kılar.
    
- **Statik Dizi (Static Array):** Boyutu baştan sabittir, çalışma zamanında büyüyüp küçülmez. $O(1)$ indeks erişimi, $O(1)$ uzunluk bilgisi ve yüksek CPU önbellek (cache) verimliliği sunar.
    
- **Dinamik Dizi (Dynamic Array):** Statik dizinin üzerine otomatik büyütme (resize) kuralı eklenmiş halidir; görünen bir uzunluğu (_length_) ve arka planda ayrılmış bir kapasitesi (_capacity_) vardır. Python `list` bir dinamik dizidir (elemanların referanslarını bitişik tutar) ve `append` işlemi _amortized_ $O(1)$ sürer.
    
- **Çok Boyutlu Dizi (Matris):** $m \times n$ boyutlu matrisler bellekte satır satır yan yana tutulur (_row-major layout_: $\text{base} + i \times n + j$). İç döngüde sütunu (`j`) gezmek belleği sırayla okuduğu için hızlıdır; iç döngüde satırı (`i`) gezmek her adımda `n` kadar sıçrama yaptığı için önbelleği verimsiz kullanır.
    
- **Array vs. Linked List Karar Sınırı:**
    
    - **Array:** İndeksle erişim, takas (swap) ve soldan sağa tarama işlerinde (_cache locality_ ve düşük eleman başı bellek yükü sayesinde) kazanır.
        
    - **Linked List:** Mevcut elemanları kaydırmadan (shift etmeden) araya düğüm veya alt liste ekleme/çıkarma (_splicing_) işlerinde kazanır.

| **İşlem (Operation)**                                            | **Zaman**     | **Ek Bellek** | **Neden?**                                                                                           |
| ---------------------------------------------------------------- | ------------- | ------------- | ---------------------------------------------------------------------------------------------------- |
| **İndeksle erişim / güncelleme (`a[i]`)**                        | $O(1)$        | $O(1)$        | Adres aritmetiği (`base + i * size`) tek adımda hesaplanır.                                          |
| **Uzunluk okuma (`len(a)`)**                                     | $O(1)$        | $O(1)$        | Dizi başlığında (header) hazır değer olarak tutulur.                                                 |
| **Sona ekleme (`append`) — Amortized**                           | $O(1)$        | $O(1)$        | Kapasite ikiye katlanarak büyüdüğü için ortalama maliyet sabittir.                                   |
| **Sona ekleme (`append`) — Worst case**                          | $O(n)$        | $O(n)$        | Kapasite dolduğunda yeni blok ayrılıp tüm elemanlar kopyalanır.                                      |
| **Sondan silme (`pop()`)**                                       | $O(1)$        | $O(1)$        | Eleman kaydırması gerekmez, yalnızca uzunluk 1 azaltılır.                                            |
| **Baştan / ortadan ekleme veya silme (`insert`, `pop(i)`)**      | $O(n)$        | $O(1)$        | İşlem noktasından sonraki tüm elemanlar kaydırılır (shift).                                          |
| **Değer arama — sırasız (`x in a`)**                             | $O(n)$        | $O(1)$        | En kötü durumda tüm dizi baştan sona taranır (linear scan).                                          |
| **Değer arama — sıralı (Binary Search)**                         | $O(\log n)$   | $O(1)$        | Her adımda arama alanı yarıya indirilir.                                                             |
| **Dilimleme / Kopyalama (`a[lo:hi]`, `copy()`)**                 | $O(k)$        | $O(k)$        | $k = \text{hi} - \text{lo}$ eleman için yeni bellek ayrılıp kopyalanır.                              |
| **Sıralama (`sort()`)**                                          | $O(n \log n)$ | $O(n)$        | Karşılaştırma tabanlı sıralama alt sınırı; Python TimSort en kötü durumda $O(n)$ ek bellek kullanır. |
| **Yerinde ters çevirme (In-place reverse)**                      | $O(n)$        | $O(1)$        | İki uçtan ortaya doğru tek geçişte takas (swap) yapılır.                                             |
| **Yerinde eleman filtreleme / sıkıştırma (In-place compaction)** | $O(n)$        | $O(1)$        | Okuma/yazma (read/write) iki işaretçiyle tek geçişte yapılır.                                        |
| **Yerinde dizi döndürme (In-place rotation)**                    | $O(n)$        | $O(1)$        | Üçlü ters çevirme (three-reverse) ile ek dizi açmadan yapılır.                                       |
| **İki sıralı diziyi yerinde birleştirme (In-place back-merge)**  | $O(m + n)$    | $O(1)$        | Boşluk bulunan dizide sondan başa yazılarak her hücreye 1 kez dokunulur.                             |

---
