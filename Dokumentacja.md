# Projekt TKOM - język z jednostkami

## Funkcjonalność języka
Język ten będzie służył do prostych obliczeń wartości fizycznych z uwzględnieniem niektórych jednostek układu SI poszerzonych o kilka jednostek pochodnych układu SI. Język będzie umożliwiał podstawowe matematyczne operacje na wartościach całkowitych, będzie zawierał operatory dodawania, odejmowania, mnożenia i dzielenia wraz z ich priorytetami wykonywania działań. Język będzie również dawał możliwość przypisania wartości do zmiennych oraz operacje na tych zmiennych a także operacje łączone między zmiennymi i stałymi. Zaimplementowana zostanie również instrukcja warunkowa if oraz pętla while. Będzie również można definiować oraz wywoływać własne funkcje zwracające pewną wartość. Definiowanie jednostek będzie się odbywało za pomocą symboli [] , gdzie jednostka będzie się znajdowała wewnątrz nawiasów kwadratowych. Po wykonaniu obliczenia, wynik będzie posiadał wynikową jednostkę np. jeśli pomnożymy wartości o jednostce [m] oraz jednostce [kg] to wynikowa wartość będzie miała jednostkę [m*kg]. 

### Dodatkowe uwagi
* nazwy funkcji muszą rozpoczynać się znakiem _
* jeśli chcemy używać liczb bez jednostek musimy nadać im pustą jednostkę [] np. x=2[];
* priorytety operatorów * oraz / są wyższe niż + - 
* każda funkcja musi na końcu zawierać napis 'return var;' gdzie przez var rozumiemy zmienną którą chcemy zwrócić
* nie wolno zwracać wyrażeń wewnątrz funkcji, wyrażenie musi najpierw zostać przypisane do zmiennej, która chcemy zwrócić
* funkcje nie mają dostępu do zmiennych spoza funkcji, tylko do swoich argumentów
* wewnątrz funkcji można wywoływać inne funkcje
* został wprowadzony mechanizm zamieniający jednostki podstawowe układu SI na jednostki pochodne jeśli to możliwe (np. [kg*m/s/s]==[N] )

## Przykładowe użycie
> func _multpl(f1, f2){

>      result = f1*f2;

>      return result;

> }

> i=5[];

> mass=5[kg];

> vel=20[m]/2[s]; //vel ma wartość 10[m/s]

> time=2[s];

> acc=vel/time; //acc ma wartość 5[m/s/s]

> while(i>0[]){

>      force=_multpl(mass,acc); //force ma wartość kolejno 25[N], 20[N]…

>      i=i-1[];

>      acc=acc-1[m/s/s];

> }

## Interpretacja jednostek
Jednostki są zapisywane w formie ciągu podstawowych jednostek wraz ze znakami * oraz /. Jeśli podzielimy sobie jednostkę na licznik i mianownik (gdzie zarówno licznik jak i mianownik składa się z iloczynu wielu jednostek) to złożoną jednostkę możemy interpretować jako:
* pierwsza występująca jednostka jest w liczniku
* każda następna jednostka występująca po znaku * jest w liczniku
* każda następna jednostka występująca po znaku / jest w mianowniku

Pozwala nam to zapisywać złożone jednostki w taki sposób, że np zapis [kg*m/s/s] oznacza (kg*m)/(s*s). Wszystkie znaki poprzedzone / są w mianowniku a pozostałe w liczniku. 

## Wykonanie programu
Tekst zawierający kod do wykonania należy zapisać w pliku .txt a następnie podać nazwę do pliku (plus ewentualną ścieżkę) jako argument wykonania programu. Po wykonaniu kodu, na ekranie zostaną wypisane wszystkie zmienne użyte w programie wraz z ich wartościami.
W szczególności dla przykładu kodu podanego powyżej, wynikiem działania programu będzie wypisanie:

`[{acc=0[m/s/s], mass=5[kg], i=0[], force=5[N], time=2[s], vel=10[m/s]}]`


## Gramatyka języka
`<program>::=<statements>`

`<statements>::=<statement>|<statements><statement>`

`<statement>::=<if_statement>|<while_statement>|<simple_statement>|<print_statement>`

`<if_statement>::=’if(‘<log_expression>’){‘<statements>’}’`

`<while_statement>::=’while(‘<log_expression>’){‘<statements>’}’`

`<string>::=<print_char>|<string><print_char>`

`<simple_statement>::=<var_assign>’;’`

`<var_assign>::=<name>’=’<expression>`

`<expression>::=<simple_expression>|<expression><sum_op><simple_expression>`

`<simple_expression>::=<factor>|<simple_expression><mltpl_op><factor>`

`<factor>::=<const>|<variable>|<func_call>`

`<sum_op>::=’+’ | ‘-‘`

`<mltpl_op>::=’*’ | ‘/’`

`log_expression>::=<and_log_expression>|<and_log_expression>’or’<log_expression>`

`<and_log_expression>::=<log_factor>|<log_factor>’and’<simple_log_expression>`

`<log_factor>::=’1[]’|’0[]’|<expression><log_op><expression>`

`<log_op>::=’==’|’>’|’<’|’<=’|’>=’`

`<func_call>::=_<name>’(‘<arguments>’);’`

`<arguments>::=<argument>|<argument>’,’<arguments>`

`<argument>::=<variable>|<const>`

`<func_decl>::=’func’_<name>’(‘<arguments_dec>’){‘<statements><return_statement>’}’`

`<return_statement>::=’return’<name>’;’`

`<arguments_dec>::=<variable>|<variable>’,’<arguments_dec>`

`<variable>::=<name>`

`<name>::=<character><name>`

`<character>::=’_’|’a-z’|’A-Z’|’0-9’`

`<const>::=<number_value>`

`<number_value>::=<number>’[‘<unit>’]’|<number>`

`<unit>::=<basic_unit>|<basic_unit><unit_op><unit>`

`<unit_op>::=’*’|’/’`

`<basic_unit>::=’m’|’kg’|’s’|’A’|’K’|’W’|’N’|’Hz’|’J’|’C’|’V’`

`<number>::=<digit_seq>`

`<digit_seq>::=<zero>|<non_zero_digit><digit_seq>`

`<non_zero_digit>::=’1’|’2’|’3’|’4’|’5’|’6’|’7’|’8’|’9’`

`<zero>::=’0’`