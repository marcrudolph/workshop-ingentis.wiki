* Projektstruktur
* Coding Styles
* Grunt/Gulp
* Komponenteneinheitlichkeit zwischen den Projekten
* 3rd Parties einchecken vs. "live" referenzieren
* Testdriven vs. nicht



* Haskell vs. lowerCamel für Dateinamen -> color-picker.js vs. colorPicker.js  
  * Inkonsistentes Naming gibts in jedem Fall -> Konstruktoren bei Controllern, Verwendung von Direktiven, etc.
* IIFEs verwenden -> https://github.com/johnpapa/angular-styleguide#iife / 
* Strict Mode verwenden
* Single vs. Double Quotes?
* Routing Resolves nur mit Vorsicht (https://github.com/toddmotto/angularjs-styleguide#routing-resolves)
  * Tendenziell schlechteres UI-Erlebnis für den Nutzer
  * Im Problem und Fehlerfall deutlich schwerer nach zu vollziehen 
  * Inkonsistenzen, wenn's OK ist, Teile der Oberfläche nachzuladen
  * Besser so: https://github.com/johnpapa/angular-styleguide#data-services
  * Wenn, dann nur mit einer Resolve-Funktion á la https://github.com/toddmotto/angularjs-styleguide#routing-resolves
* Minification Safety
  * ng-annotate nutzen -> https://github.com/johnpapa/angular-styleguide#ng-annotate
  * Alternativ .$inject -> https://github.com/johnpapa/angular-styleguide#manually-identify-dependencies
* "src" oder "source" als Verzeichnisname?
* Templates und zugehörige Direktiven nebeneinander ins selbe Verzeichnis
* Technische Suffixe, wie z.B. "Ctrl" oder nicht?
* Bindable Members Up Top -> https://github.com/johnpapa/angular-styleguide#bindable-members-up-top
