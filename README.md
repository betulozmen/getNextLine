# get_next_line

`get_next_line`, bir dosya tanımlayıcısından (`fd`) her çağrıldığında bir sonraki satırı döndürür. Çağrılar arasında veri sürekliliği için statik değişken kullanır; değişken uzunluktaki girdiyi yönetmek için dinamik bellek tahsisi yapar. `<stdio.h>` kullanılmadan, yalnızca `read` sistem çağrısıyla çalışır. Dosya bittiğinde `NULL` döner.

## Dosya Tanımlayıcısı (File Discriptor)

Dosya Tanımlayıcısı, işletim sisteminin açık bir dosyaya atadığı tam sayı değerdir. Dosya tanımlayıcı tablosu şu şekilde başlar:

| fd | Anlam |
|----|-------|
| `0` | Standart input |
| `1` | Standart output |
| `2` | Standart error |
| `3+` | `open()` ile açılan dosyalar |

## Statik Değişken

Statik Değişken, fonksiyon kapsam dışına çıktıktan sonra bile değerini korur ve yeniden başlatılmaz. `get_next_line` bunu kullanarak `\n` sonrası okunan fazla veriyi saklar ve bir sonraki çağrıda kaldığı yerden devam eder.

## Buffer 

`read` ile dosyadan veri okunurken kullanılan geçici bellek alanıdır. Her seferinde dosyanın tamamı okunmaz; `BUFFER_SIZE` kadar veri tampona alınır, işlenir ve gerekirse tekrar okunur. Bu, bellek kullanımını verimli kılar.

---

## Derleme

```bash
gcc  get_next_line.c get_next_line_utils.c main.c -o a.out
```

---

## Algoritma Görselleştirmesi

![getNextLine for each call](https://github.com/user-attachments/assets/ef904430-5e04-405d-88f7-bbef4d99133e)