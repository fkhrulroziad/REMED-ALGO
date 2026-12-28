---
date: 2026-12-24T09:00:00+07:00
title: Java Annotations dan Java Regular Expressions
group: JAVA
sorts: 36
terms: "programing"
owner: Fakhrul Rozi Armadani
description: Rangkuman lengkap Java Annotations  dan Java Regular Expressions dalam bahasa Indonesia berdasarkan referensi W3Schools, mencakup pengertian, dan 5 contoh kodenya
---

## General
- Java Annotations adalah metadata tambahan yang dapat disisipkan ke dalam kode sumber Java menggunakan simbol @ (contoh: @Override, @Deprecated, @SuppressWarnings). Anotasi tidak mengubah jalannya logika program secara langsung, tetapi memberikan informasi kepada kompilator (compiler), alat bantu pengembangan (tools), atau framework saat kompilasi maupun runtime. Pada bahasa Java, anotasi umumnya digunakan untuk:
1. Memberikan peringatan atau pemeriksaan kesalahan saat kompilasi (misalnya memastikan penulisan override metode benar).
2. Menandai metode atau kelas yang sudah usang (deprecated) agar tidak lagi digunakan.
3. Menginstruksikan kompilator agar mengabaikan peringatan tertentu.
4. Menyediakan metadata untuk framework modern seperti Spring, Jakarta EE, dan JUnit.
- Regular Expression (RegEx) adalah urutan karakter yang membentuk sebuah pola pencarian (search pattern). Pola ini digunakan untuk mencari, mencocokkan, memvalidasi, atau mengganti teks di dalam sebuah string. Pada bahasa Java, dukungan RegEx disediakan secara bawaan melalui paket java.util.regex yang berisi tiga kelas utama:
1. Pattern: mendefinisikan pola pencarian yang sudah dikompilasi (compiled pattern).
2. Matcher: digunakan untuk mencari dan mencocokkan pola terhadap string masukan.
3. PatternSyntaxException: menandakan adanya kesalahan sintaks pada pola ekspresi reguler.
  
## Attribute
- Java Annotations
--- 
| Annotation | Description |
| --- | --- | 
| `@Override` | Menandai bahwa sebuah metode di *subclass* menimpa (*override*) metode dari *superclass*. Kompilator akan menampilkan *error* jika tanda tangan metode tidak cocok. |
| `@Deprecated` | Menandai bahwa metode, kelas, atau konstruktor sudah usang dan sebaiknya tidak digunakan lagi. Kompilator akan memberi peringatan saat elemen tersebut dipanggil. | 
| `@SuppressWarnings` | Meminta kompilator untuk menyembunyikan/mengabaikan peringatan (*warning*) tertentu pada kelas atau metode. |
| `@FunctionalInterface` | Menandai sebuah *interface* sebagai *functional interface* (hanya boleh memiliki tepat satu metode abstrak) agar cocok untuk ekspresi *lambda*. |
| `@SafeVarargs` | Menekan peringatan *unchecked* pada metode atau konstruktor yang menggunakan parameter *varargs* bertipe *generic*. |
| `@interface` | Kata kunci untuk mendefinisikan *custom annotation* (anotasi buatan sendiri) di dalam Java. |
| `@Retention` | *Meta-annotation* yang menentukan seberapa lama sebuah anotasi dipertahankan (`SOURCE`, `CLASS`, atau `RUNTIME`). |
| `@Target` | *Meta-annotation* yang membatasi di elemen kode mana sebuah anotasi boleh diterapkan (misalnya `TYPE`, `METHOD`, `FIELD`). |
---
- Regular Expression (RegEx)
---
1. Flags
Parameter (flag) dalam compile()metode tersebut mengubah cara pencarian dilakukan. Berikut beberapa di antaranya:
- Pattern.CASE_INSENSITIVE- Huruf besar dan kecil akan diabaikan saat melakukan pencarian.
- Pattern.LITERAL- Karakter khusus dalam pola tidak akan memiliki arti khusus dan akan diperlakukan sebagai karakter biasa saat melakukan pencarian.
- Pattern.UNICODE_CASE- Gunakan ini bersamaan dengan CASE_INSENSITIVEbendera untuk mengabaikan perbedaan huruf besar dan kecil di luar alfabet Inggris.
2. Regular Expression Patterns
Parameter pertama dari Pattern.compile()metode ini adalah pola. Ini menjelaskan apa yang sedang dicari. Tanda kurung digunakan untuk menemukan rentang karakter:
---
|Expression|Description|
|---|---|
|[abc]|Temukan satu karakter dari pilihan di dalam kurung|
|[^abc]|Temukan satu karakter yang TIDAK berada di antara tanda kurung|
|[0-9]|Temukan satu karakter dari rentang 0 hingga 9|
---
3. Metacharacters
Metakarakter adalah karakter yang memiliki makna khusus:
---
|Metacharacter|Description|
|---|---|
|||Temukan kecocokan untuk salah satu pola yang dipisahkan oleh |, seperti: cat|dog|fish|
|.|Temukan satu saja kemunculan karakter apa pun|
|^|Menemukan kecocokan di awal string, contohnya: ^Hello|
|$|Menemukan kecocokan di akhir string, contohnya: World$|
|\d|Temukan satu digit|
|\s|Temukan karakter spasi|
|\b|Find a match at the beginning of a word like this: \bWORD, or at the end of a word like this: WORD\b|
|\uxxxx|Temukan karakter Unicode yang ditentukan oleh angka heksadesimal xxxx|
---
4. Quantifiers
Kuantifikator menentukan kuantitas:
---
|Quantifier|Description|
|---|---|
|n+|Mencocokkan string apa pun yang mengandung setidaknya satu huruf n.|
|n*|Mencocokkan string apa pun yang berisi nol atau lebih kemunculan huruf n.|
|n?|Mencocokkan string apa pun yang berisi nol atau satu kemunculan n.|
|n{x}|Mencocokkan string apa pun yang memuat urutan sebanyak n karakter 'X'|
|n{x,y}|Mencocokkan string apa pun yang mengandung urutan n sebanyak X hingga Y kali|
|n{x,}|Mencocokkan string apa pun yang memuat urutan yang terdiri dari setidaknya X karakter 'n'|
---

## Example

Berikut ini adalah beberapa penerapan contoh code dari Java Annotations dan Regular Expressions

###  code snipet 1 (Java Annotations)
Menggunakan `@Deprecated` untuk menandai metode lama yang sebaiknya tidak digunakan lagi:

```
public class Main {
  @Deprecated
  static void oldMethod() {
    System.out.println("This method is deprecated.");
  }

  public static void main(String[] args) {
    oldMethod();
  }
}
```

###  code snipet 2 (Java Annotations)
Menggunakan `@SuppressWarnings` untuk menyembunyikan peringatan kompilator saat menggunakan koleksi tanpa tipe *generic* (*raw type*):

```
import java.util.ArrayList;

public class Main {
  @SuppressWarnings("unchecked")
  public static void main(String[] args) {
    ArrayList cars = new ArrayList();
    cars.add("Volvo");
    System.out.println(cars);
  }
}
```
###  code snipet 3 (Java Annotations)
Menggunakan `@FunctionalInterface` agar *interface* dijamin hanya memiliki satu metode abstrak dan dapat dipakai dengan ekspresi *lambda*:

```
@FunctionalInterface
interface Greeting {
  void sayHello(String name);
}

public class Main {
  public static void main(String[] args) {
    Greeting greet = (name) -> System.out.println("Hello, " + name);
    greet.sayHello("Ani");
  }
}
```

###  code snipet 4 (Regular Expression (RegEx))
Mencari dan menampilkan seluruh angka di dalam string menggunakan metakarakter `\\d+` dan `matcher.group()`:

```
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class Main {
  public static void main(String[] args) {
    Pattern pattern = Pattern.compile("\\d+");
    Matcher matcher = pattern.matcher("Order 123, Total 4500");

    while (matcher.find()) {
      System.out.println("Found number: " + matcher.group());
    }
  }
}
```

###  code snipet 5 (Regular Expression (RegEx))
Mengganti semua spasi berlebih menjadi satu spasi menggunakan metode bawaan `String.replaceAll()` yang menerima pola RegEx:

```
public class Main {
  public static void main(String[] args) {
    String text = "Belajar   Java    RegEx";
    String result = text.replaceAll("\\s+", " ");
    System.out.println(result);
  }
}
```

## Security and Privacy


## Technical Summary

## Spesifications

## Compability


## Reference
- Dart. (n.d.). dart:convert library. Dart API documentation. https://api.dart.dev/dart-convert/dart-convert-library.html
- W3Schools. (n.d.). Dart JSON. https://www.w3schools.com/dart/dart_json.php




