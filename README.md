Manchester City 2015/16 – Analiza sieci podań (Pass Networks)
![Manchester City Pass Networks](mancity_pass_networks_grid.png)

Opis projektu

Analiza ewolucji taktycznej i struktur podań Manchesteru City w przekroju 8 wybranych meczów Premier League (sezon 2015/16). Wizualizacja porównawcza 4x2 została wygenerowana w Pythonie na surowych danych zdarzeniowych (event data) i pokazuje średnie pozycje zawodników, główne korytarze rozegrania oraz wolumen podań.

Metodologia

1. Zakres czasowy: Pod uwagę brane są wyłącznie celne podania wykonane do momentu pierwszej zmiany w meczu (until the first substitution).
2. Pozycje zawodników: Współrzędne (x, y) każdego punktu oznaczają średnią pozycję wykonania celnych podań przez danego zawodnika wyjściowej jedenastki.
3. Wolumen i połączenia: Wielkość punktu odpowiada liczbie podań wykonanych przez zawodnika, a grubość linii oznacza częstotliwość wymiany piłki między konkretną parą graczy.

Główne wnioski taktyczne

• Centralne węzły dystrybucji: Fernandinho oraz Yaya Touré pełnią kluczową rolę łączników między linią obrony a ofensywną pomocą.
• Przeciążenie prawego sektora: W meczach przeciwko niżej ustawionym rywalom (np. Aston Villa, Everton) ciężar gry wyraźnie przesuwa się na prawą stronę (Bacary Sagna, Jesús Navas, Kevin De Bruyne).
• Wysokość bloku obronnego: Wyraźna różnica w ustawieniu linii obrony i kompaktowości zespołu w zależności od klasy rywala (wyższy pressing vs Aston Villa, głębsze ustawienie przeciwko Tottenhamowi i Arsenalowi).

Wykorzystane narzędzia i źródło danych

• Narzędzia: Python (pandas, numpy, matplotlib, mplsoccer, statsbombpy), Jupyter Notebook
• Źródło danych: StatsBomb Open Data (Premier League 2015/16)
