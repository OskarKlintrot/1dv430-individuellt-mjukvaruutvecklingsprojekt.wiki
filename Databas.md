## Fysisk modell
![Fysisk modell](https://github.com/1dv430/oklib08-project/blob/master/Documentation/model.png)

## Tabellprecisering
![Tabellprecisering](https://github.com/1dv430/oklib08-project/blob/master/Documentation/tabellprecisering.png)

## Exempeldata
### Room
<img src="https://github.com/1dv430/oklib08-project/blob/master/Documentation/exampleRoom.png" height="150">
### Temperature
<img src="https://github.com/1dv430/oklib08-project/blob/master/Documentation/exampleTemp.png" height="150">

## Diagram från MS SQL Server Management
![Database diagram](https://github.com/1dv430/oklib08-project/blob/master/Documentation/diagram.png)

## Lagrade procedurer och triggers
| Nr | Namn | Användningsområde | Kommentar |
|----|------|-------------------|-----------|
| 1 | ups_ReadLatestTemperature | Retunerar senaste temperaturerna |  SPROC |
| 2 | ups_ReadRoom | Retunerar ett eller flera rum | SPROC |
| 3 | ups_ReadTemperature | Retunerar en eller flera temperaturer för ett rum | SPROC |
| 4 | usp_InsertTemperature | Lägger till en temperatur i databasen | SPROC |
| 5 | usp_UpdateRoom | Uppdaterar ett rum i databasen | SPROC |
| 6 | UpdateLastTemp | Uppdaterar Room med senast avlästa temperaturen för respektive rum | Trigger |

## Referentiell Intigritet
| Relation | Relationstyp | RI | Delete | Update |
|----------|--------------|:--:|--------|--------|
| Room &#8658; Temperature | 1:n | X |  No Action | No Action |