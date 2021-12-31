# Uwagi ogólne
1. Dobór kolumn w widokach `index.blade.php` (widoki tabelaryczne) jest wyborem subiektywnym - trudno w elegancki sposób zmieścić wszystkie dane w jednym wierszu. Poza tym, przedstawianie zbyt wielu danych jest męczące dla użytkownika. Stąd w `index.blade.php` znajdują się takie kolumny po których albo można wyszukiwać dane korzystając z wyszukiwarki, albo zdaniem autorów wnoszą jakieś istotne informacje przy przeszukiwaniu. Aby poznać szczegóły należy użyć widoku `show.blade.php` (przycisk `Pokaż`).
2. Aby nieco bardziej zbliżyć projektowany system do realnego systemu oraz trochę urozmaicić system założono, że kolumny typu `Date` przechowujące datę operacji / datę rozpoczęcia czegokolwiek, będą uzupełniane automatycznie z użyciem funkcji `Carbon::now()` oraz nie będą modyfikowalne. Tak naprawdę istnieje znacznie więcej kolumn, których modyfikacja mija się z celem - np. pozwalanie na modyfikację nadawcy i odbiorcy przelewu. Jednak z obawy na zarzut nadużywania wyjątku w opisie projektu (tj. parafrazując: "aplikacja powinna obsługiwać cały schemat, niedopuszczalna jest sytuacja, w której modyfikacja pewnych danych musiałaby się odbyć z wykorzystaniem polecenia SQL, chyba że zostanie przedstawione to w uzasadnieniu.") autorzy woleli pozostawić większą swobodę.
3. Podejście usuwania kluczy obcych - w związku z tym, że na schemacie związków encji oznaczono relacje między tabelami jako wymagane po stronie "wiele" (z wyjątkiem jednej) klucze obce nie mogą być null. W związku tym, aby określić zachowanie rekordu-dziecka przy usuwaniu rekordu-rodzica pozostają dwie opcje: usuwanie kaskadowe `ON DELETE CASCADE` albo sprawdzenie czy rekordy można usunąć i w ostateczności poinformować użytkownika, że najpierw należy usunąć rekordy-dzieci. Żeby niepotrzebnie nie komplikować systemu i tworzyć swoistego łańcucha (aby usunąć to, najpierw usuń to, ale żeby usunąć to musisz najpierw usunąć to...) zdecydowano się na usuwanie kaskadowe.  

# Uwagi odnośnie do relacji

## Adres (Address)

Relacja ta nie posiada własnego widoku ani kontrolera. Rekordy są dodawane oraz edytowane w kontrolerze `CustomerController`, w jednej transakcji z dodawaniem oraz modyfikowaniem danych w relacji `Customer`. Rekordy są usuwane automatycznie przy usuwaniu rekordu z relacji `Customer` poprzez procedurę wyzwalaną (patrz relacja `Customer` w tym opisie bądź bezpośrednio w kodzie - migracja `create_customers_table`).

## Klient (Customer)
Założono, że nie można modyfikować typu (indywidualny/biznesowy) już utworzonego klienta.
Warto też zwrócić uwagę na migrację tej relacji: `create_customers_table`. Znajdują się tam dwa dodatkowe polecenia. Pierwsze nakłada ograniczenie na typ klienta.

    ALTER TABLE Customer ADD CONSTRAINT chk_customer_kind CHECK (customer_kind IN ('indywidualny','biznesowy') );
Drugie to procedura wyzwalana usuwająca odpowiedni rekord z relacji `Address` zawierający adres usuwanego klienta.

      DROP TRIGGER IF EXISTS delete_address;
      CREATE TRIGGER delete_address AFTER DELETE ON Customer
      FOR EACH ROW
      BEGIN
          DELETE FROM Address WHERE id = OLD.address_id;
      END;

## Rachunek (Account)
Założono, że saldo przy dodawaniu nowego rachunku wynosi 0. Ponadto kolumna współwłaściciel może być null (jako jedyny klucz obcy w całym schemacie!)

# Funkcja
Definicję funkcji można znaleźć w migracji `create_accounts_table` oraz użyć na podstronie `Rachunki`. 

    DROP FUNCTION IF EXISTS account_report;
    CREATE FUNCTION account_report()
    RETURNS DECIMAL(19,2)
    BEGIN
        DECLARE varSum DECIMAL(19,4);
        SET varSum = 0;
        SET varSum = (SELECT COALESCE(SUM(balance), 0) FROM Account);
        RETURN ROUND(varSum, 2);
    END;
Funkcja zwraca sumę sald wszystkich rachunków w banku. Jej wywołanie następuje z wykorzystaniem Fetch API (JSON Request-Response), a więc nie wymaga przeładowania strony.

# Procedura
Definicję procedury można znaleźć w migracji `create_transfers_table` oraz użyć na podstronie `Przelewy`.

    DROP PROCEDURE IF EXISTS transfer_report;
    CREATE PROCEDURE transfer_report(IN varDate DATE)
    BEGIN
        SELECT name,
        (SELECT ROUND(COALESCE(SUM(amount), 0), 2) FROM Transfer WHERE transfer_type_id = tt.id AND transfer_date = varDate) as total,
        (SELECT COUNT(*) FROM Transfer WHERE transfer_type_id = tt.id AND transfer_date = varDate) as number
        FROM TransferType tt;
    END;
Dla podanego przez użytkownika dnia, generuje ona raport przelewów - pokazuję sumę oraz liczbę wykonanych przelewów z podziałem na rodzaj przelewu. Jej wywołanie następuje z wykorzystaniem Fetch API (JSON Request-Response), a więc nie wymaga przeładowania strony.

# Wyszukiwanie danych oraz indeksy
Wyszukiwanie jest możliwe dla każdej relacji na podstronach z widokiem tabelarycznym (`index.blade.php`) na podzbiorze (a więc nie wszystkich) widocznych kolumn. Niektórym z tych kolumn nadano indeksy bądź indeksy unique. Po których kolumnach można szukać? Jest to dość intuicyjne choć użytkownik możne znaleźć te informacje w wyszukiwarce jako placeholder. Które kolumny mają indeksy? Odsyłam do migracji bądź phpMyAdmin.