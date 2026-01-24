# Installation – Functions

Bu projenin içinde etkileşim sistemi bulunmamaktadır bu yüzden fonksiyonların amaçları aşağıda yazılmıştır örnek projede basit bir etkileşim sistemi mevcuttur lakin sizin projenizde bir etkileşim sistemi varsa kendi projenizdeki etkileşim sistemini kullanmanız daha iyi olacaktır;

Bu bölümde Possessable System içinde Blueprint’ten çağırabileceğiniz fonksiyonlar anlatılır.

---

## PossessableComponent

### **Enter**

Seçtiğiniz karakteri (PlayerCharacter) belirtilen koltuğa oturtmaya / bindirmeye başlar.

* `SeatId` verirseniz o koltuğa girmeyi dener.
* `SeatId = None` (boş) verirseniz ve **Auto Pick Seat If None** açıksa ilk boş koltuğa yerleştirir.
* `bSkipEntryExtras = true` ise “quick enter” mantığına gider (varsa Quick montage oynatır, yoksa direkt oturtur).

<img width="500" height="200" alt="image" src="https://github.com/user-attachments/assets/02baa72a-7d64-4c85-9a62-8ee8cb8bfa10" />

---

### **Exit Occupant**

Belirtilen karakteri bulunduğu koltuktan indirir.

* `bSkipExitExtras = true` ise “quick exit” mantığına gider (varsa Quick exit montage, yoksa direkt çıkış).

<img width="500" height="189" alt="image" src="https://github.com/user-attachments/assets/214c8669-b5ba-4d95-8bfd-150da73a15ff" />

---

### **Exit Driver**

Sadece “driver” koltuğundaki kişiyi araçtan indirir.

* Genellikle **sürücü input’undan** (ör. E tuşu) çağrılır.
* **Pawn Possess** modunda araçtan inmek için kullanılan en pratik node budur.

<img width="500" height="179" alt="image" src="https://github.com/user-attachments/assets/64e3dc84-f18b-4078-9e42-9fb294661eff" />

---

### **Change Seat For Self**

Sürücü (driver) koltuğundaki pawn üzerinden seat değiştirmeyi dener.

* Genellikle araç içi “koltuk değiştir” gibi senaryolarda kullanılır.

<img width="500" height="157" alt="image" src="https://github.com/user-attachments/assets/935e71c8-a0af-4e05-97f8-e67b46842232" />

---

### **Change Seat For Pawn**

Belirtilen pawn’ı başka bir koltuğa geçirir.

* `TargetSeatId` verirseniz o koltuğa geçer (boşsa).
* `TargetSeatId = None` verirseniz sistem boş koltuklardan rastgele seçebilir (kurala göre).

<img width="500" height="176" alt="image" src="https://github.com/user-attachments/assets/c7ab341e-9848-4830-805d-1e1e19cdf5a6" />

---

### **Is Seat Occupied**

Verdiğiniz `PossessableSeatComponent` dolu mu boş mu kontrol eder.

* UI göstermek, “bu koltuk dolu” uyarısı vermek gibi durumlarda kullanılır.

<img width="500" height="148" alt="image" src="https://github.com/user-attachments/assets/f9935afc-06bc-4a7e-a192-97a332594b6a" />

---

### **Can Exit Now**

Karakterin o anda çıkış yapıp yapamayacağını kontrol eder.

* Karakter “enter animasyonu / pending enter” içindeyse çıkışı engellemek için kullanılır.

<img width="500" height="119" alt="image" src="https://github.com/user-attachments/assets/5c2d79f1-b49b-4e85-883b-d8649e0fa0a3" />

---

### **Force Detach All Occupants**

Mount actor patladı/öldü/yok oldu gibi senaryolarda **tüm koltuklardaki herkesin** (sürücü + yolcular) zorla indirilmesini sağlar.

* Örn: araç explosion → herkes araçtan atılsın.

<img width="500" height="145" alt="image" src="https://github.com/user-attachments/assets/6a868379-b410-4d95-9a86-61576ab62edd" />

---

### **Send Enter Pressed Event**

Mount üzerinde bir “EnterPressed” olayı yayınlar.

* Multiplayer’da server üzerinden multicast olur.
* `OnSeatEvent` event’ini dinleyen blueprint’ler bu olayı yakalayabilir.
* UI/interaction sistemlerinde “E’ye basıldı” bilgisini mount’a duyurmak için kullanılır.

<img width="500" height="167" alt="image" src="https://github.com/user-attachments/assets/8119b9d1-f111-45f5-85d9-cdf775e7a9db" />

---

### **Get Driver Character**

Sadece **Pawn Possess** modunda anlamlıdır.
Şu an aracı gerçekten süren karakteri döner (possession gerçekleşmiş driver).

<img width="500" height="92" alt="image" src="https://github.com/user-attachments/assets/4fa5c292-3409-43db-ab55-49a3677e4d5d" />

---

## CharacterSeatHandler (Character Component)

### **Is Seated**

Karakter şu anda bir mount üzerinde mi kontrol eder.

* True ise karakter bir koltuktadır.

<img width="500" height="113" alt="image" src="https://github.com/user-attachments/assets/a0cca864-7bf2-440b-be58-050897476a4a" />

---

### **Request Exit**

Karakterin kendi üzerinden çıkış istemesini sağlar.

* Karakter oturuyorsa, mount’taki PossessableComponent’e exit isteği gönderir.
* `bSkipExitExtras = true` ise quick exit davranışı uygulanır.

<img width="500" height="168" alt="image" src="https://github.com/user-attachments/assets/ec92cff8-95e4-4108-bbb4-50c6e46e8ae5" />

---

### **Change Seat**

Karakterin bulunduğu mount içinde başka bir koltuğa geçmesini ister.

* `TargetSeatId` ile hedef koltuk seçilir. 
* None seçilirse random bir boş bir koltuğa geçer

<img width="500" height="153" alt="image" src="https://github.com/user-attachments/assets/3a2f9c67-b219-4eaf-a24e-077110c8109e" />

---

CharacterSeatHandler – Blueprint’ten Okunan State’ler (Fonksiyon Değil)

Bunlar fonksiyon değil, Blueprint’te Read Only olarak okunan değişkenlerdir:

bCanUseWeapons

Karakterin şu anki koltukta silah kullanıp kullanamayacağını belirtir.

Değer, oturulan PossessableSeatComponent içindeki bCanUseWeapons ayarından gelir.

<img width="500" height="99" alt="image" src="https://github.com/user-attachments/assets/68e478cd-6604-49df-b464-47b65ad8f460" />

---

### **Clear Seat Anim Data**

Karakterde tutulan seat animasyon verilerini sıfırlar.

* Genelde sistem exit sırasında otomatik temizler.
* Manuel reset gerektiğinde kullanılabilir.

<img width="500" height="135" alt="image" src="https://github.com/user-attachments/assets/f47a4aa6-31b2-4ac3-b306-7d9837f5eaf6" />

---

## PossessableSeatComponent (Seat)

> Not: SeatComponent genellikle “fonksiyon çağırılan” bir şey değil, daha çok **ayar yapılan** bir component’tir.
> Blueprint’te daha çok `Is Seat Occupied` gibi fonksiyonlara “Target Seat” olarak verilir.

---

> Ayrıca bütün bu işlemler örnek projede mevcut isterseniz örnek projeyi indirip kodları kopyalarsınız isterseniz bakıp nasıl yapıldığını görebilirsiniz

> Bu dökümanda anlatılandan daha fazlası var projede sadece herşeyi böyle detaylı anlatmak işleri karıştırabilir örnek projeyi inceleyebilir yada isterseniz bizimle discord sunucumuz üzerinden ulaşıp tartışabilirsiniz