## Donner une date valide à Horizon Bot

Dans certaines commandes, comme les rappels (`/reminders`) ou les eclasses (`/eclass`), il faut donner une date au bot. Voici les différents formats acceptés. Si vous spécifiez un jour sans heure, alors l'heure sera définie à midi automatiquement.
Exemples de dates reconnues :
- `aujourd'hui`, `aujourd'hui à 14h30`, `ajrd`, `ajrd à 8h`
- `demain`, `dm`
- `après-demain`, `apdm`, `apres demain à minuit`
- `samedi soir`, `dimanche à 19h`
- `14/08/2024 aprem`, `mardi après-midi`
- `lundi`, `mardi`, `mercredi`, `jeudi`, `vendredi`, `samedi`, `dimanche`
- `lundi prochain`, `mardi prochain`, `mercredi prochain`, `jeudi prochain`, `vendredi prochain`, `samedi prochain`, `dimanche prochain`
- `dans 2 semaines`
- `jeudi dernier`
- `il y a 5 jours`
- `dans 4 jours`
- `dd/MM`, `dd/MM/yy`, `dd/MM/yyyy`
- `le 10 septembre à midi`, `le 20 janvier matin`


- `matin` : à 8h00
- `midi` : à 12h00
- `après-midi` : à 14h00
- `soir` : à 18h00
- `minuit` : à 00h00

Beaucoup d'autres formats sont valides et acceptés, en général ce qui fonctionne en langage naturel fonctionnera ici. Si vous avez un doute, utilisez le format `dd/MM HH:mm`, qui fonctionnera toujours.

[Voir le code](https://github.com/horizon-efrei/HorizonBot/blob/03e3fb8d474c72e3b785544e7a71a08fdf9dda19/src/lib/resolvers/date.ts#L12)
[Librairie utilisée pour la reconnaissance](https://github.com/wanasit/chrono)