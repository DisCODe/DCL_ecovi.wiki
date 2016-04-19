# ECOVI: Octomap tutorial

## Wymagania
   * ROS w wersji Indigo
   * Point Cloud Library (PCL)

## Instalacja Octomap, Octovis
</br>
```
apt-get install ros-indigo-octomap* 
apt-get install ros-indigo-octovis 
```
</br>


   * <b> ros-indigo-octomap, ros-indigo-octomap-ros </b> pakiety odpowiadające za główną funcjonalność OCTOMAP-y </br>
   * <b> ros-indigo-octomap-mapping, ros-indigo-octomap-msgs, ros-indigo-octomap-server </b> pakiet odpowiadający za generowanie map zajętości w czasie rzeczywistym przy pomocy czujników </br>

   * <b> ros-indigo-octovis </b> program służący do przeglądania wygenerowanych już map zajętości </br>

   * <b> ros-indigo-octomap-rviz-plugins </b> alternatywny program służący do przeglądania wygenerowanych już map zajętości </br>

## Użycie plików PCD do stworzenia OCTOMAP


[Pobierz paczkę z oprogramowaniem do konwersji](https://robotyka.ia.pw.edu.pl/twiki/pub/Courses/ECOVI_Octomap/pcd2octomap.zip)

[Przykładowy plik pcd](https://robotyka.ia.pw.edu.pl/twiki/pub/Courses/ECOVI_Octomap/test_pcd.pcd)

Kompilacja programu odpowiadającego za konwersje
</br>
```
cd pcd2octomap
cmake ../pcd2octomap
make
```

</br>
Użycie skryptu generującego octomapę - obie nazwy podajemy bez rozszerzeń
</br>

```
./run.sh "nazwa_pcd" "nazwa _wyjsciowa"
```
</br>
Jeżeli system nie będzie widział poleceń log2graph i graph2tree należy skonfigurować środowisko
</br>

```
source /opt/ros/indigo/setup.bash
```
</br>

### Opis skryptu run.sh
</br>
```
#!/bin/bash

#konwersja plików pcd do odpowiedniego formatu
./pcd_read "$1.pcd" "$2.pcd"

#konwersja pliku pcd do binary scan graph file
log2graph "$2.pcd" "$2.graph" </br>

#konwersja pliku graph do octomapy
graph2tree -i "$2.graph" -o "$2"  </br>

mv "$2" "$2.bt"
```
</br>
### Opis wygenerowanych plików
</br>
   * <b>plik .ot </b> - mapa zajętości w formie drzewa ósemkowego
   * <b>plik .bt </b> - mapa zajętości w formie drzewa binarnego

## Wizualizacja octomapy w octovis
</br>
```
octovis "nazwa_pliku_ot_lub_bt"
```
-- Main.Tkornuta - 2015-01-29


<script type="text/javascript">
$.each($('.terminal'), function() {
    var lines = $(this).html().split('\n');
    var i = 0;
    var output = "";
    $.each(lines, function(){
        line = String(this);
        if (line) {
            if (line.substring(0, 1) == '-') {
                output += "<span class=\"bash-output\">" + line.substring(1) + "</span>\n";
            } else {
                output += "<span class=\"codeline\">" + line + "</span>\n";
            }
        }
    });

    $(this).html(output);
});

</script>

