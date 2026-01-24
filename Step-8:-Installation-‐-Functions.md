# Installation – Functions

Bu bölümde Possessable System içinde Blueprint’ten çağırabileceğiniz fonksiyonlar anlatılır.

---

## PossessableComponent

### **Enter**

Seçtiğiniz karakteri (PlayerCharacter) belirtilen koltuğa oturtmaya / bindirmeye başlar.

* `SeatId` verirseniz o koltuğa girmeyi dener.
* `SeatId = None` (boş) verirseniz ve **Auto Pick Seat If None** açıksa ilk boş koltuğa yerleştirir.
* `bSkipEntryExtras = true` ise “quick enter” mantığına gider (varsa Quick montage oynatır, yoksa direkt oturtur).

---

### **Exit Occupant**

Belirtilen karakteri bulunduğu koltuktan indirir.

* `bSkipExitExtras = true` ise “quick exit” mantığına gider (varsa Quick exit montage, yoksa direkt çıkış).

---

### **Exit Driver**

Sadece “driver” koltuğundaki kişiyi araçtan indirir.

* Genellikle **sürücü input’undan** (ör. E tuşu) çağrılır.
* **Pawn Possess** modunda araçtan inmek için kullanılan en pratik node budur.

---

### **Change Seat For Self**

Sürücü (driver) koltuğundaki pawn üzerinden seat değiştirmeyi dener.

* Genellikle araç içi “koltuk değiştir” gibi senaryolarda kullanılır.

---

### **Change Seat For Pawn**

Belirtilen pawn’ı başka bir koltuğa geçirir.

* `TargetSeatId` verirseniz o koltuğa geçer (boşsa).
* `TargetSeatId = None` verirseniz sistem boş koltuklardan rastgele seçebilir (kurala göre).

---

### **Is Seat Occupied**

Verdiğiniz `PossessableSeatComponent` dolu mu boş mu kontrol eder.

* UI göstermek, “bu koltuk dolu” uyarısı vermek gibi durumlarda kullanılır.

---

### **Can Exit Now**

Karakterin o anda çıkış yapıp yapamayacağını kontrol eder.

* Karakter “enter animasyonu / pending enter” içindeyse çıkışı engellemek için kullanılır.

---

### **Force Detach All Occupants**

Mount actor patladı/öldü/yok oldu gibi senaryolarda **tüm koltuklardaki herkesin** (sürücü + yolcular) zorla indirilmesini sağlar.

* Örn: araç explosion → herkes araçtan atılsın.

---

### **Get Cached Seats**

Mount üzerindeki seat component listesini döner.

* Genellikle debug, UI listeleme, seatId kontrolü gibi işler için kullanılır.

---

### **Send Enter Pressed Event**

Mount üzerinde bir “EnterPressed” olayı yayınlar.

* Multiplayer’da server üzerinden multicast olur.
* `OnSeatEvent` event’ini dinleyen blueprint’ler bu olayı yakalayabilir.
* UI/interaction sistemlerinde “E’ye basıldı” bilgisini mount’a duyurmak için kullanılır.

---

### **Get Driver Character**

Sadece **Pawn Possess** modunda anlamlıdır.
Şu an aracı gerçekten süren karakteri döner (possession gerçekleşmiş driver).

---

## CharacterSeatHandler (Character Component)

### **Is Seated**

Karakter şu anda bir mount üzerinde mi kontrol eder.

* True ise karakter bir koltuktadır.

---

### **Request Exit**

Karakterin kendi üzerinden çıkış istemesini sağlar.

* Karakter oturuyorsa, mount’taki PossessableComponent’e exit isteği gönderir.
* `bSkipExitExtras = true` ise quick exit davranışı uygulanır.

---

### **Change Seat**

Karakterin bulunduğu mount içinde başka bir koltuğa geçmesini ister.

* `TargetSeatId` ile hedef koltuk seçilir.

---

### **Clear Seat Anim Data**

Karakterde tutulan seat animasyon verilerini sıfırlar.

* Genelde sistem exit sırasında otomatik temizler.
* Manuel reset gerektiğinde kullanılabilir.

---

## PossessableSeatComponent (Seat)

> Not: SeatComponent genellikle “fonksiyon çağırılan” bir şey değil, daha çok **ayar yapılan** bir component’tir.
> Blueprint’te daha çok `Is Seat Occupied` gibi fonksiyonlara “Target Seat” olarak verilir.