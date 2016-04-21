Witam. To jest dokumentacja projektu :) 
Pierwszą stroną jest UML klas, wraz z ich krótkim opisem. 
![](https://scontent-frt3-1.xx.fbcdn.net/hphotos-xpt1/v/t34.0-12/13045517_993192507425680_1425545447_n.png?oh=4dffe8dd6babc6a02feb69d6d86942f7&oe=571ACCE6)


**MainController** - główny kontroller odpowiedzialny za wszystko poza logowaniem się, rejestracją, oraz forum

**SecurityController, ForumController** - kontrolery odpowiedzialne za logowanie, rejestracje, oraz forum

**Movie Filters** - sortowanie, i filtrowanie wyników wyszukiwania filmów

**SeatsDao, ReservationDao, SeanceDao, TransactionsDao, UserDao, MOvieDao, CinemaHallDao, ThreadDao, PostDao** - klasy odpowiedzialne za połączenie z bazą danych. Posiadają takie funkcje jak "pobierz obiekt o takim a takim ID", "usuń taki i taki obiekt z bazy danych" itp ^^

**Post,Thread, User, Transaction, Séance, Reservation, Seats, Movie, CinemaHall** - klasy odpowiadające jednej krotce w bazie danych. User np. przechowuje informacje o loginie haśle mailu pojedynczego użytkownika. 

**Parser** - Interfejs zamieniający obiekt na przystępne do wysłania dane, i na odwrót

**CinemaHallParser ** - pozwala zamienić obiekty bazy danych na takie przedstawione w sposób który jest łatwo wysłać do frontendu. ( czyli np. umieszcza je w tablicy, albo HashMapie ). 

**CinemaHallFactory** - klasa budująca dane do wysłania na podstawie CinemaHallParser oraz CinemaHallDao.  



**1.**MainController

**2.**SecurityController, ForumController, Movie Filters

**3.**SeatsDao, ReservationDao, SeanceDao, TransactionsDao, UserDao, MOvieDao, CinemaHallDao, ThreadDao, PostDao

**4.**Post,Thread, User, Transaction, Séance, Reservation, Seats, Movie, CinemaHall

**5.**CinemaHallFactory, CinemaHallParser, Parser ( wszelkie inne parsery, oraz factorki ) 
