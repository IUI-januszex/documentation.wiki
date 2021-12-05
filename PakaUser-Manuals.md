Wymagania: 
.NET 5.0,
PostgreSQL

Przed uruchomieniem:
W pliku paka-users\PakaUsers.Model\UserContext.cs zmienić wartości connectionString.
W PowerShell'u przejść do folderu PakaUsers.Model i wykonać polecenia:

dotnet ef migrations add MigrationName \
dotnet ef database update

Po uruchomieniu swagger dostępny pod adresem: https://localhost:5001/swagger/index.html