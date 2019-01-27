# Zeichenfolgen (Strings) in Python

Link zu dieser Seite: https://bit.ly/2HM1FbR

## Allgemeines

- Eine Zeichenfolge wird durch Zuweisung eines Textes zu einer Variable erzeugt
- Eine Zeichenfolge wird in der Fachsprache als "string" bezeichnet
- Ein string kann Buchstaben, Zahlen, Smybole oder Leerzeichen enthalten

<pre><code>string = 'Ich freue mich hier zu sein!'</code></pre>

<pre><code>string = '#CoderDojo_ist_toll'</code></pre>

<pre><code>string = 'Wir sind heute 4 Kinder'</code></pre>

### Der Apostroph

- Einfache und doppelte Anführungszeichen sind möglich
- Strings müssen in gleichen Anführungszeichen eingeschlossen sein

<pre><code>string = "Das ist der Text"</code></pre>
<pre><code>string = 'Das ist der Text'</code></pre>

## Aufbau von Zeichenfolgen

- Jedem Buchstaben in einer Zeichenfolge ist entsprechend seiner Position eine Zahl zugewiesen (Index)
- Mit diesem Index kann direkt auf den Buchstaben zugegriffen werden
- Der erste Buchstabe hat den Index 0

|   |   |   |   |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|---|
| Zeichen | C | o | d | e | r | d | o | j | o |
| Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |

<pre><code>String = 'Ich freue mich hier zu sein!'
Print(string[0] > 'I'
Print(string[4] > 'f'
</code></pre>

## Strings zusammenfügen

- Strings können durch ein "+" miteinander verbunden werden

<pre><code>text3 = text1 + text2</code></pre>

## Texte schneiden

- Mit Hilfe des Index kann auch auf Teile eines strings zugegriffen werden
- Syntax: string[start:ende] -> string[2:5]
  + Das Zeichen an Position "ende" wird nicht ausgegeben

<pre><code>string = 'Ich freue mich hier zu sein!'
print(string[4:9] > 'freue'
print(string[:3] > 'Ich'
print(string[4:] > 'freue mich hier zu sein'
</code></pre>

## Funktionen für Strings

### Länge von Strings

- Mit der Funktion "len()" kann die Anzahl der Zeichen in einem String zurückgegeben werden

<pre><code>len(string)</code></pre>

### Text auftrennen

- Mit der Funktion "split()" werden die einzelnen Wörter eines Satzes in eine Liste übertragen
- Als Trennzeichen dient das Leerzeichen

<pre><code>liste = string.split()</code></pre>

### Groß- und Kleinschreibung

- Mit den Funktionen "upper()" und "lower()" können Strings in Groß- und Kleinbuchstaben umgewandelt werden
  + Großbuchstaben
  
<pre><code>string.upper()</code></pre>

  + Kleinbuchstaben

<pre><code>string.lower()</code></pre>

### Vorhandensein eines Zeichens prüfen

#### Erste Möglichkeit:

<pre><code>'d' in 'CoderDojo'
True
</code></pre>

- Nachteil: An welcher Position das Zeichen steht ist nicht bekannt

#### Zweite Möglichkeit

<pre><code>string.find(str, start, end)</pre></code>

## Zeichen einzeln verarbeiten

- Durch den Index können Zeichen einzeln nacheinander verarbeitet werden
- In einer for-Schleife kann ein Zeichen nach dem anderen aufgerufen werden

<pre><code>for i in range(len(text)):
   print(text[i]) )
</pre></code>

## Wie speichert ein Computer Strings?

- Ein Computer kann ausschließlich Zahlen verarbeiten.
- Die Zahlen werden im Binärformat verarbeitet.

<pre><code>1001 1010 = 154
0011 0110 = 54
1101 0000 = 208
</pre></code>

### Binärcode

- Jedem Zeichen wird eine Zahl zugewiesen
- Groß- und Kleinbuchstaben haben unterschiedliche Codes
- Bekannter Binärcode, der auf Computern zum Einsatz kommt: ASCII
- In Python kann der Code zu einem Zeichen oder das Zeichen zu einem Code ermittelt werden

<pre><code>ord(Zeichen)
chr(Zahl)
</pre></code>

#### ASCII Tabelle

| Bin.    | Hex. | Dez. | ASCII-Zeichen | Erläuterung                                                                                                                                                                                                            | Gruppe          |
|---------|------|------|---------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------|
| 0000000 | 0    | 0    | NUL           | Das Nullzeichen fordert das Gerät auf, nichts zu tun. (Null)                                                                                                                                                           | Steuerzeichen   |
| 0000001 | 1    | 1    | SOH           | Leitet eine Kopfzeile ein. (Start of Heading)                                                                                                                                                                          | Steuerzeichen   |
| 0000010 | 2    | 2    | STX           | Beendet die Kopfzeile und markiert den Beginn einer Nachricht. (Start of Text)                                                                                                                                         | Steuerzeichen   |
| 0000011 | 3    | 3    | ETX           | Zeigt das Ende der Nachricht an. (End of Text)                                                                                                                                                                         | Steuerzeichen   |
| 0000100 | 4    | 4    | EOT           | Markiert das Ende der kompletten Übertragung. (End of Transmission)                                                                                                                                                    | Steuerzeichen   |
| 0000101 | 5    | 5    | ENQ           | Eine Anfrage, die eine Rückmeldung fordert. (Enquiry)                                                                                                                                                                  | Steuerzeichen   |
| 0000110 | 6    | 6    | ACK           | Gibt eine positive Antwort auf eine Anfrage. (Acknowledge)                                                                                                                                                             | Steuerzeichen   |
| 0000111 | 7    | 7    | BEL           | Löst ein Tonsignal aus. (Bell)                                                                                                                                                                                         | Steuerzeichen   |
| 0001000 | 8    | 8    | BS            | Lässt den Cursor einen Schritt zurück bewegen. (Backspace)                                                                                                                                                             | Steuerzeichen   |
| 0001001 | 9    | 9    | TAB (HT)      | Ein horizontaler Tabulator, der den Cursor innerhalb einer Zeile zur nächsten vordefinierten Position bewegt. (Horizontal Tab)                                                                                         | Steuerzeichen   |
| 0001010 | A    | 10   | LF            | Führt dazu, dass der Cursor in die nächste Zeile springt. (Line Feed)                                                                                                                                                  | Steuerzeichen   |
| 0001011 | B    | 11   | VT            | Der vertikale Tabulator lässt den Cursor zu einer vordefinierten Zeile springen. (Vertical Tab)                                                                                                                        | Steuerzeichen   |
| 0001100 | C    | 12   | FF            | Fordert einen Seitenumbruch. (Form Feed)                                                                                                                                                                               | Steuerzeichen   |
| 0001101 | D    | 13   | CR            | Setzt den Cursor zurück an die erste Position der Zeile. (Carriage Return)                                                                                                                                             | Steuerzeichen   |
| 0001110 | E    | 14   | SO            | Schaltet auf eine besondere Darstellung um. (Shift Out)                                                                                                                                                                | Steuerzeichen   |
| 0001111 | F    | 15   | SI            | Schaltet die Darstellung zurück auf den normalen Zustand. (Shift In)                                                                                                                                                   | Steuerzeichen   |
| 0010000 | 10   | 16   | DLE           | Die Bedeutung der nachfolgenden Zeichen wird verändert. (Data Link Escape)                                                                                                                                             | Steuerzeichen   |
| 0010001 | 11   | 17   | DC1           | Steuerzeichen, die abhängig vom verwendeten Gerät vergeben werden, um spezifische Funktionen auszulösen. (Device Control)                                                                                              | Steuerzeichen   |
| 0010010 | 12   | 18   | DC2           |                                                                                                                                                                                                                        | Steuerzeichen   |
| 0010011 | 13   | 19   | DC3           |                                                                                                                                                                                                                        | Steuerzeichen   |
| 0010100 | 14   | 20   | DC4           |                                                                                                                                                                                                                        | Steuerzeichen   |
| 0010101 | 15   | 21   | NAK           | Negative Antwort auf eine Anfrage. (Negative Acknowledge)                                                                                                                                                              | Steuerzeichen   |
| 0010110 | 16   | 22   | SYN           | Synchronisiert eine Datenübertragung, auch wenn keine Signale übertragen werden. (Synchronous Idle)                                                                                                                    | Steuerzeichen   |
| 0010111 | 17   | 23   | ETB           | Markiert das Ende eines Übertragungsblockes. (End of Transmission Block)                                                                                                                                               | Steuerzeichen   |
| 0011000 | 18   | 24   | CAN           | Macht klar, dass eine Übertragung fehlerhaft war und die Daten verworfen werden müssen. (Cancel)                                                                                                                       | Steuerzeichen   |
| 0011001 | 19   | 25   | EM            | Zeigt das Ende des Speichermediums an. (End of Medium)                                                                                                                                                                 | Steuerzeichen   |
| 0011010 | 1A   | 26   | SUB           | Ersatz für ein fehlerhaftes Zeichen. (Substitute)                                                                                                                                                                      | Steuerzeichen   |
| 0011011 | 1B   | 27   | ESC           | Leitet eine Escape-Sequenz ein und gibt den folgenden Zeichen somit eine gesonderte Bedeutung. (Escape)                                                                                                                | Steuerzeichen   |
| 0011100 | 1C   | 28   | FS            | Markiert die Trennung von logischen Datenblöcken und ist hierarchisch geordnet: File als größte, Unit als kleinste Einheit. (File Separator, Group Separator, Record Separator, Unit Separator)                        | Steuerzeichen   |
| 0011101 | 1D   | 29   | GS            |                                                                                                                                                                                                                        | Steuerzeichen   |
| 0011110 | 1E   | 30   | RS            |                                                                                                                                                                                                                        | Steuerzeichen   |
| 0011111 | 1F   | 31   | US            |                                                                                                                                                                                                                        | Steuerzeichen   |
| 0100000 | 20   | 32   | SP            | Leerzeichen (Space)                                                                                                                                                                                                    | Sonderzeichen   |
| 0100001 | 21   | 33   | !             | Ausrufezeichen                                                                                                                                                                                                         | Sonderzeichen   |
| 0100010 | 22   | 34   |               | Gerade Anführungszeichen oben                                                                                                                                                                                          | Sonderzeichen   |
| 0100011 | 23   | 35   | #             | Doppelkreuz                                                                                                                                                                                                            | Sonderzeichen   |
| 0100100 | 24   | 36   | $             | Dollarzeichen                                                                                                                                                                                                          | Sonderzeichen   |
| 0100101 | 25   | 37   | %             | Prozentzeichen                                                                                                                                                                                                         | Sonderzeichen   |
| 0100110 | 26   | 38   | &             | Kaufmännisches Und                                                                                                                                                                                                     | Sonderzeichen   |
| 0100111 | 27   | 39   | '             | Apostroph                                                                                                                                                                                                              | Sonderzeichen   |
| 0101000 | 28   | 40   | (             | Linke Klammer                                                                                                                                                                                                          | Sonderzeichen   |
| 0101001 | 29   | 41   | )             | Rechte Klammer                                                                                                                                                                                                         | Sonderzeichen   |
| 0101010 | 2A   | 42   | *             | Sternchen (Asterisk)                                                                                                                                                                                                   | Sonderzeichen   |
| 0101011 | 2B   | 43   | +             | Pluszeichen                                                                                                                                                                                                            | Sonderzeichen   |
| 0101100 | 2C   | 44   | ,             | Komma                                                                                                                                                                                                                  | Sonderzeichen   |
| 0101101 | 2D   | 45   | -             | Bindestrich                                                                                                                                                                                                            | Sonderzeichen   |
| 0101110 | 2E   | 46   | .             | Punkt (Satzende)                                                                                                                                                                                                       | Sonderzeichen   |
| 0101111 | 2F   | 47   | /             | Schrägstrich                                                                                                                                                                                                           | Sonderzeichen   |
| 0110000 | 30   | 48   | 0             |                                                                                                                                                                                                                        | Ziffern         |
| 0110001 | 31   | 49   | 1             |                                                                                                                                                                                                                        | Ziffern         |
| 0110010 | 32   | 50   | 2             |                                                                                                                                                                                                                        | Ziffern         |
| 0110011 | 33   | 51   | 3             |                                                                                                                                                                                                                        | Ziffern         |
| 0110100 | 34   | 52   | 4             |                                                                                                                                                                                                                        | Ziffern         |
| 0110101 | 35   | 53   | 5             |                                                                                                                                                                                                                        | Ziffern         |
| 0110110 | 36   | 54   | 6             |                                                                                                                                                                                                                        | Ziffern         |
| 0110111 | 37   | 55   | 7             |                                                                                                                                                                                                                        | Ziffern         |
| 0111000 | 38   | 56   | 8             |                                                                                                                                                                                                                        | Ziffern         |
| 0111001 | 39   | 57   | 9             |                                                                                                                                                                                                                        | Ziffern         |
| 0111010 | 3A   | 58   | :             | Doppelpunkt                                                                                                                                                                                                            | Sonderzeichen   |
| 0111011 | 3B   | 59   | ;             | Semikolon                                                                                                                                                                                                              | Sonderzeichen   |
| 0111100 | 3C   | 60   | <             | Kleiner als                                                                                                                                                                                                            | Sonderzeichen   |
| 0111101 | 3D   | 61   | =             | Gleichheitszeichen                                                                                                                                                                                                     | Sonderzeichen   |
| 0111110 | 3E   | 62   | >             | Größer als                                                                                                                                                                                                             | Sonderzeichen   |
| 0111111 | 3F   | 63   | ?             | Fragezeichen                                                                                                                                                                                                           | Sonderzeichen   |
| 1000000 | 40   | 64   | @             | at-Zeichen                                                                                                                                                                                                             | Sonderzeichen   |
| 1000001 | 41   | 65   | A             |                                                                                                                                                                                                                        | Großbuchstaben  |
| 1000010 | 42   | 66   | B             |                                                                                                                                                                                                                        | Großbuchstaben  |
| 1000011 | 43   | 67   | C             |                                                                                                                                                                                                                        | Großbuchstaben  |
| 1000100 | 44   | 68   | D             |                                                                                                                                                                                                                        | Großbuchstaben  |
| 1000101 | 45   | 69   | E             |                                                                                                                                                                                                                        | Großbuchstaben  |
| 1000110 | 46   | 70   | F             |                                                                                                                                                                                                                        | Großbuchstaben  |
| 1000111 | 47   | 71   | G             |                                                                                                                                                                                                                        | Großbuchstaben  |
| 1001000 | 48   | 72   | H             |                                                                                                                                                                                                                        | Großbuchstaben  |
| 1001001 | 49   | 73   | I             |                                                                                                                                                                                                                        | Großbuchstaben  |
| 1001010 | 4A   | 74   | J             |                                                                                                                                                                                                                        | Großbuchstaben  |
| 1001011 | 4B   | 75   | K             |                                                                                                                                                                                                                        | Großbuchstaben  |
| 1001100 | 4C   | 76   | L             |                                                                                                                                                                                                                        | Großbuchstaben  |
| 1001101 | 4D   | 77   | M             |                                                                                                                                                                                                                        | Großbuchstaben  |
| 1001110 | 4E   | 78   | N             |                                                                                                                                                                                                                        | Großbuchstaben  |
| 1001111 | 4F   | 79   | O             |                                                                                                                                                                                                                        | Großbuchstaben  |
| 1010000 | 50   | 80   | P             |                                                                                                                                                                                                                        | Großbuchstaben  |
| 1010001 | 51   | 81   | Q             |                                                                                                                                                                                                                        | Großbuchstaben  |
| 1010010 | 52   | 82   | R             |                                                                                                                                                                                                                        | Großbuchstaben  |
| 1010011 | 53   | 83   | S             |                                                                                                                                                                                                                        | Großbuchstaben  |
| 1010100 | 54   | 84   | T             |                                                                                                                                                                                                                        | Großbuchstaben  |
| 1010101 | 55   | 85   | U             |                                                                                                                                                                                                                        | Großbuchstaben  |
| 1010110 | 56   | 86   | V             |                                                                                                                                                                                                                        | Großbuchstaben  |
| 1010111 | 57   | 87   | W             |                                                                                                                                                                                                                        | Großbuchstaben  |
| 1011000 | 58   | 88   | X             |                                                                                                                                                                                                                        | Großbuchstaben  |
| 1011001 | 59   | 89   | Y             |                                                                                                                                                                                                                        | Großbuchstaben  |
| 1011010 | 5A   | 90   | Z             |                                                                                                                                                                                                                        | Großbuchstaben  |
| 1011011 | 5B   | 91   | [             | Linke eckige Klammer                                                                                                                                                                                                   | Sonderzeichen   |
| 1011100 | 5C   | 92   | \             | Umgekehrter Schrägstrich („Backslash“)                                                                                                                                                                                 | Sonderzeichen   |
| 1011101 | 5D   | 93   | ]             | Rechte eckige Klammer                                                                                                                                                                                                  | Sonderzeichen   |
| 1011110 | 5E   | 94   | ^             | Zirkumflex                                                                                                                                                                                                             | Sonderzeichen   |
| 1011111 | 5F   | 95   | _             | Unterstrich                                                                                                                                                                                                            | Sonderzeichen   |
| 1100000 | 60   | 96   | `             | Gravis („Backtick“)                                                                                                                                                                                                    | Sonderzeichen   |
| 1100001 | 61   | 97   | a             |                                                                                                                                                                                                                        | Kleinbuchstaben |
| 1100010 | 62   | 98   | b             |                                                                                                                                                                                                                        | Kleinbuchstaben |
| 1100011 | 63   | 99   | c             |                                                                                                                                                                                                                        | Kleinbuchstaben |
| 1100100 | 64   | 100  | d             |                                                                                                                                                                                                                        | Kleinbuchstaben |
| 1100101 | 65   | 101  | e             |                                                                                                                                                                                                                        | Kleinbuchstaben |
| 1100110 | 66   | 102  | f             |                                                                                                                                                                                                                        | Kleinbuchstaben |
| 1100111 | 67   | 103  | g             |                                                                                                                                                                                                                        | Kleinbuchstaben |
| 1101000 | 68   | 104  | h             |                                                                                                                                                                                                                        | Kleinbuchstaben |
| 1101001 | 69   | 105  | i             |                                                                                                                                                                                                                        | Kleinbuchstaben |
| 1101010 | 6A   | 106  | j             |                                                                                                                                                                                                                        | Kleinbuchstaben |
| 1101011 | 6B   | 107  | k             |                                                                                                                                                                                                                        | Kleinbuchstaben |
| 1101100 | 6C   | 108  | l             |                                                                                                                                                                                                                        | Kleinbuchstaben |
| 1101101 | 6D   | 109  | m             |                                                                                                                                                                                                                        | Kleinbuchstaben |
| 1101110 | 6E   | 110  | n             |                                                                                                                                                                                                                        | Kleinbuchstaben |
| 1101111 | 6F   | 111  | o             |                                                                                                                                                                                                                        | Kleinbuchstaben |
| 1110000 | 70   | 112  | p             |                                                                                                                                                                                                                        | Kleinbuchstaben |
| 1110001 | 71   | 113  | q             |                                                                                                                                                                                                                        | Kleinbuchstaben |
| 1110010 | 72   | 114  | r             |                                                                                                                                                                                                                        | Kleinbuchstaben |
| 1110011 | 73   | 115  | s             |                                                                                                                                                                                                                        | Kleinbuchstaben |
| 1110100 | 74   | 116  | t             |                                                                                                                                                                                                                        | Kleinbuchstaben |
| 1110101 | 75   | 117  | u             |                                                                                                                                                                                                                        | Kleinbuchstaben |
| 1110110 | 76   | 118  | v             |                                                                                                                                                                                                                        | Kleinbuchstaben |
| 1110111 | 77   | 119  | w             |                                                                                                                                                                                                                        | Kleinbuchstaben |
| 1111000 | 78   | 120  | x             |                                                                                                                                                                                                                        | Kleinbuchstaben |
| 1111001 | 79   | 121  | y             |                                                                                                                                                                                                                        | Kleinbuchstaben |
| 1111010 | 7A   | 122  | z             |                                                                                                                                                                                                                        | Kleinbuchstaben |
| 1111011 | 7B   | 123  | {             | Linke geschweifte Klammer                                                                                                                                                                                              | Sonderzeichen   |
| 1111100 | 7C   | 124  | |             | Senkrechter Strich („Pipe“)                                                                                                                                                                                            | Sonderzeichen   |
| 1111101 | 7D   | 125  | }             | Rechte geschweifte Klammer                                                                                                                                                                                             | Sonderzeichen   |
| 1111110 | 7E   | 126  | ~             | Tilde                                                                                                                                                                                                                  | Sonderzeichen   |
| 1111111 | 7F   | 127  | DEL           | Löscht ein Zeichen. Da dieses Steuerzeichen aus derselben Ziffer auf allen Positionen besteht, konnte man in Zeiten von Lochstreifen ein anderes Zeichen ungültig gemacht, indem man alle Stellen ausstanzte. (Delete) | St              |

#### Links zu ASCII Tabellen

https://www.ionos.de/digitalguide/server/knowhow/ascii-american-standard-code-for-information-interchange/
https://www.torsten-horn.de/techdocs/ascii.htm