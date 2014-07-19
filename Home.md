# O skrypcie

**napi.sh** to pierwszy klient [napiprojekt.pl](http://napiprojekt.pl) napisany w bashu. Celem projektu bylo stworzenie prostego narzedzia dla bardzo ograniczonych systemow (dyski NAS QNAP, Synology, routery OpenWRT, streamery Popcorn etc), inspiracja byl skrypt [pynapi.py](https://github.com/pld-linux/pynapi).

**napi.sh** jest rozpowszechniany wraz z automatycznym konwerterem formatow napisow **subotage.sh** - powstalym specjalnie na uzytki napi.sh. Funkcjonalna struktura **subotage.sh** opiera sie o bash'a, do przetwarzania tekstu wykorzystywany jest awk.

# Instalacja

Skrypt od wersji 1.3.1 wymaga instalacji przy uzyciu install.sh (instalacja automatyczna). Mozliwa jest rowniez instalacja reczna - aczkolwiek nie jest zalecana.

## Automatyczna

Skorzystaj ze skryptu install.sh aby zainstalowa napi i subotage. Domyslnie skrypt probuje umiescic napi i subotage w /usr/bin a wspolne biblioteki w /usr/share/napi. Jezeli te sciezki nie sa dostepne do zapisu skrypt zwroci blad. W takiej sytuacji trzeba okreslic sciezki recznie korzystajac z opcji --bindir oraz shareddir.

Przyklad instalacji do sciezek innych niz domyslne (**zawsze uzywaj sciezek absolutnych - nigdy relatywnych**)

	`$ install.sh --bindir /bin --shareddir /shared`
	- zainstaluje napi.sh & subotage.sh w /bin oraz napi_common.sh w /shared/napi
albo
	`$ install.sh --shareddir /my/custom/directory`
	- zainstaluje napi.sh & subotage.sh w /usr/bin (domyslna sciezka) oraz napi_common.sh w /my/custom/directory/napi

## Reczna

napi.sh & subotage.sh dziela wspolny kod z biblioteki napi_common.sh, przez co oba skrypty musza wiedziec gdzie szukac tej biblioteki. Jezeli z jakichs powodow nie mozesz uzyc instalatora automatycznego, mozesz zainstalowac skrypty recznie w nastepujacy sposob (przyklad instalacji plikow wykonywalnych w /usr/bin oraz biblioteki w /usr/share/napi):

1. Wyedytuj sciezke do napi_common.sh w napi.sh & subotage.sh:

Znajdz zmienna NAPI_COMMON_PATH

    `38	
    39	# verify presence of the napi_common library
    40	declare -r NAPI_COMMON_PATH=`

.. i ustaw jej wartosc jako: "/usr/shared/napi"

    `38	
    39	# verify presence of the napi_common library
    40	declare -r NAPI_COMMON_PATH="/usr/shared/napi"`

2. Skopiuj napi.sh & subotage.sh do /usr/bin:

	`$ cp -v napi.sh subotage.sh /usr/bin``

3. Utworz katalog /usr/shared/napi oraz skopiuj do niego biblioteke napi_common.sh

	`$ mkdir -p /usr/shared/napi
	$ cp -v napi_common.sh /usr/shared/napi`

Skrypt w tym momencie zostal zainstalowany. Jezeli wywolujac napi.sh --help widzisz tekst pomocy to znaczy, ze wszystko jest ok.