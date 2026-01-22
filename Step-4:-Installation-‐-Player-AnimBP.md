## Installation – Player AnimBP (Animasyon Blueprint Karakter Kurulumu)

Bu bölümde oyuncunun Animasyon Blueprintine **Possessable System**’i ekliyoruz. Sadece gerekli component’leri ekleyip, blueprint tarafında çağırabileceğimiz node’ları hazır hale getireceğiz.

### 1) Karakterin Animasyon Blueprint’ini aç

1. Content Browser’dan **Player Animasyon Blueprint**’ini bul (ör: `ABP_Manny`).
2. Üzerine çift tıkla ve aç.

### 2) Animasyon blueprintin Event Blueprint Begin Play eventinden `Character Seat Handler` Componenti çağırıp bir değişkene kaydedelim

1. AnimBP Event Grap Paneline Sağ Tıklayın
2. Arama Bölümüne `Blueprint Begin Play` yazın ve çıkan eventi seçin
3. Karakterimizin referansını get edin ve Get Seat Link (Message) fonkiyonunu çağırın
4. Get Seat Link (Message) fonkiyonundan Seat Link Çıkışına sağ tıklayıp Promote To Variable Seçeneğine Tıklayın 
5. Son olarak aşşağıdaki resimdeki gibi görünmeli

<img width="800" height="200" alt="image" src="https://github.com/user-attachments/assets/7064b8e0-731e-4c7b-8225-fdc0a98aa95f" />


> Bu component; karakterin “oturdu mu / hangi mount’ta / hangi seat’te” bilgisini tutar ve çıkış/seat change gibi işlemlerde yardımcı olur.

### 3) Karakter tarafında kullanacağın hazır node’lar

Artık karakter blueprint’inde şu node’ları kullanabilirsin:

* **Is Seated**
  Karakter şu an bir mount üzerinde mi?
* **Request Exit**
  Oturuyorsa çıkış ister.

  * `bSkipExitExtras` = true yaparsan “quick exit” mantığına gider.
* **Change Seat**
  Aynı mount içindeki başka bir koltuğa geçmek için kullanılır.

  * Input: `TargetSeatId` (ör: `Driver`, `P1`, `P2`)

### 4) Önerilen basit kullanım (Input ile)

Karakter blueprint’inde (Event Graph):

#### “E” tuşu = Çık

1. `InputAction Interact (E)` gibi bir input event ekle.
2. `CharacterSeatHandler` referansından **Is Seated** çağır.
3. True ise → **Request Exit** çağır.

#### “1 / 2” tuşu = Koltuk değiştir

1. Örn: `1` basılınca → **Change Seat** (TargetSeatId: `"Driver"`)
2. Örn: `2` basılınca → **Change Seat** (TargetSeatId: `"P1"`)

> Not: `TargetSeatId` değerleri, mount üzerindeki seat component’lerinin `SeatId` alanıyla aynı olmalı.

---