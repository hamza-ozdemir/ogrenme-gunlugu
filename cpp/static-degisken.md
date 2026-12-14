# C++'ta Static Yerel Değişkenler

## Nerede karşılaştım?

C++ programlama dilinde fonksiyonları öğrenirken normal yerel değişkenler ile 
static yerel değişkenler arasındaki farkı incelerken karşılaştım.

## Ne öğrendim?

Static yerel değişkenler, fonksiyon sona erdiğinde değerini kaybetmez. 
Fonksiyon tekrar çağrıldığında önceki değerini korur. 
İlk değer ataması yalnızca bir kez yapılır.

## Örnek
#include <iostream>
using namespace std;

void sayac()
{
    static int sayi = 0;
    sayi++;
    cout << sayi << endl;
}

int main()
{
  sayac();
  sayac();
  sayac();

   
  return 0;
}


Bu programın çıktısı:
1
2
3

# Kaynak
[Microsoft Learn – Depolama Sınıfları (C++)]([https://en.cppreference.com/w/cpp/language/storage_duration](https://learn.microsoft.com/tr-tr/cpp/cpp/storage-classes-cpp?view=msvc-180&utm_source=chatgpt.com))
