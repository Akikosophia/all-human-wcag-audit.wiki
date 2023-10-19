

# 1. Lighthouse Audit 

## Zara
<img width="1236" alt="Scherm­afbeelding 2023-10-16 om 11 29 25" src="https://github.com/Akikosophia/all-human-wcag-audit/assets/144008863/3ef11fa0-e7ff-4168-8ddb-5e6d265c0e13">

## Hema
<img width="1239" alt="Scherm­afbeelding 2023-10-16 om 11 39 50" src="https://github.com/Akikosophia/all-human-wcag-audit/assets/144008863/3e7314a4-88e7-44f4-96f7-325a5c08f7a8">


## S.E.W.
<img width="1240" alt="Scherm­afbeelding 2023-10-16 om 11 39 55" src="https://github.com/Akikosophia/all-human-wcag-audit/assets/144008863/f5d8aa0a-a82b-4c1c-b14b-f089081f21e6">


# Hema

<img width="550" alt="Scherm­afbeelding 2023-10-16 om 11 49 38" src="https://github.com/Akikosophia/all-human-wcag-audit/assets/144008863/f62507dc-779d-45d2-b561-86a8d509b19a">

## Aria
* Omschrijving: ze hebben geen aria toegevoegd aan de label. 
* Oplossing: div.inner.inner-full.animated-aria-label.required
<img width="533" alt="Scherm­afbeelding 2023-10-16 om 11 52 28" src="https://github.com/Akikosophia/all-human-wcag-audit/assets/144008863/442b7c2c-3f14-4c3a-bb5b-5bbd4442d070">

## Buttons
* Omschrijving: bij de button worden er meestal 1 tot 3 woorden gebruikt om te laten weten wat het is. Alleen hier is niet de juiste naamgeving voor gebruikt.
* Oplossing: shopping-cart#add-to-cart.btn.add-to-basket.js-add-to-cart
<img width="535" alt="Scherm­afbeelding 2023-10-16 om 11 54 09" src="https://github.com/Akikosophia/all-human-wcag-audit/assets/144008863/9d8a6a7b-d22d-4dfe-a9a1-469d13c10be6">

## IMG
* Omschrijving: Bij de images zijn er geen alt attributen voor gebruikt waardoor het niet duidelijk is wat de afbeelding is.
* Oplossing: <img scr="korting.png" alt="nu-korting"> <img scr="sale.png" alt="sale">
<img width="539" alt="Scherm­afbeelding 2023-10-16 om 11 54 45" src="https://github.com/Akikosophia/all-human-wcag-audit/assets/144008863/e247f6d1-2e56-4787-9b44-72bbb1752a99">

## Meta
* Omschrijving: de meta tag word gebruik zodat je de pagina in en uit kunt zoomen
* Oplossing: hier moet the <meta name="viewport"> inplaats van user-scalable="no" verwijderd word zodat je kunt in en uitzoomen.
<img width="538" alt="Scherm­afbeelding 2023-10-16 om 11 55 21" src="https://github.com/Akikosophia/all-human-wcag-audit/assets/144008863/50cc5831-6a8e-404b-8255-591e8391bbde">

## Contrast
* Omschrijving: het contrast van de tekst is te laag.
* Oplossing: Zorg voor een kleurcontrast van minimaal 4,5:1 voor kleine tekst of 3:1 voor grote tekst.
<img width="528" alt="Scherm­afbeelding 2023-10-16 om 12 47 15" src="https://github.com/Akikosophia/all-human-wcag-audit/assets/144008863/b2612616-7d6b-449b-977a-a858cc198e60">

## Navigatie
* Omschrijving: Hier hebben ze geen id gebruikt voor de navigatie.
* Oplossing: shopping-cart#
<img width="535" alt="Scherm­afbeelding 2023-10-16 om 12 53 16" src="https://github.com/Akikosophia/all-human-wcag-audit/assets/144008863/7cf7eb65-310d-4340-a908-bb26c1b66ace">

## Heading
* Omschrijving: Hier hebben ze de verkeerde header voor gebruikt
* Oplossing: H4 inplaats van H3
<img width="540" alt="Scherm­afbeelding 2023-10-19 om 10 35 20" src="https://github.com/Akikosophia/all-human-wcag-audit/assets/144008863/421625c2-94d0-45d6-8892-a73a849a3dea">

# Handmatige test

## Keyboard test
De keyboard test reageerde niet op de website van de Hema, daarom heb ik het nog getest op de website van de Zara en daar kwam wel een outline om de tekst heen te staan. De conclusie is dat het niet werkt op de Hema website.

##  Screenreader test
De screenreader (voice-over) deed het wel bij de homepage van de Hema alleen ging de voice over meteen alle informatie doorgeven van het account terwijl je dat niet wilt want je hebt nog niet aangegeven dat je dat wilt. 

De screenreader test op de website van een kleding item bij de Hema was nogal lastig omdat hij niet alles pakte soms sloeg hij tekst of buttons of labels over. Bij de website van de Zara ging het heel soepel hij pakte alle informatie die er was op van tekst naar buttons en ook de gekleurde items van de foto's.

## Heading and Landmarks
De heading heb ik bij de Hema website en ook bij de Zara website getest, sommige headers kon ik niet zien er zaten geen outline om de kopjes heen. Bij de landmarks van de Hema stond zag ik geen outline om de zoek balk. Bij de Landmarks van de website van de Zara zag ik alleen geen outline om de navigatie.

## Interactive Elements
De interactieve Elementen heb ik getest op de website van de Hema alleen de eerste button van de categorieën deed het en de buttons onderaan maar ook niet alle buttons. Bij de website van de Zara deden alle buttons het.


