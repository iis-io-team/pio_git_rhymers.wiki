1. Uporządkuj aplikację demo RhymersDemo (znajdującą się w _src/test/java_) rozbijając metodę _main_. Utwórz metodę statyczną testRhymers przyjmującą jako argument fabrykę stosów. W tym celu użyj opcji _Refactor_ → _Extract Method_ na zawartości funkcji _main_ z pominięciem deklaracji lokalnej zmiennej _factory_. 
2. *Znajdź klasę, która nie musi być publiczna. Przeorganizuj projekt tak, aby usunąć plik zawierający tą klasę. 

***

3. Dokonaj walidacji projektu testami jednostkowymi. W razie potrzeby popraw testy i projekt.
4. *Popraw jakość kodu testów jednostkowych i napisz testy dla pozostałych klas projektu.

***

5. Naszkicuj diagram klas UML występujących w projekcie.
6. Wygeneruj automatycznie szkielet dokumentacji do wybranej klasy i jej metod (np. opcja _Source_ → _Generate Element Comment_)  oraz ją uzupełnij.

***

7. *Przejrzyj implementację pod kątem jakości. Jeżeli znajdziesz jakieś potencjalne miejsca, które można naprawić, dodaj notkę „TODO:” w komentarzach, np.: 
`// TODO: needs refactoring to the bridge pattern :)` 