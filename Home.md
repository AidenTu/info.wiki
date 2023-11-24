Welcome to the info wiki!

Notion workdays
```
dateBetween(prop("Date").dateEnd(), prop("Date").dateStart(), "days") + 1 - (dateBetween(prop("Date").dateEnd(), prop("Date").dateStart(), "weeks") * 2 + min(max(prop("Date").dateStart().day() + dateBetween(prop("Date").dateEnd(), prop("Date").dateStart(), "days") % 7 - 5, 0), 2))
```