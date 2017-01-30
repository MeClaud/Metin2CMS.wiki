## Editarea cerințelor de înregistrare
Cerințele pentru numele contului, parolă și restul datelor cerute la înregistrare pot fi modificate din fișierul register.php, aflat în directorul pages. Se pot modifica foarte ușor următoarele lucruri:
* Lungimea minimă pentru numele contului
* Lungimea minimă pentru parolă
* Lungimea minimă pentru nume

### 1. Lungimea minimă pentru numele contului
În fișierul register.php, căutați linia 19. În continuare ve-ți avea următorul cod:
```php
if (strlen($username) <= 7) {
	$errors++;
	error('Usernameul este prea scurt!');
}
```
Aici putem observa condiția ` strlen($username) <= 7 `. Numărul 7 reprezintă numărul minim de caractere necesar.

### 2. Lungimea minimă pentru parolă
Ei bine această condiție se modifică la fel de ușor ca și cea anterioară. De această dată căutați linia 23. Aici ve-ți găsi următoarea condiție: `strlen($password) <= 7`. La fel, numărul 7 reprezintă numărul minim de caractere pe care parola trebuie să o aibă.

### 3. Lungimea minimă pentru nume
Exact ca și la celelalte, căutați linia 31, unde ve-ți găsi condiția `strlen($rlname) <= 2`. Aici numărul 2 reprezintă numarul minim de caractere pe care numele introdus trebuie să îl aibă.

### Extra
Puteți adăuga condiții noi, pentru a vă personaliza cerințele după propriul plac. Un tutorial amănunțit puteți găsi [aici](http://php.net/manual/ro/control-structures.if.php).

Mulțumesc \<Hysteria Metin2\> (din păcate nu-ți cunosc numele) pentru feedback!