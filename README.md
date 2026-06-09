# pd5402-projekt-CONT
Projekt przedstawia analizę jakości danych sekwencyjnych z wykorzystaniem narzędzia FastQC. Projekt został uruchomiony w kontenerze Docker.


## Opis działania
- Kontener FastQc analizuje pliki FASTQ
- Wynik zapisany został w pliku HTML
- Serwer nginx udostępnia wynik w przeglądarce


## Uruchomienie projektu
'''docker compose up --build'''

## Projekt działa w przeglądarce
![FastQC](CONT_projekt.png)


## Uwagi
W trakcie realizacji projektu dostosowano konfigurację ścieżki zapisu wyników, aby zapewnić poprawne działanie serwera nginx.


