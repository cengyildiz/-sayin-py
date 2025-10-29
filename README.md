# -sayin-py
isimler = input("İsimleri virgülle yaz (örn: Yıldız, Taylan, haluk,): ")

liste = isimler.split(',')  
islem = lambda isim: "Sayın " + isim.upper()

sonuc = list(map(islem, liste))

print("Sonuç:", sonuc)
