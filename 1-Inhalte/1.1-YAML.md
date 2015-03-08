[YAML] ist ein Datenformat. Es ist also für sich gesehen keine Auszeichnungssprache wie die Wikisyntax, sondern es kann Datenstrukturen ausdrücken, die von Computern gelesen werden sollen. Als ein solches Austauschformat kann es für verschiedenste Zwecke eingesetzt werden, wo Datencontainer benötigt werden; Lernkapitel, aber z.B. auch Konfigurationsdateien. Es ist in erster Linie auf Lesbarkeit und Schreibbarkeit durch Menschen optimiert, eignet sich also besonders für Situationen, in denen Menschen die Daten direkt editieren oder betrachten können sollen. Da es sehr viele Features gibt, gebe ich hier eine kleine Einführung in die für das WBT wesentlichen Bestandteile. Die Fähigkeiten von [YAML] gehen weit über meine Einführung hinaus. In [dieser Spezifikation][yaml-1.2] kann man alles nachlesen, wobei Kapitel 2 besonders interessant sein dürfte.

Ein Lernkapitel ist sozusagen ein Datenobjekt, das einem bestimmten Schema entspricht. Der Link zu den Schematheorien aus der kognitiven Psychologie hilft vielleicht beim Verständnis. Ein Objekt in YAML verfügt über  Eigenschaften, die folgendermaßen notiert werden:

* eine Eigenschaft pro Zeile
* Name und Wert der Eigenschaft werden durch einen Doppelpunkt getrennt.

Die Werte können u.A. einem der folgenden Typen entsprechen:

* Text
* Zahl
* true/false oder on/off
* ein Unterobjekt, das wieder eigene Eigenschaften hat
* eine Liste, die Werte in Form von Text, Zahlen, True/False-Werten oder Unterobjekten enthalten kann

## Die Scalar-Typen
Scalars sind keine Objekte, sondern einfach Werte. Hier ist ein Beispielobjekt, das die drei Scalar-Typen Text, (String) Zahl (Number) und True/False (Boolean) veranschaulicht. Man sieht hier sehr gut die Grundform von YAML-Strukturen. Die Eigenschaft „title“ ist ein Textwert, „position“ ist eine Zahl und „complete“ ist ein Boolean.

```yaml
title: Deskriptive Statistik
position: 1
complete: true
```

Das Angenehme an YAML ist hier, dass man diese Unterschiede beim Schreiben eigentlich kaum bemerkt, sondern einfach frei heraus schreiben kann und der Computer versteht es trotzdem. Bei anderen Formaten müsste man die Textwerte z.B. in Anführungszeichen setzen oder andere nervige dinge beachten, damit der Computer das Objekt richtig versteht. YAML verlangt dem Computer etwas mehr quasiintelligenz (Rechenleistung) ab, weshalb es im WBT auch nur zum Einlesen der redaktionell von Menschen erstellten Inhalte genutzt wird. Intern als Austauschformat für Computer-zu-Computer-Kommunikation wird das geläufigere JSON-Format genutzt.

## Compounds
Compounds sind dadurch von Scalars zu unterscheiden, dass sie keine Einfachen Werte mehr sind, sondern Objekte mit Eigenschaften und Werten. Eigenschaften müssen auch nicht unbedingt Scalars als Werte haben, sondern können auch Objekte als Werte haben. Ein Auto oder Haus könnte so z.B. ein Elternobjekt sein und verschiedene Teile haben, die man als Kindobjekte beschreiben kann. So wird die Schachtelung ermöglicht.

Schachtelungen werden in YAML mit Einrückungen ausgedrückt. Eine Einrückung entspricht immer zwei Leerzeichen, bitte keine Tabulatorzeichen o.Ä. verwenden. Es gibt Texteditoren wie z.B. Notepad++, die einem bei Einrückungen helfen. Hier ein fiktives Beispiel mit Unterobjekt:

```yaml
Titel: Der Schwarm
Autor: Frank Schätzing
Formate:
  Hardcover: true
  Taschenbuch: false
  Hörbuch: false
  Hörspiel: true
Erscheinungsjahr: 1999
```

Während die Eigenschaften „Titel“, „Erscheinungsjahr“  und „Autor“ Scalars sind, ist „Formate“ ein Compound bzw. Unterobjekt. Will man ein Unterobjekt einleiten, steht rechts vom Doppelpunkt nichts, wo bei Primitiven der Wert stehen würde. Stattdessen fügt man gleich nach dem Doppelpunkt den Zeilenschalter und eine Einrückung ein. Nun kann man die Eigenschaften des Unterobjektes aufführen. Um wieder auszuleiten, rückt man die entsprechende Zeile wieder aus und ist wieder im Elternobjekt.

## Listen (sequences)
Listen sind ebenfalls Compounds und bestehen aus einer Sequenz von Werten. Eine Liste sollte nur Werte des selben Typs enthalten. Man kennzeichnet einen Listeneintrag durch ein „- “ vor dem Wert, also Bindestrich und ein Leerzeichen. Hier ein paar Fibonacci-zahlen:

```yaml
- 1
- 2
- 3
- 5
- 8
- 13
```

Eine Liste kann ebenfalls auch ein Unterobjekt sein, also der Wert einer Eigenschaft des Elternobjektes:

```yaml
Thema: Psychologische Statistik
Betreuer: Prof. Ulrich Glowalla
Teammitglieder:
  - Miles
  - Franz
  - Johannes
  - Christian
  - Tamara
Produkt: WBT
```

Die Einrückung funktioniert hier auch wieder wie bei den Objekten.

Eine Liste kann natürlich auch aus Compounds bestehen und ist nicht auf Scalars beschränkt. Wichtig ist hier die Einrückung. Die Eigenschaften eines Listeneintragsobjektes müssen gleich weit eingerückt sein. Die Bindestriche zeigen, wann ein neuer Listenpunkt beginnt und innerhalb eines Listenpunktes müssen die Objekteigenschaften genau untereinander stehen. Hier eine Liste, die Objekte enthält:

```yaml
- title: Deskriptive Statistik
  subtitle: beschreiben und zusammenfassen
  position: 1
- title: Häufigkeitsverteilungen
  subtitle: grafische Darstellung von Daten
  position: 3
- title: Korrelation und Regression
  subtitle: Zusammenhänge
  position: 5
```

## Die Struktur eines Lernkapitels
Zum Schluss ein verkürztes Lernkapitel, das Listen enthält, die Wert einer Kapiteleigenschaft sind und selbst Objekte enthalten. Es zeigt die Eigenschaften, aus denen ein Kapitel besteht. Die Subkapitel „topics“ sind eine Liste, ein Subkapitel wiederum ist ein Objekt. Testaufgaben (tests) ist ebenfalls eine Liste, eine Testaufgabe ist ein Objekt und enthält Antwortoptionen, die wiederum eine Liste sind.  Wenn man Zeilenumbrüche in einem Textwert haben möchte, muss man dort, wo man normalerweise den Text hinschreiben würde, einen Slash (|) setzen, einen Zeilenschalter und eine Einrückung einfügen. Dann kann man Text mit Zeilenumbrüchen schreiben und braucht nur wieder einmal auszurücken um wieder im normalen Objektmodus zu sein.

```yaml
title: Skalenniveaus
subtitle: Was kann man mit welchen Daten machen?
description: |
  ganz viel Text mit Umbrüchen…
  noch mehr Text…
  und noch mehr Text…
  gleich ist der Text vorbei, auf der nächsten zeile geht das Objekt weiter.
topics:
  - title: Nominalskala
    body: ich bin richtig eingerückt
  - title: Ordinalskala
    body: |
      Ich habe wieder Umbrüche,
      
      und sogar einen Absatz, wo auch auf der scheinbar leeren Zeile Leerzeichen sein müssen, damit der zweite Zeilenumbruch auf meiner Ebene ist
      Und ich bin richtig eingerückt, weil ich zur body-Eigenschaft gehöre.
      Gleich bin ich zuende und brauche jeweils eine Ausrückung für diesen Text, für das Subkapitel und die Liste der Subkapitel.
tests:
  - text: Aufgabenstamm
    type: multiple
    options:
      - text: antwort 1
        correct: false
        feedback: Feedback auf diese Antwort
      - text: antwort 2
        correct: true
        feedback: Feedback auf diese Antwort
```

[YAML]: http://www.yaml.org
[YAML-1.2]: http://yaml.org/spec/1.2/spec.html