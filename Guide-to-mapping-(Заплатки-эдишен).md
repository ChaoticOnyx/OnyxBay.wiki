Гайд ту заплатки фор даммис 101, или "мама я хочу рандомногенерируемую карту"

Создание заплаток со стороны кода - оч простая вещь, поэтому хватай кратко то, что надо сделать

Первый шаг:

Идешь в `code\game\map_ent` и создаешь там новый файл `map_YOURNAME.dm` где YOURNAME это название того, что ты будешь рандомно генерировать.
Если ты делаешь мапспецифик заплатку - рекомендую сделать этот файл в папке с картой, чтобы в случае, если мы будем выпиливать карту - у нас не осталось огрызок кода.

В этот файл кидаешь код что-то на подобии вот этого
```
	/obj/map_ent/yourname
		name = "yourname"
		icon_state = "yourname"
	
		var/ev_yourname
		var/ev_result
	
	/obj/map_ent/yourname/activate()
		var/target_yourname = ev_yourname
	
		if(!target_yourname)
			target_yourname = config.mapping.preferable_yourname
	
		if(target_yourname == MAP_YOURNAME_RANDOM)
			target_bar = pick(YOURVARIATION1, YOURVARIATION2, YOURVARIATION3)
	
		ev_result = "maps/[GLOB.using_map.path]/yourname/[target_yourname].dmm"
```
Где YOURNAME это, опять же, удобное название того, что ты будешь вставлять, например bridge, vault, admin-furry-stash
Где YOURVARIATION это возможные варианты твоей заплатки, об этом прямо сейчас.

Шаг один с половиной:

Открой `icons/misc/map_ent.dmi` и добавь иконку своей заплатке, не забудь ее назвать yourname

Шаг второй:

Надеюсь, ты уже все замаппил, иначе нахуй ты вообще это читаешь? Закинь все свои заплатки в карты по пути `mapname/yourname/`, чтобы было что-то вроде

`exodus/adminstash/bdsm-stash.dmm`

`exodus/adminstash/uwu-dungeon.dmm`

Так вот, открываешь `code/__defines/mapping.dm` и добавляешь свои дефайны заплаток сразу после последнего `#define MAP_`
В формате:
```
#define MAP_YOURNAME_VARIATIONNAME 	"variationname"
```
Где variationname это название твоей заплаточной карты без разрешения файла (т.е. не "furry-stash.dmm", а просто "furry-stash")
Например:
```
#define MAP_ADMINSTASH_BDSMSTASH 	"bdsm-stash"
```
Добавляешь так все замапленные заплатки.

НЕ ЗАБУДЬ ПОСЛЕ ДОБАВИТЬ ЕЩЕ
```
#define MAP_YOURNAME_RANDOM 	"random"
```
если ты хочешь, чтобы твоя заплатка могла выбираться рандомно.


Шаг три:

Все самое сложное позади, осталось лишь эту всю хуйню подключить.

Идешь в `code/datums/configuration/mapping_section.dm`
И в `/datum/configuration_section/mapping` прописываешь свою заплатку по умолчанию сразу после последнего `var/preferable_какое-то_название`
по типу
```
	var/preferable_yourname = MAP_YOURNAME_BASEVARIATION
```
Например:
```
	var/preferable_adminstash = MAP_ADMINSTASH_BDSMSTASH
```
Потом чуть ниже в `/datum/configuration_section/mapping/load_data(list/data)` добавляешь строку
```
	CONFIG_LOAD_STR(preferable_yourname, 	data["preferable_yourname"])
```
И потом еще чуть ниже 
```
	if(!(preferable_yourname in list(VARIATIONNAME1, VARIATIONNAME2, VARIATIONNAME3)))
		preferable_yourname = MAP_YOURNAME_BASEVARIATION
```
Например
```
	if(!(preferable_adminstash in list(MAP_ADMINSTASH_BDSMSTASH, MAP_ADMINSTASH_UWUDUNGEON)))
		preferable_adminstash = MAP_ADMINSTASH_BDSMSTASH
```

И последнее - не забудь добавить в `config/example/config.toml` новый конфиг в `[mapping]` секции по типу
```
	## Which yourname should be on map.
	## Pick one from: "variationname1", "variationname2", "variationname3"
	preferable_yourname = "basevariation"
```