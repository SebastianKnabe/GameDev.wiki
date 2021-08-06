# Quests
## Entwicklung

### Scriptable Object "QuestLog"
Enthält Liste mit Quests

### Scriptable Object "Quest"
**Attribute**
* String "Questtitel"
* String "Questbeschreibung"
* String? "Questfortschritt"
* bool "istErledigt"
* Int "Geldbelohnung"
* List<Items> "Itembelohnung"

**Methoden**
* ToString()
* FortschrittToString()
