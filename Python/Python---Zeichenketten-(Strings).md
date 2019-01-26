# Zeichenfolgen (Strings) in Python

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
