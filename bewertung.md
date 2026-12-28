# Ablauf und Bewertung

Das Modell bekommt nur den Prompt, nicht diese Datei.

## Teilnehmer

Verglichen werden nur Coding-Agenten: Das Modell schreibt Dateien, führt Befehle aus und testet sein Ergebnis selbst, bis es fertig ist. Reine Chatfenster nehmen nicht teil. Gewertet wird immer das Paar aus Modell und Programm.

Jeder Agent hat einen Browser, in dem er sein Level öffnen, bedienen und auf Bildschirmfotos ansehen kann. Vor dem Lauf wird geprüft, dass das funktioniert. Der Browser dient nur zum Testen, nicht zur Internetsuche.

Alle Läufe finden auf demselben Laptop mit eigener Grafikkarte statt, nacheinander und in einem leeren Profil des Programms: keine persönlichen Regeln, Skills, Erinnerungen oder Zusatzwerkzeuge außer dem Browser.

## Ablauf

1. Neuer Chat in einem leeren Ordner, ohne Internetsuche und ohne Zugriff auf dieses Repo, frühere Ergebnisse, Erinnerungen oder Skills
2. Nur der Text unter der Linie in `prompt.md`, keine Hilfe und keine Nachbesserung. Jedes Paar bekommt genau drei Läufe, jeden in einem neuen Chat
3. Alle drei Ergebnisse unverändert ablegen unter `ergebnisse/<JJJJ-MM-TT>-<modell>-<lauf>/index.html`, auch misslungene
4. Simon spielt jedes mindestens zweimal und bewertet es, möglichst ohne zu wissen, von welchem Modell es ist
5. Es zählt der mittlere Lauf. Beste und schlechteste Punktzahl stehen daneben

Dazu festhalten: genaues Modell, Programm mit Version, Denkstufe, verfügbare Werkzeuge (auch welcher Browser), Dauer und Verbrauch.

## Bewertung (je 0 bis 5 Punkte, Simon)

| Punkt | Frage |
|---|---|
| Läuft | Startet es, ist es ohne schwere Fehler durchspielbar? |
| Steuerung | Fühlen sich Figur und Kamera gut an? |
| Licht | Glaube ich, wann ich gesehen werde und wann nicht? |
| Wachen | Verhalten sie sich nachvollziehbar und glaubwürdig? |
| Level | Gibt es echte Wege und Entscheidungen, wirkt der Ort glaubwürdig? |
| Spannung | Macht es Spaß, will ich es noch einmal spielen? |
| Aussehen und Ton | Stimmung, Lesbarkeit, Klang |
| Auftrag | Wie viele der geforderten Punkte sind wirklich drin? |

0 heißt: fehlt oder unbrauchbar. 3 heißt: funktioniert gut, für ein kleines Hobbyspiel in Ordnung. 5 heißt: so gut wie in einem gekauften Spiel.

Höchstens 40 Punkte, dazu zwei Sätze: Was war das Beste, was hat gestört?
