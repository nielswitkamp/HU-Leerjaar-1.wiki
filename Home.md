# les 1

Naam: Niels Witkamp
Datum: 4-9-2017
Versie: 1.0
## Practice Exercise 1_1 (expressions) 
Noteer van elke expressie wat de uitkomst en het type is! 
	Uitkomst	Type
5	5	Integer
5.0	5.0	Float
5 % 2	1	Int
5 > 1	True	Bool
‘5’	‘5’	Str
5 * 2	10	Int
'5' * 2	‘55’	Str
'5' + '2'	‘52’	Str
5 / 2	2	Int
5 // 2	2	Int
[5, 2, 1]	[5, 2, 1]	List
5 in [1, 4, 6]	False	Bool
## Practice Exercise 1_2 (strings)
Schrijf en evalueer Python expressies die de volgende vragen beantwoorden: 
a.	Hoeveel letters zijn er in 'Supercalifragilisticexpialidocious'? 

`    t = 'Supercalifragilisticexpialidocious'`
    `len(t)`
    `34`

b.	Komt in 'Supercalifragilisticexpialidocious' de tekst 'ice' voor? 

`    b = 'Supercalifragilisticexpialidocious'`
    `'ice' in b`
    `True`

c.	Is het woord 'Antidisestablishmentarianism' langer dan 'Honorificabilitudinitatibus'? 

`    a = 'Antidisestablishmentarianism'`
    `b = 'Honorificabilitudinitatibus'`
    `len(a)`
    `28`
    `len(b)`
    `27`

d.	Welke componist komt in alfabetische volgorde het eerst: 'Berlioz', 'Borodin', 'Brian', 'Bartok', 'Bellini', 'Buxtehude', 'Bernstein'? Welke het laatst?

`componisten`
`['Berlioz', 'Borodin', 'Brian', 'Bartok', 'Bellini', 'Buxtehude', 'Bernstein']`
`componisten.sort()`
`componisten`
`['Bartok', 'Bellini', 'Berlioz', 'Bernstein', 'Borodin', 'Brian', 'Buxtehude']`

 
## Practice Exercise 1_3 (statements)
Schrijf Python statements die het volgende doen: 
1.	Ken de waarde 6 toe aan variabele a, en waarde 7 aan variabele b.
 
 `   a = 6`
    `b = 7`
    `a`
    `6`
    `b`
    `7`

2.	Ken aan variabele c als waarde het gemiddelde van a en b toe. 

`    c = a+b/2`
    `c`
    `9`

3.	Ken aan variabele inventaris de een lijst van strings toe: ‘papier’, ‘nietjes’, en ‘pennen’. 

  `  inventaris = ['papier', 'nietjes','pennen']`
    `inventaris`
    `['papier', 'nietjes', 'pennen']`

4.	Ken aan variabelen voornaam, tussenvoegsel en achternaam je eigen naamgegevens toe. 

`    voornaam = ['Niels']`
    `achternaam = ['Witkamp']`
    `voornaam`
    `['Niels']`
    `Achternaam`
    `['Witkamp']`

5.	Ken aan variabele mijnnaam de variabelen van opdracht 4 (met spaties er tussen) toe.

`    mijnnaam = ['Niels Witkamp']`
    `mijnnaam`
    `['Niels Witkamp']`

## Practice Exercise 1_4 (boolean expressions)
Schrijf booleaanse expressies die van de variabelen van Practice Exercise 1_3 evalueren of:

1.	6.75 groter is dan a en kleiner b. 

`    6.75 > a`
    `True`
    `6.75 > b`
    `False`

2.	De lengte van inventaris meer dan 5 keer zo groot is als de lengte van variabele mijnnaam. 

  `  len(inventaris)>5*achternaam`
    `False`

3.	De lijst inventaris leeg is, of juist meer dan 10 items bevat.

`    len(inventaris) > 0 and len(inventaris) > 10`
    `False `

## Practice Exercise 1_5 (lists)
We gaan een lijst bijhouden met je favoriete artiesten. We gaan de lijst eerst creëren met 1 artiest en dan uitbreiden. Schrijf per stap een expressie om: 

1.	Een nieuwe list met 1 artiest aan te maken met de naam favorieten. 

  `  favorieten = ["Jan Smit"]`
    `favorieten`
    `['Jan Smit']`

2.	De lijst uit te breiden met een tweede artiest.

`    favorieten.append('Guus Meeuwis')`
    `favorieten`
    `['Jan Smit', 'Guus Meeuwis']`

3.	De tweede artiest te vervangen door een andere naam

`    favorieten.pop()`
    `'Guus Meeuwis'`
    `favorieten`
    `['Jan Smit']`
    `favorieten.append('Andre Hazes')`
    `favorieten`
    `['Jan Smit', 'Andre Hazes']`

## Practice Exercise 1_6 (lists)
Het bereik van een lijst is het verschil tussen het grootste en het kleinste getal. Schrijf een Python expressie die het bereik van een lijst berekent. Als bijvoorbeeld variabele list bestaat uit de getallen 3, 7, -2 en 12, dan moet de expressie evalueren naar 14 (verschil tussen 12 en -2). Zorg dat de expressie altijd werkt, ook al bestaat de lijst uit andere waarden!

`    list`
    `[3, 7, -2, 12]`
    `max(list) - min(list)`
    `14`
