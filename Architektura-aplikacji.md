## Główne cechy architektury  
Wzorzec: MVVM   
Typ aplikacji: UWP (Win Creators Update+)   
Struktura UI: Aplikacja składa się jedynie z głownego ekranu będącego "dashboardem" z widżetami. Każdy widżet oparty jest na UserControl **Widget** znajdującej się w CustomControls - która odpowiada za stworzenie wizualnego boxu na widżet.

## Struktura Plików
1. Głowne pliki widoków znajdują się standardowo w projekcie UWP w swoich odpowiadających folderach, tam również przetrzymywane są konwertery oraz assety graficzne
2. Każda kontrolka (poza Widget, który nie ma stanu) posiada swój odpowiadający ViewModel w projekcie ClassLibrary oraz testy dla tego ViewModelu w projekcie testów
3. Każdy ViewModel **OBOWIĄZKOWO** musi dziedziczyć po BaseViewModel, dostarcza to podstawową implementację PropertyChanged do aktualizacji bindingów, oraz wzór metod Initialize oraz Destroy, które są wywoływane podczas tworzenia kontrolek korzystających z modeli, aby pobrać dane z zewnętrznych źródeł i uruchomić integrację z serwisami
4. ViewModele mogą używać modeli danych przetrzymywanych w Models wewnątrz ClassLibrary oraz serwisów i modułów do komunikacji API wewnątrz odpowiednio Models oraz ApiModules (również wewnątrz ClassLibrary)
5. Serwisy oraz moduły API powinny być singletonami
6. Serwisy oraz moduły API powinny posiadać generyczny interfejs, który służy do ich mockowania podczas testów
7. Do testów używane jest manualne dependency injection zmockowanych serwisów/modułów API z pomocą biblioteki Moq