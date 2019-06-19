# PICA-Daten-Verarbeitung mit Catmandu 

## Installation

~~~
cpnam Catmandu::PICA
~~~

## Konfiguration

In der Konfigurationsdatei `catmandu.yml` lassen sich häufig benötigte Einstellungen angeben, so dass sie nicht bei jedem Aufruf von `catmandu` mit angegeben werden.

~~~
importer:

  # Import von PICA-Daten von einer SRU-Schnittstelle
  opac_bs_pica:
    package: SRU
    options:
       base: http://sru.gbv.de/owc-de-84
       recordSchema: picaxml
       parser: picaxml
       
  # Import von PICA-Daten in lesbarer Form
  plain:
    package: PICA
    options:
      type: plain
      
exporter:

  # Export von PICA-Daten in lesbarer Form
  plain:
    package: PICA
    options:
      type: plain
~~~

## Abfrage per SRU

So lassen sich PICA-Daten mit SRU-Anfragen herunterladen:

~~~
$ catmandu convert opac_bs_pica  --query "pica.mak=luy" to plain > bs_luy.txt
~~~

### Analyse

Zunächst interessant ist, um wieviele Datensätze es sich handelt:

~~~
$ catmandu convert plain to Count < bs_luy.txt 
179
~~~

Zur Betrachtung einzelner Felder müssen diese erst aus der PICA-Struktur in einfache Felder umgewandelt werden. Beispielsweise lassen sich so alle Werte von PICA-Feld `021A $a` ausgeben:

~~~
$ catmandu convert plain --fix 'pica_map("021Aa",title) retain_field(title)' to Text < bs_luy.txt
...
~~~

Oder es kann überprüft werden, ob bestimmte Werte vorkommen:

~~~
$ catmandu convert plain --fix 'unless pica_match("021Aa","Fernleihe") reject() end' to Count < bs_luy.txt
142
~~~

Umfangreichere Statistiken sind mit im Breaker-Format möglich. Dazu ist eine aktuelle Version des Breaker-Moduls (Catmandu::Breaker 0.11) zu installieren:

~~~
$ cpanm Catmandu::Breaker
~~~

~~~
$ catmandu convert plain to Breaker --handler pica < bs_luy.txt > data.breaker
$ catmandu breaker data.breaker
~~~

## Konvertierung

Mit einer Fix-Datei können leichter mehrere Inhalte gleichzeitig ausgewertet werden

~~~
pica_map('003@0','PPN')
pica_map('201@','Loan')
remove_field('_id')
remove_field('record')
~~~

~~~
$ catmandu convert plain --fix picafix.txt to CSV < bs_luy.txt 
...
~~~

Es können auch die PICA-Daten direkt bearbeitet werden. Dazu ist das Fix-Kommando `pica_each` hilfreich. So lässt sich beispielsweise ein PICA-Feld entfernen:

~~~
do pica_each()
    if pica_match("001@",".*")
        reject()
    end
end 
~~~

~~~
$ catmandu convert plain --fix fix2.txt to plain
~~~

Für die Verarbeitung von PICA-Daten stehen bislang noch nicht alle Kommandos zur Verfügung, wie sie auch für MARC-Daten funktionieren, dies lässt sich aber beheben, die Entwickler gehen gerne auf Verbesserungswünsche ein: https://github.com/gbv/Catmandu-PICA/issues

