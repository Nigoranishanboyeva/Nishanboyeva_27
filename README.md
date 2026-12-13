# Nishanboyeva_27
1. Sikl tanasi necha marta bajariladi?

Sikl

Hisoblagich qiymatlari

Takrorlar

For i = 1 to 10

1, 2, …, 10

10 marta

For i = 0 to 10

0, 1, …, 10

11 marta

For i = 5 to 5

5

1 marta

For i = 2 to 20, qadam 2

2, 4, …, 20

10 marta

For i = 10 to 1, kamayuvchi

10, 9, …, 1

10 marta

i = 1 → While i <= 3 → i = i + 1

1, 2, 3

3 marta

2. Tushunchalar va misollar

Tushuncha

Tushuntirish va misol

Sikl

Sikl bir xil amallarni takrorlaydi, masalan, For yordamida 1 dan 10 gacha sanaymiz.

Sikl tanasi

Sikl ichida har safar bajariladigan amallar uning tanasi deyiladi, masalan, Output i va i = i + 1.

Hisoblagich

Hisoblagich takrorlarni sanaydi, masalan, i = i + 1 har safar i ni bittaga oshiradi.

To‘xtash sharti

Sikl qachon tugashini belgilaydi, masalan, While i <= 3 sikli i = 4 bo‘lganda to‘xtaydi.

Cheksiz sikl

Shart doim rost bo‘lsa, sikl tugamaydi, masalan, i = 1 bo‘lib, While i <= 5 ichida i o‘zgarmasa, 1 tinmay chiqadi.

3. Juft sonlar

Kutilgan natija

Sinov natijasi

Soni

2 4 6 8 10 12 14 16 18 20

2 4 6 8 10 12 14 16 18 20

10 ta

For siklida i 2 dan boshlanadi va har safar 2 ga oshadi. Sonlar konsolda alohida satrlarda chiqadi.

Qadam 1 bo‘lsa, For i = 1 to 20 ichiga If i mod 2 = 0 shartini qo‘yaman. Qoldiq nol bo‘lganda Output i bajariladi.

Sikllarni sinash va xatolarni topish

4. Yig‘indi

n

Kutilgan yig‘indi

Sinov natijasi

4

10

10

10

55

55

100

5050

5050

1

1

1

Boshida hali hech qanday son qo‘shilmagan, shuning uchun s = 0 deb olaman. Aks holda, birinchi s = s + i amalida s ning qiymati berilmagani uchun xato yuz beradi.

5. Teskari sanoq

n

Kutilgan natija

Sinov natijasi

5

5 4 3 2 1 Start!

5 4 3 2 1 Start!

3

3 2 1 Start!

3 2 1 Start!

1

1 Start!

1 Start!

While siklini tanladim, chunki i >= 1 sharti bilan qachon to‘xtash aniq ko‘rinadi. Har safar i ni 1 ga kamaytiraman. Sikl tugagach, “Start!” bir marta chiqadi.

6. Ijrochi jadvali

i

p (oldin)

p (keyin)

1

1

2

2

2

4

3

4

8

4

8

16

5

16

32

Konsolda 32 chiqadi. Dastur 1 ni besh marta 2 ga ko‘paytiradi va 2⁵ = 32 ni hisoblaydi.

7. Xato-detektiv

№

Xato turi va sababi

To‘g‘ri yozilishi

a

Cheksiz sikl. i o‘zgarmaydi.

i = 1 → While i <= 5 ichida avval Output i, keyin i = i + 1.

b

Boshlang‘ich qiymat berilmagan. s ni o‘qishda xato chiqadi.

s = 0 → For i = 1 to 3 ichida s = s + i. Yakuniy yig‘indi 6.

c

Chegara xatosi. i < 5 bo‘lsa, 5 chiqmaydi.

i = 1 → While i <= 5 ichida Output i va i = i + 1.

d

Sanash xatosi. 0 dan 10 gacha 11 ta qiymat bor.

For i = 1 to 10 ichida Output "*". Shunda 10 ta yulduzcha chiqadi.
