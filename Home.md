# Python
## Table of Content:

01. Introduction
    - a. Summary
    - b. Getting started
    - c. Road map
02. Objectives
    - a. Know
    - b. Understand
    - c. Do
    - d. Certification
03. Requirements
    - a. Prerequisites
    - b. Tools
05. Syntax & Grammar
    - a. Anatomy
    - b. Style guide
    - c. Comment
06. Variable & Constant
    - a. Declare
    - b. Scope
07. Input
    - a. String
    - b. Integer
08. Data Types
    - a. Primitive 
    - b. Non Primitive
    - c. Conversion
09. Operator
    - a. Arithmetic
    - b. Comparisons
    - c. Logical
10. Conditional
    - a. if
    - b. elif
    - c. else
11. Loop
    - a. while
    - b. for
12. Function
13. Debugging
14. OOP
    - a. Class
15. Readability
16. Functionality
17. Performance
18. Security
19. Accessibility
20. Framework
21. Project
22. Certification
23. References

## Introduction
1. ### Summary
2. ### Getting Started
3. ### Road Map

## Objectives
1. ### Know
2. ### Understand
3. ### Do
4. ### Certification
## Requirements
1. ### Prerequisites
2. ### Tools
    - __Visual Studio Code__
    - __Install Python__
    - __Install Pip__
    - __Install Github__
    - __Install Homebrew (Mac)__
    - __Install Cmder (Win)__  
    link: https://cmder.net/
## Code Style Guide
## Syntax and Grammar
## Operators
- ### Arithmatic
    - __Penjumlahan__   
    Gunakan tanda tambah `+` untuk penjumlahan.
    Penjumlahan bisa digunakan untuk string, integer, dan float.
        1. __String__  
        Penjumlahan __*String*__ dengan tanda `+` tidak akan menciptakan spasi diantara kedua string.    

            ```python
            nama_depan = 'Kresna '  #string
            nama_belakang = 'Jenie' #string

            nama = (nama_depan + nama_belakang) # string + string
            print(nama)
            ```

            Output:
            > Kresna Jenie  
        
        2. __Integer__  
        Penjumlahan __*Integer*__ dengan tanda `+` akan menjumlahkan angka yang diberikan

            ```python
            x = 20  #integer
            y = 15  #integer

            z = (x + y) # integer + integer
            print(z)
            ```

            Output:
            > 35  

            Jika ada __*Integer*__ yang ingin dijadikan string bisa memakai `str()`

            ```python
            x = 20  #integer
            y = 15  #integer

            z = (str(x) + str(y)) # string + string
            print(z)
            ```

            Output:
            > 2015
        3. __Float__  
            Penjumlahan __*Float*__ dengan __*Float*__ dengan tanda `+` akan menghasilkan __*Float*__

            ```python
            x = 20.2    #float
            y = 15.3    #float
            z = (x + y) # float + float
            print(z)    #35.5 => menjadi float
            ```
            
            Output: 
            > 35.5

            Penjumlahan __*Float*__ dengan __*Integer*__ dengan tanda `+` akan menghasilkan __*Float*__

            ```python
            x = 20.2        #float
            y = 15          #integer
            z = (x + y)     # float + integer
            print(z)        #35.2 => jadi float
            ```
            Output: 
            > 35.2

        4. __Campuran__  
            Untuk mengembalikan hasil yang terdiri dari berbagai tipe dapat dilakukan juga dengan tanda `+`.

            ```python
            nama = "Kresna" #string
            umur = 15       #integer
            uang = 15500.5

            print(nama + " yang berumur " + umur + ", mempunyai uang " + uang)
            ```

            Output:
            > Kresna yang berumur 15, mempunyai uang 15500.5

            Namun, dengan cara ini tipe __*Integer*__ dan __*Float*__ harus dijadikan __*String*__ dengan `str()`.  
            
            Agar lebih mudah bisa menggunakan `%`

            ```python
            nama = "Kresna" #string
            umur = 15       #integer
            uang = 15500.5

            print("%s yang berumur %d, mempunyai uang %r" % (nama, umur, uang))
            ```

            Output:
            > Kresna yang berumur 15, mempunyai uang 15500.5

            | Symbol | Type    |
            |--------|---------|
            | %s     | String  |
            | %d     | Integer |
            | %r     | Float   |

    - __Pengurangan__  
        Gunakan tanda `-` untuk pengurangan. Pengurangan dapat dilakukan untuk __*Integer*__ dan __*Float*__
        1. __Integer__  
            ```python
            x = 20      #integer
            y = 15      #integer

            z = x - y   # integer + integer
            print(z)
            ```

            Output:
            > 5

        2. __Float__  

            ```python
            x = 20.4  #float
            y = 15.5  #float

            z = x - y # float + float
            print(z)
            ```

            Output:
            > 4.9

        3. __Campuran__

            ```python
            x = 20      #integer
            y = 15.5    #float

            z = x - y   # integer + float
            print(z)    #float
            ```

            Output:
            > 4.5
        
    - __Perkalian__  
    Gunakan tanda `*` untuk perkalian. Perkalian dapat digunakan untuk __*String*__, __*Integer*__, dan __*Float*__

        1. __String__  
        Saat ada __*String*__ seperti `nama = "Kresna"` dan nama itu dikalikan `print(nama * 5)`, maka nama itu akan diulang lima kali.

            ```python
            nama = 'Kresna' #string

            print(nama * 5)
            ```

            Output:
            > KresnaKresnaKresnaKresnaKresna
        
        2. __Integer__

            ```python
            x = 4   #integer
            y = 3   #integer
            print(x * y) #12 => akan menjadi integer
            ```
            Output:
            > 12

        3. __Float__

            ```python
            x = 4.3     #float
            y = 3.4     #float
            print(x * y)  #14.62 => akan menjadi float
            ```

            Output:
            > 14.62
        
        4. __Campuran__  
            __*Integer*__ saat dikalikan dengan  __*Float*__ akan menjadi __*Float*__.

            ```python
            x = 4.2     #float
            y = 3       #integer
            print(x * y)  #12.6 => akan menjadi float
            ```

            Output:
            > 12.6

    - __Pembagian__  
        Gunakan tanda `/` untuk perkalian. Perkalian dapat digunakan untuk __*Integer*__ dan __*Float*__

        1. __Integer__  
            Pembagian __*Integer*__ yang tidak habis akan berubah tipe menjadi float

            ```python
            x = 4   #integer
            y = 3   #integer
            print(x * y) #1.3333 => akan menjadi float
            ```
            Output:
            > 1.33333333

            Jika hasil yang diberikan ingin dijadikan __*Integer*__ maka bisa memakai `int()`

            ```python
            x = 4   #integer
            y = 3   #integer
            print(int(x * y)) #1 => akan menjadi integer
            ```
            Output:
            > 1

        2. __Float__  
            Hasil pembagian __*Float*__  akan tetap menjadi tipe __*Float*__
            ```python
            x = 4.3     #float
            y = 3.4     #float
            print(x / y)  #1,2647058824 => akan menjadi float
            ```

            Output:
            > 1,2647058824

- ### Comparison
- ### Logical

## Debugging


## Function
## OOP




## Certification
## Project
## References
