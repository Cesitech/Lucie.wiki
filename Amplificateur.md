L'amplificateur retenu utilise le TDA7492 comme base. Voir la [Datasheet](http://www.st.com/content/ccc/resource/technical/document/datasheet/f4/3e/da/a3/97/e7/4f/8d/CD00205863.pdf/files/CD00205863.pdf/jcr:content/translations/en.CD00205863.pdf)

## Contrôle du volume
Le contrôle est numérique et peut être grossièrement géré par des ToR sur les pins Gain0 et Gain1, cependant pour des raisons de simplicités (et parce que l'ampli est fait comme ça) on le garde à fond et module plutôt le volume de sortie de la carte son. 

## Alimentation 
Entrée 12-28V -- direct sur batterie. Courant dépend des enceintes connectées. 

## Refroidissement
Testé en passif, le radiateur suffit. 