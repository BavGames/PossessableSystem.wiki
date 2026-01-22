## Installation – Player AnimBP (Animasyon Blueprint Karakter Kurulumu)

Bu bölümde oyuncunun Animasyon Blueprintine **Possessable System**’i ekliyoruz. Sadece gerekli component’leri ekleyip, blueprint tarafında çağırabileceğimiz node’ları hazır hale getireceğiz.

### 1) Karakterin Animasyon Blueprint’ini aç

1. Content Browser’dan **Player Animasyon Blueprint**’ini bul (ör: `ABP_Manny`).
2. Üzerine çift tıkla ve aç.

### 2) Animasyon blueprintin Event Blueprint Begin Play eventinden `Character Seat Handler` Componenti çağırıp bir değişkene kaydedelim

1. AnimBP Event Graph Paneline Sağ Tıklayın
2. Arama Bölümüne `Blueprint Begin Play` yazın ve çıkan eventi seçin
3. Karakterimizin referansını get edin ve Get Seat Link (Message) fonkiyonunu çağırın
4. Get Seat Link (Message) fonkiyonundan Seat Link Çıkışına sağ tıklayıp Promote To Variable Seçeneğine Tıklayın 
5. Son olarak aşağıdaki resimdeki gibi görünmeli

<img width="800" height="200" alt="image" src="https://github.com/user-attachments/assets/7064b8e0-731e-4c7b-8225-fdc0a98aa95f" />


> Artık Animasyon blueprintimize seat handleri ekledik

### 3) Seat Handler tarafında kullanacağın hazır node’lar

Artık AnimBP blueprint’inde şu node’ları kullanabilirsin:

* **Seat Fully Entered**
  Karakter şu an bir mount üzerinde mi?
* **Current Use Two HandIK**
  Karakterimizin Kolları Bindiğimiz aktörün herhangi bir yerine bağlanacakmı?

* **Two HandIK Index**
  Karakterimizin Kollarının bağlanacağı Koltuğa ait index

### 4) Önerilen basit kullanım

İlk başta karakterimizin bir koltuğa oturup oturmadığına dair bilgisini AnimBP içinde saklamamız gerekiyor bunun içinde `Evet Blueprint Update Animation` eventine Seat Handlerden `SeatFullyEntered` booleanını çağırıp kaydedelim aşağıdaki gibi görünmeli

<img width="800" height="300" alt="image" src="https://github.com/user-attachments/assets/196fe2a4-b6d2-466e-916a-13118607ad4e" />


> Artık Animasyon blueprintimiz Bir aktöre oturup oturmadığımızı bilecek

### 5) AnimBP Bone Ayarları (İsteğe bağlı)

Şimdi Karakterimizin kolları bindiğimiz actörün bir yerlerine bağlanacaksa bunun ile ilgili değişkenleri animasyon bluerintine tanımlamamız gerekecek öncelikler `BoneSettings` adında bir fonsiyon oluşturalım ve aşağıdaki görseldeki gibi değişkenlerimizi çağıralım 

<img width="800" height="392" alt="image" src="https://github.com/user-attachments/assets/dd17b242-1963-400a-87c9-a41eae656a4c" />

Kurduğumuz bu fonksiyonu `SeatFullyEntered` değişkeninin set edildiği kısma bağlayalım aşağıdaki görselde olduğu gibi  

<img width="800" height="237" alt="image" src="https://github.com/user-attachments/assets/3097def3-578f-4206-a844-d08775cad64f" />

