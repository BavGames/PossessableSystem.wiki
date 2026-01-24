## Installation ‐ BlendSpaces

> Eğer sadece Idle animasyomumu kullanacaksanız blend spaces bölümünü boş bırakabilirsiniz

Koltuklar blend spaces desteklidir tabi burdaki blend spacesleri kullanmak zorunda değilsiniz sadece Idle animasyonunu kullanabilirsiniz 
Bazı actörler örnek (At, motor) gibi binilebilir actörlerde blend spaces biraz daha gerçekçilik katabilir sağa sola dönmede veya hızlanma yavaşlama gibi durumlarda karakterinizin actör üzerindeki hareketlerini ayarlamak için kullanılır 
İsterseniz Blend Spaces1D veya Blend Spaces3D kullanabilirsiniz Koltuktaki blend spaces ikisinide destekler eğer Blend Spaces3D kullanacaksanız rotasyonu actörün içinden göndermeniz gerekiyor ben aşağıda örnek rotasyon göndermeyi aşağıda gösteriyorum siz projenizdeki actöre göre istediğiniz rotasyonu gönderebilirsiniz

<img width="800" height="120" alt="image" src="https://github.com/user-attachments/assets/d204c723-7726-4e48-bc76-ff35041a9ce2" />


## Installation

1. Open the Blueprint class of the actor you want to configure.
2. From the top menu, click **Class Settings**.
3. In the **Interfaces** section, click **Add**.
4. Search for **BPI_AnimBoneSettings** and select the interface.

<img width="800" height="198" alt="image" src="https://github.com/user-attachments/assets/fc1a33f6-401c-4e5f-8865-de16452980f4" />

---

After adding BPI_AnimBoneSettings, a new function named **Get Mounted Rotate** will appear under the Interfaces section. Open this function.

<img width="800" height="149" alt="image" src="https://github.com/user-attachments/assets/b5201ab4-ec36-4908-858d-4219166c4838" />

---

Burda gönderdiğiniz rotasyon blend spacese otomatik işlenecektir ben örnek actörün hızına göre rotasyonu gönderiyorum aşağıdaki resimdeki gibi yapabilirsiniz

<img width="800" height="300" alt="image" src="https://github.com/user-attachments/assets/bb4c0118-4712-4c68-89a5-11d8386add41" />

---

Yukardaki ayarlara göre öernek BlendSpaces 3D Ayarları

<img width="800" height="626" alt="image" src="https://github.com/user-attachments/assets/773348d6-0959-4a45-9715-1837d91cbb82" />

Animasyon düzeni

<img width="800" height="441" alt="image" src="https://github.com/user-attachments/assets/712e27d3-a4e0-4eff-b5e6-92e9969f33ce" />
