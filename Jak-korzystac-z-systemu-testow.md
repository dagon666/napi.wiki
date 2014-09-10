# Wymagania

Testy (zarówno unit jak i systemowe) uruchamiane są w maszynie wirtualnej - w celu wyeliminowania wszelakich problemow wynikających, ze środowiska. Maszyna wirtualna jest tworzona i konfigurowana automatycznie przy użyciu Vagrant'a. Oczywistym zatem jest, ze do ich uruchomienia musimy zainstalować Vagrant'a oraz wybrane środowisko wirtualne (VMware, Virtual Box, Qemu) wspierane przez Vagrant'a. 

System testów zakłada obecność template'a precise 32 (Ubuntu). Mozna go dodać następująco

	$ vagrant box add hashicorp/precise32

Vagrant instaluje wszystkie niezbędne pakiety oraz pobiera pliki testowe automatycznie. Pierwsze uruchomienie może potrwać bardzo długo, gdyż wymaga przygotowania maszyny wirtualnej (skompilowania wybranych wersji shella i odpowiednich kompilatorów, jak również pobrania i skonfigurowania niezbędnych pakietów).

# Uruchamianie

Testy uruchamiane są poleceniem ./run_tests.sh w katalogu tests/ projektu.

	$ tests/run_tests.sh [<unit|system>]

Domyslnie zostanie wykonany caly zestaw (unit oraz systemowe). Mozna sie ograniczy tylko do wybranych poprzez sprecyzowanie rodzaju testow w pierwszym argumencie:

* wykonaj tylko testy systemowe

`	$ tests/run_tests.sh system`

* wykonaj tylko unit testy

`	$ tests/run_tests.sh unit`