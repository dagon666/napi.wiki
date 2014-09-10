# Testy automatyczne

**bashnapi** dostarczany jest z zestawem unit_testow oraz system testow kodu. Unit testy sa zaimplementowane uzywajac frameworka shunit2. Celem unit testow jest testowanie kazdej nowej funkcji tylko w jej kontekscie. Jezeli dodajesz nowa funkcje do skryptu dopisz rowniez unit testy dla niej.

System testy sa zaimplementowane w perlu przy uzyciu modulu Test::More. System testy weryfikuja dzialanie skryptu wykonujac prawdziwe zadania do serwera napiprojekt.pl.

Aby uniknac problemow zwiazanych z systemem operacyjnym calosc testow jest wykonywana w maszynie wirtualnej. Srodowisko wirtualne jest oparte o Vagrant i provisioner: puppet - ktory instaluje niezbedne pakiety i przygotowuje maszyne.

Testy sa wykonywane na kilku wersjach basha i kilku wersja awk ( w przypadku subotage'a )

TBC.