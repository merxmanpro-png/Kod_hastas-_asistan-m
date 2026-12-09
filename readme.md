Kod Yazarı:mert
# AKILLI GÜVENLİK KAPISI VE VERİ STANDARDİZASYONU

## Amacı:role göre kapının açılması veya açılmaması

# senaryo:yönetici ve personel rolleri olucaktır büyük harfle yazsa bile giriş yapıcaktır yönetici rolünde direk kapı açılır ama personelde dereceden geçilir 6 derece vardır 2'ye eşit ve altı dereceliler giriş yapamayacaktır 3'e eşit ve üstü dereceliler kapıdan geçebilcek cevap verirken ismi ile hitap edicek.

# Çözüm:
```python
print("-----akıllı güvenlik kapısı kontrol paneli-----")
isim=str(input("isminizi giriniz:"))
isim_temiz=isim.lower()
kullanıcı_rolü=str(input("rolünüzü seçiniz(yönetici/personel):"))
temiz_rol=kullanıcı_rolü.lower()
if temiz_rol=="yönetici":
    print(f"kapı açıldı hoşgeldiniz {isim_temiz}")
else:
    if temiz_rol=="personel":
        derece=int(input("derecenizi giriniz(1/2/3/4/5/6):"))
        if derece>=3 and derece<=6:
            print(f"kapı açıldı hoş geldiniz {isim_temiz}")
        elif derece>0 and derece<=2:
            print(f"yeterli yetkiye sahip değilsiniz {isim_temiz}")
        else:
            print("hata")
    else:
        print("hata")

