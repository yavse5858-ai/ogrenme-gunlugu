# Bir Listedeki En Büyük Sayıyı Bulma

## Nerede karşılaştım?
Bilgisayar Mühendisliğine Giriş dersinin 7. haftasında algoritmalar ve akış şemaları konusunu işledik. Derste faktöriyel hesaplama örneğini gördük. Ben de farklı bir örnek olarak bir listedeki en büyük sayının nasıl bulunacağını ele aldım.

## Ne öğrendim?
Bir listedeki en büyük sayıyı bulmak için bütün sayıları sıralamaya gerek olmadığını öğrendim. İlk sayıyı en büyük sayı olarak kabul edip diğer sayılarla sırayla karşılaştırıyoruz. Daha büyük bir sayı bulduğumuzda elimizdeki değeri değiştiriyoruz. Listenin sonuna geldiğimizde en büyük sayıyı bulmuş oluyoruz.

## Örnek
```
Liste: 5, 12, 8, 20, 3

İlk olarak 5 en büyük sayı kabul edilir.
12 > 5 olduğu için en büyük sayı 12 olur.
8 < 12 olduğu için değişmez.
20 > 12 olduğu için en büyük sayı 20 olur.
3 < 20 olduğu için değişmez.

Sonuç: 20
```

## Kaynak
- İsmail Öztel, BSM 101 Bilgisayar Mühendisliğine Giriş, 7. Hafta - Algoritma ve Akış Şemaları, Sakarya Üniversitesi.
- [UMBC - An Example of an Algorithm](https://courses.cs.umbc.edu/undergraduate/201/fall05/lectures/intro/algorithmExample.shtml)
