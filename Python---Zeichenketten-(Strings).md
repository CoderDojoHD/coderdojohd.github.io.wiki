Allgemeines
	- Eine Zeichenfolge wird durch Zuweisung eines Textes zu einer Variable erzeugt
	- Eine Zeichenfolge wird in der Fachsprache als "string" bezeichnet
	- Ein string kann Buchstaben, Zahlen, Smybole oder Leerzeichen enthalten
		○ >>> string = 'Ich freue mich hier zu sein!'
		○ >>> string = '#CoderDojo_ist_toll'
		○ >>> string = 'Wir sind heute 4 Kinder'
		
Der Apostroph
	- Einfache und doppelte Anführungszeichen sind möglich
		○ >>> string = "Das ist der Text"
		○ >>> string = 'Das ist der Text'
	- Strings müssen in gleichen Anführungszeichen eingeschlossen sein
	
Strings zusammenfügen
	- Strings können durch ein "+" miteinander verbunden werden
		○ text3 = text1 + text2

Aufbau von Zeichenfolgen
	- Jedem Buchstaben in einer Zeichenfolge ist entsprechend seiner Position eine Zahl zugewiesen (Index)
	- Mit diesem Index kann direkt auf den Buchstaben zugegriffen werden
	- Der erste Buchstabe hat den Index 0
	- Beispiele
		○ String = 'Ich freue mich hier zu sein!'
		○ Print(string[0] > 'I'
		○ Print(string[4] > 'f'

Texte schneiden
	- Mit Hilfe des Index kann auch auf Teile eines strings zugegriffen werden
	- Syntax: string[start:ende] -> string[2:5]
		○ Das Zeichen an Position "ende" wird nicht ausgegeben
	- Beispiele
		○ >>> string = 'Ich freue mich hier zu sein!'
		○ >>> print(string[4:9] > 'freue'
		○ >>> print(string[:3] > 'Ich'
		○ >>> print(string[4:] > 'freue mich hier zu sein'

Funktionen für strings
Länge von strings
	- >>> len(string)

Text auftrennen
	- >>> liste = string.split()

Groß- und Kleinschreibung
	- Strings können in Groß- und Kleinbuchstaben umgewandelt werden
	- Großbuchstaben
		○ >>> string.upper()
	- Kleinbuchstaben
		○ >>> string.lower()

Vorhandensein eines Zeichens prüfen
	- Erste Möglichkeit:
		○ >>> 'd' in 'CoderDojo'
		○ True
	- Nachteil: An welcher Position das Zeichen steht ist nicht bekannt

	- Zweite Möglichkeit
		○ >>> string.find(str, start, end)

Zeichen einzeln verarbeiten
	- Durch den Index können Zeichen einzeln nacheinander verarbeitet werden
	- In einer for-Schleife kann ein Zeichen nach dem anderen aufgerufen werden
	
	>>> for i in range(len(text)):
	...     print(text[i]) )
