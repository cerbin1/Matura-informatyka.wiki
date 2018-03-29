Podstawowa klasyfikacja grafiki komputerowej wyróżnia jej dwa rodzaje:

 - grafika rastrowa – obraz budowany jest z prostokątnej siatki punktów (pikseli).  Najważniejsze formaty plików to: Bitmap, OpenRaster, ICO (Microsoft file format). Formaty takie jak JPEG, TIFF, PNG oraz GIF także przechowują obraz według koncepcji rastrowej, natomiast dodatkowo pojawia się w tych formatach kompresja. Najważniejsze edytory graficzne: Photoshop, MS Paint oraz GIMP.

 - grafika wektorowa - jest rozszerzeniem grafiki rastrowej. Stosuje ona prymitywy graficzne takie jak: punkty, linie, krzywe oraz kształty lub wieloboki do przedstawienia obrazów w grafice komputerowej. Wszystkie te prymitywy graficzne bazują na równaniach matematycznych. Podstawowym standardem grafiki wektorowej jest SVG. Podstawowe edytory graficzne: CorelDRAW, Adobe Illustrator, oraz Inkscape.
Typy prymitywów najczęściej używane w grafice wektorowej:
- linie i polilinie,
- poligony,
- okręgi i elipsy,
- krzywe Béziera,
- bezigony,
- tekst np. TrueType, gdzie każda litera jest utworzona w oparciu o krzywe Bezier’a.

Rasteryzacja jest to czynność polegająca na konwersji obrazu opisanego w formie wektorowej na obraz rastrowy (piksele lub kropki) w celu wyświetlenia na urządzeniu wizyjnym, wydrukowania lub w celu zapamiętania w pliku w formacie bitmapowym. Sporadycznie stosowana jest odwrotna konwersja. Najbardziej elementarny algorytm rasteryzacji sceny 3D pobiera ją jako zbiór poligonów, a następnie dokonuje projekcji na powierzchnie 2D. Poligony są reprezentowane jako zbiór trójkątów. Trójkąty są reprezentowane poprzez 3 wierzchołki w przestrzeni 3D. W najprostszym ujęciu urządzenie rasteryzujące pobiera strumień wierzchołków, przekształca je na odpowiadające im dwuwymiarowe punkty i dokonuje wypełnienia kolorem wnętrza odpowiadających im dwuwymiarowym trójkątom.

Przewaga grafiki wektorowej nad rastrową:
 - obraz wektorowy wymaga bardzo małej ilości informacji, co przekłada się na małe pliki. Rozmiar obrazu nie wpływa na rozmiar pliku. Niestety, obraz w praktyce nie ma „detalu”. Jest to „gra coś za coś” – potrzebny jest potężny procesor do wygenerowania informacji wizualnej w oparciu o algorytm
 - robiąc przybliżenie na krawędź np. okręgu zawsze będzie to krawędź gładka. Z drugiej strony, jeśli krzywa jest reprezentowana np. wielobokiem, to przybliżenie ujawni niewłaściwą reprezentacje matematyczną
 - przybliżanie krzywych nie zwiększa proporcjonalnie ich grubości jako linii. Zwykle ta grubość nie jest zwiększana albo następuje utrata proporcji. Z drugiej strony, nieregularne krzywe reprezentowane przez proste geometryczne kształty udaje się zrobić proporcjonalnie szersze podczas przybliżenia, tak aby wyglądały gładko i nie przypominały tych składowych kształtów. Problem ten znika w przypadku grafiki fraktalnej
 - parametry obiektów są pamiętane i mogą być modyfikowane. To oznacza, że transformacje graficzne, takie jak translacja, skalowanie, rotacja, wypełnianie, itp. nie degradują jakości rysunku. Ponadto wymiary zwykle podaje się w jednostkach niezależnych od urządzenia, co przekłada się później na optymalną rasteryzację w module rasteryzującym, gdy zmuszeni jesteśmy przez urządzenie wyświetlające do przejścia na postać rastrową
 - z perspektywy grafiki 3D, renderowanie cienia w grafice wektorowej jest znacznie bardziej realistyczne, ponieważ cienie mogą być abstrahowane do promieni światła, z których wynikają. To umożliwia renderowanie z realizmem bliskim klasycznej fotografii.

[ŹRÓDŁO]
https://brasil.cel.agh.edu.pl/~12sustrojny/grafika-rastrowa-a-grafika-wektorowa/index.html