# Petlibro Measurement Units  
  
Petlibro uses the following measurement units for measuring pet feed, pet weight, and fountain water. Each has it's own integer ID used in the API. Our `Unit` class (`from .const import Unit`) should be utilised when working with Petlibro measurement units.  
  
- **Cups:** `ID: 1`  
- **Ounces:** `ID: 2`  
- **Grams:** `ID: 3`  
- **Milliliters:** `ID: 4`  
- **Kilograms:** `ID: 5`  
- **Pounds:** `ID: 6`  
  
These are used across three contexts:  
- **Feeder/feeding units** – food quantity (cups / oz / g / mL)  
- **Fountain/drinking units** – water volume (mL / fluid ounces)  
- **Weight units** – pet weight (kg / lb)    
    
  
## Mass/Weight Terminology  
  
Home Assistant uses `UnitOfMass` (grams, ounces, pounds, etc) for *mass* units, but assigns these units to the `SensorDeviceClass.WEIGHT` / `NumberDeviceClass.WEIGHT` device classes.  
  
This is just a quirk in Home Assistant’s naming: the "weight" device class was named for the more colloquial use of the word representing _mass_, not force, and may be used interchangeably within this documentation.  
  
  
## Feeder / Feeding Units  
  
Petlibro stores feed amounts as **portions**, referenced in the API as `grain` or `grainNum`.  
  
Within the integration, **one portion** is treated as the base feed quantity. Each feed `Unit` member defines a conversion factor relative to **one portion**.  
  
Some devices use non-standard portion sizes (e.g. Air Smart Feeder). Those must define `self.feed_conv_factor` explicitly.  
  
By default, feeders can dispense up to 48 portions per feed (`from .const import DEFAULT_MAX_FEED_PORTIONS`). Devices with a non-standard limit (e.g. Air Smart Feeder) must define `self.max_feed_portions` explicitly.  
  
Example  
```python  
class AirSmartFeeder(Device):  
    def __init__(self, *args, **kwargs):  
        super().__init__(*args, **kwargs)  
        self.feed_conv_factor = 0.5 # each portion is half the default size  
        self.max_feed_portions = 16 # max portions per feed  
```  
  
Devices with standard portion values are pre-set within `devices/device.py`  
  
Feed units are referenced in the API as `feedUnitType`.  
  
```python  
>>> from .const import APIKey  
>>> APIKey.FEED_UNIT  
'feedUnitType'  
```  
  
<div style="font-size: 1.25em; font-weight: 600;">
Cups
</div>  
| Attribute             | Value                   |  
| --------------------- | ----------------------- |  
| **API ID**            | `1`                     |  
| **Conversion Factor** | `0.0833333333333333`    |  
| **Symbol**            | `'cups'`                |  
| **Device Class**      | `''`                    |  
| **Label**             | `'cups (US legal cup)'` |  
| **Unit Object**       | `Unit.CUPS`             |  
  
<div style="font-size: 1.25em; font-weight: 600;">
Ounces
</div>  
| Attribute             | Value          |  
| --------------------- | -------------- |  
| **API ID**            | `2`            |  
| **Conversion Factor** | `0.35`         |  
| **Symbol**            | `'oz'`         |  
| **Device Class**      | `'weight'`     |  
| **Label**             | `'oz (ounce)'` |  
| **Unit Object**       | `Unit.OUNCES`  |  
  
<div style="font-size: 1.25em; font-weight: 600;">
Grams
</div>  
| Attribute             | Value        |  
| --------------------- | ------------ |  
| **API ID**            | `3`          |  
| **Conversion Factor** | `10`         |  
| **Symbol**            | `'g'`        |  
| **Device Class**      | `'weight'`   |  
| **Label**             | `'g (gram)'` |  
| **Unit Object**       | `Unit.GRAMS` |  
  
<div style="font-size: 1.25em; font-weight: 600;">
Milliliters
</div> (feed volume)  
| Attribute             | Value               |  
| --------------------- | ------------------- |  
| **API ID**            | `4`                 |  
| **Conversion Factor** | `20`                |  
| **Symbol**            | `'mL'`              |  
| **Device Class**      | `'volume'`          |  
| **Label**             | `'mL (milliliter)'` |  
| **Unit Object**       | `Unit.MILLILITERS`  |  
  
  
## Fountain / Drinking Units  
  
Petlibro stores water amounts as **milliliters**, referenced in the API as `lowWater`, `todayTotalMl`, etc.  
  
Within the integration, **one milliliter** is treated as the base water quantity. Each water `Unit` member defines a conversion factor relative to **one milliliter**.  
  
Water units are referenced in the API as `waterUnitType`.  
  
```python  
>>> from .const import APIKey  
>>> APIKey.WATER_UNIT  
'waterUnitType'  
```  
  
<div style="font-size: 1.25em; font-weight: 600;">
Fluid Ounces
</div>  
| Attribute             | Value                     |  
| --------------------- | ------------------------- |  
| **API ID**            | `2`                       |  
| **Conversion Factor** | `0.033814`                |  
| **Symbol**            | `'fl. oz.'`               |  
| **Device Class**      | `'volume'`                |  
| **Label**             | `'fl. oz. (fluid ounce)'` |  
| **Unit Object**       | `Unit.WATER_OUNCES`       |  
  
<div style="font-size: 1.25em; font-weight: 600;">
Milliliters
</div> (water volume)  
| Attribute             | Value                    |  
| --------------------- | ------------------------ |  
| **API ID**            | `4`                      |  
| **Conversion Factor** | `1`                      |  
| **Symbol**            | `'mL'`                   |  
| **Device Class**      | `'volume'`               |  
| **Label**             | `'mL (milliliter)'`      |  
| **Unit Object**       | `Unit.WATER_MILLILITERS` |  
  
  
## Weight Units  
  
Petlibro stores weight amounts as **kilograms** for pets, or **grams** for fountains, and are referenced in the API as `weight`.  
  
Within the integration, **one kilogram** is treated as the base weight quantity. Each weight `Unit` member defines a conversion factor relative to **one kilogram**.  
  
Weight units are referenced in the API as `weightUnitType`.  
  
```python  
>>> from .const import APIKey  
>>> APIKey.WEIGHT_UNIT  
'weightUnitType'  
```  
  
<div style="font-size: 1.25em; font-weight: 600;">
Kilograms
</div>  
| Attribute             | Value             |  
| --------------------- | ----------------- |  
| **API ID**            | `5`               |  
| **Conversion Factor** | `1`               |  
| **Symbol**            | `'kg'`            |  
| **Device Class**      | `'weight'`        |  
| **Label**             | `'kg (kilogram)'` |  
| **Unit Object**       | `Unit.KILOGRAMS`  |  
  
<div style="font-size: 1.25em; font-weight: 600;">
Pounds
</div>  
| Attribute             | Value          |  
| --------------------- | -------------- |  
| **API ID**            | `6`            |  
| **Conversion Factor** | `2.20459`      |  
| **Symbol**            | `'lb'`         |  
| **Device Class**      | `'weight'`     |  
| **Label**             | `'lb (pound)'` |  
| **Unit Object**       | `Unit.POUNDS`  |  
  
  
  
# The Unit Class  
  
```python  
from .const import Unit  
```  
  
The `Unit` class extends Python’s [`IntEnum`](https://docs.python.org/3/library/enum.html#enum.IntEnum) with additional data and helpers for Petlibro measurement units.  
  
<div style="font-size: 1.25em; font-weight: 600;">
Members
</div>  
```python  
Unit.CUPS  
Unit.OUNCES  
Unit.GRAMS  
Unit.MILLILITERS  
Unit.KILOGRAMS  
Unit.POUNDS  
Unit.WATER_OUNCES  
Unit.WATER_MILLILITERS  
```  
  
<div style="font-size: 1.25em; font-weight: 600;">
Properties
</div>  
```python  
# Using Unit.GRAMS as an example.  
Unit.GRAMS.lower  
Unit.GRAMS.factor  
Unit.GRAMS.symbol  
Unit.GRAMS.device_class  
```  
  
<div style="font-size: 1.25em; font-weight: 600;">
Methods
</div>  
```python  
Unit.round(value, unit)  
Unit.convert_feed(value, from_unit, to_unit, rounded=False)  
```  
  
  
## `Unit.<member>`  
  
**API integer value** of the `Unit` member.  
  
<div style="font-size: 1.25em; font-weight: 600;">
Returns
</div>  
- **`int`**  
  
<div style="font-size: 1.25em; font-weight: 600;">
Example
</div>  
```python  
>>> Unit.OUNCES  
2  
>>> Unit.KILOGRAMS  
5  
>>> Unit.WATER_MILLILITERS  
4  
```  
  
  
## `Unit.<member>.value` (property)  
  
Native Enum `.value` property returning the raw internal value of the `Unit` member.  
  
$${\color{red}\text{This is } \textbf{not} \text{ guaranteed to be the same as the Petlibro API integer, because we have to de-alias some members internally.}}$$  
  
<div style="font-size: 1.25em; font-weight: 600;">
Returns
</div>  
- **`int`**  
  
<div style="font-size: 1.25em; font-weight: 600;">
Example
</div>  
```python  
>>> Unit.OUNCES.value  
2  
>>> Unit.WATER_MILLILITERS.value  
10 # incorrect API value  
>>> Unit.WATER_MILLILITERS  
4 # correct API value  
```  
  
<div style="font-size: 1.25em; font-weight: 600;">
Notes
</div>  
- Ounces (feed) and fluid ounces (water) both use API ID `2`.  
- Milliliters (feed) and milliliters (water) both use API ID `4`.  
- To avoid enum aliasing, `Unit.WATER_*` members use distinct _internal_ values.  
- $${\color{red}\textbf{Do not} \text{ rely on}}$$ `.value` $${\color{red}\text{for API IDs; use}}$$ `Unit.<member>` $${\color{red}\text{instead.}}$$  
  
  
## `Unit.<member>.lower` (property)  
  
Lowercase name of the `Unit` member.  
  
<div style="font-size: 1.25em; font-weight: 600;">
Returns
</div>  
- **`str`**  
  
<div style="font-size: 1.25em; font-weight: 600;">
Example
</div>  
```python  
>>> Unit.GRAMS.lower  
'grams'  
>>> Unit.WATER_MILLILITERS.lower  
'water_milliliters'  
>>> Unit.WATER_MILLILITERS.lower.removeprefix("water_")  
'milliliters'  
```  
  
  
## `Unit.<member>.factor` (property)  
  
Conversion factor of the `Unit` member.  
  
<div style="font-size: 1.25em; font-weight: 600;">
Returns
</div>  
- **`float | int`**  
  
<div style="font-size: 1.25em; font-weight: 600;">
Example
</div>  
```python  
>>> Unit.KILOGRAMS.factor  
1  
>>> Unit.OUNCES.factor  
0.35  
>>> Unit.CUPS.factor  
0.0833333333333333  
```  
  
  
## `Unit.<member>.symbol` (property)  
  
Display symbol of the `Unit` member.  
  
<div style="font-size: 1.25em; font-weight: 600;">
Returns
</div>  
- **`str`**  
  
<div style="font-size: 1.25em; font-weight: 600;">
Example
</div>  
```python  
>>> Unit.MILLILITERS.symbol  
'mL'  
>>> Unit.WATER_OUNCES.symbol  
'fl. oz.'  
>>> Unit.CUPS.symbol  
'cups'  
```  
  
  
## `Unit.<member>.device_class` (property)  
Device class for the `Unit` member.  
  
<div style="font-size: 1.25em; font-weight: 600;">
Returns
</div>  
- **`str`**  
  
<div style="font-size: 1.25em; font-weight: 600;">
Example
</div>  
```python  
>>> Unit.MILLILITERS.device_class  
'volume'  
>>> Unit.OUNCES.device_class  
'weight'  
>>> Unit.CUPS.device_class  
''  
```  
  
<div style="font-size: 1.25em; font-weight: 600;">
Notes
</div>  
- Cups are not supported as native units in Home Assistant, therefore `Unit.CUPS.device_class` is an empty string.  
  
  
## `Unit.round(value, unit)`  
Round a measurement value to the appropriate number of decimals for the given unit.  
  
<div style="font-size: 1.25em; font-weight: 600;">
Parameters
</div>  
- **`value`** (_float_, required)  
    Number to be rounded.  
- **`unit`** (_Unit.\<member>_, required)  
    Unit of measurement as a `Unit` member.  
  
<div style="font-size: 1.25em; font-weight: 600;">
Returns
</div>  
- **`float | int`**  
	Rounded value.  
  
<div style="font-size: 1.25em; font-weight: 600;">
Example
</div>  
```python  
>>> Unit.round(6.61577, Unit.POUNDS)  
6.62  
>>> Unit.round(2.66666666667, Unit.CUPS)  
2.667  
```  
  
<div style="font-size: 1.25em; font-weight: 600;">
Notes
</div>  
  
- `Unit.CUPS` → 3 decimals.  
- `Unit.OUNCES`, `Unit.POUNDS`, `Unit.KILOGRAMS`, `Unit.WATER_OUNCES` → 2 decimals.  
- All others → whole number  
  
  
## `Unit.convert_feed(value, from_unit, to_unit, rounded=False)`  
  
Converts between Petlibro **feeder/feeding** units.  
  
<div style="font-size: 1.25em; font-weight: 600;">
Parameters
</div>  
- **`value`** (_float_, required)  
    Number to be converted.  
  
- **`from_unit`** (_Unit.\<member>_ or _None_, required)  
    Source feeder/feeding measurement unit as a `Unit` member, or `None` for portions.  
  
- **`to_unit`** (_Unit.\<member>_ or _None_, required)  
    Target feeder/feeding measurement unit as a `Unit` member, or `None` for portions.  
  
- **`rounded`** (_bool_, optional, default `False`)  
    If `True`, applies `Unit.round()` to the result.  
    Conversions **to portions** always round to a whole number.  
  
<div style="font-size: 1.25em; font-weight: 600;">
Returns
</div>  
- **`float | int`**  
	Converted value.  
  
<div style="font-size: 1.25em; font-weight: 600;">
Example
</div>  
```python  
>>> Unit.convert_feed(6.61577, Unit.OUNCES, Unit.CUPS, True)  
1.575  
>>> Unit.convert_feed(2.123456, Unit.CUPS, Unit.MILLILITERS)  
509.62944  
>>> Unit.convert_feed(1.75, Unit.OUNCES, None)  
5 # portions  
```  
  
<div style="font-size: 1.25em; font-weight: 600;">
Notes
</div>  
- Only for **feeder** units.  
- For fountain/water and weight units, use Home Assistant’s converters:  
  
```python  
from homeassistant.util.unit_conversion import VolumeConverter, MassConverter  
```  
  
  
  
# Entity Unit Handling  
  
When a user changes a Petlibro measurement unit in the config/options flow:  
  
1. The integration updates its saved preference for:  
    - `feedUnitType`  
    - `waterUnitType`  
    - `weightUnitType`  
2. All entities that declare a relevant `petlibro_unit` are reloaded.  
3. Those entities:  
    - keep their **native_unit_of_measurement** in a consistent base unit (e.g. grams, milliliters, kilograms)  
    - update `suggested_unit_of_measurement` and state/value conversions to match the user’s preference  
    - remain compatible with Home Assistant statistics  
  
Entities must declare the **correct `petlibro_unit`**.  
  
  
## The `petlibro_unit` field  
  
Any entity whose unit should react to user-chosen Petlibro units must set `petlibro_unit` in its description:  
  
```python  
from .const import APIKey  
  
PetLibroSensorEntityDescription[GranarySmartCameraFeeder](  
	key="today_feeding_quantity_weight",  
	translation_key="today_feeding_quantity_weight",  
	name="Today Feeding Quantity (Weight)",  
	icon="mdi:scale",  
	device_class=SensorDeviceClass.WEIGHT,  
	state_class=SensorStateClass.TOTAL_INCREASING,  
	petlibro_unit=APIKey.FEED_UNIT  
)  
```  
  
<div style="font-size: 1.25em; font-weight: 600;">
Valid values
</div>  
- `APIKey.FEED_UNIT` – `"feedUnitType"`  
- `APIKey.WEIGHT_UNIT` – `"weightUnitType"`  
- `APIKey.WATER_UNIT` – `"waterUnitType"`  
  
You can also use the string literals directly, but prefer the enum:  
  
```python  
petlibro_unit="feedUnitType"  # equivalent, but less ideal  
```  
  
  
## Sensor Entities  
  
### Feeder / Feeding Sensors  
  
The [statistics](https://www.home-assistant.io/integrations/statistics) integration records historical sensor states.  
Because Petlibro feeders can represent feed quantities using either volume units (cups, mL) or mass units (g, oz), the integration exposes **two** sensors for feed quantities:  
  
- `<name> (Weight)`  
- `<name> (Volume)`  
  
Each one has a fixed native unit to ensure continuous statistics tracking.  
Note that changing units later does **not** retro-convert historical values, this is a limitation within Home Assistant.  
  
<div style="font-size: 1.25em; font-weight: 600;">
(Weight) entity attributes
</div>  
- **`native_value`** (_float_ or _int_)  
    Convert the raw API value to `Unit.GRAMS`  
  
- **`native_unit_of_measurement`** (_UnitOfMass.\<member>_)  
    `UnitOfMass.GRAMS`  
  
- **`suggested_unit_of_measurement`** (_UnitOfMass.\<member>_)  
    The user's chosen feed unit symbol if their feed unit is a unit of mass  
  
- **`device_class`** (_SensorDeviceClass.\<member>_)  
	`SensorDeviceClass.WEIGHT`  
  
- **`state_class`** (_SensorStateClass.\<member>_)  
	Set appropriately for the given sensor  
  
- **`extra_state_attributes`** (_dict_)  
	Expose conversions for grams and ounces  
  
- **`petlibro_unit`** (_APIKey.\<member>_)  
	`APIKey.FEED_UNIT`  
  
<div style="font-size: 1.25em; font-weight: 600;">
(Volume) entity attributes
</div>  
- **`native_value`** (_float_ or _int_)  
    Convert the raw API value to `Unit.MILLILITERS`  
  
- **`native_unit_of_measurement`** (_UnitOfMass.\<member>_)  
    `UnitOfVolume.MILLILITERS`  
  
- **`suggested_unit_of_measurement`** (_UnitOfMass.\<member>_)  
    The user's chosen feed unit symbol if their feed unit is **milliliters**  
  
- **`device_class`** (_SensorDeviceClass.\<member>_)  
	`SensorDeviceClass.VOLUME`  
  
- **`state_class`** (_SensorStateClass.\<member>_)  
	Set appropriately for the given sensor  
  
- **`extra_state_attributes`** (_dict_)  
	Expose conversions for cups and milliliters  
  
- **`petlibro_unit`** (_APIKey.\<member>_)  
	`APIKey.FEED_UNIT`  
  
<div style="font-size: 1.25em; font-weight: 600;">
Example
</div>  
```python  
from homeassistant.components.sensor.const import (  
    SensorStateClass,  
    SensorDeviceClass,  
)  
from homeassistant.const import UnitOfMass  
from .const import Unit, APIKey  
  
class PetLibroSensorEntity(PetLibroEntity, SensorEntity):  
	@property  
	def native_value(self):  
		# Convert portions -> grams  
		return Unit.convert_feed(  
			self.device.next_feed_quantity * self.device.feed_conv_factor,  
			from_unit=None, # portions  
			to_unit=Unit.GRAMS,  
			rounded=True,  
		)  
  
    @property  
    def suggested_unit_of_measurement(self):  
	    # Use HA’s UnitOfMass that matches the user selection, else None  
	    return getattr(UnitOfMass, self.member.feedUnitType.name, None)  
  
	@property  
	def extra_state_attributes(self):  
		portion = self.device.next_feed_quantity  
		# Convert portions -> grams and ounces  
		return {  
			unit.symbol: Unit.convert_feed(  
				self.device.next_feed_quantity * self.device.feed_conv_factor,  
				from_unit=None, # portions  
				to_unit=unit,  
				rounded=True  
			)  
			for unit in (Unit.GRAMS, Unit.OUNCES)  
		}  
  
  
DEVICE_SENSOR_MAP = {  
    GranarySmartFeeder: [  
		PetLibroSensorEntityDescription[GranarySmartFeeder](  
			key="next_feed_quantity_weight",  
			translation_key="next_feed_quantity_weight",  
			name="Next Feed Quantity (Weight)",  
			icon="mdi:calendar-arrow-right",  
			native_unit_of_measurement=UnitOfMass.GRAMS,  
			device_class=SensorDeviceClass.WEIGHT,  
			state_class=SensorStateClass.TOTAL,  
			petlibro_unit=APIKey.FEED_UNIT  
		)  
	]  
```  
  
### Fountain / Drinking Sensors  
  
Each sensor has a fixed native unit to ensure continuous statistics tracking.  
  
<div style="font-size: 1.25em; font-weight: 600;">
Entity attributes
</div>  
- **`native_value`** (_float_ | _int_)  
    The raw API value is likely already **milliliters** or **grams**  
    if not, convert to `UnitOfVolume.MILLILITERS` or `UnitOfMass.GRAMS`  
  
- **`native_unit_of_measurement`** (_UnitOfVolume.\<member>_)  
    `UnitOfVolume.MILLILITERS`  
  
- **`suggested_unit_of_measurement`** (_UnitOfVolume.\<member>_ | _Unit.\<member>.symbol_)  
    The user's chosen water unit symbol  
  
- **`device_class`** (_SensorDeviceClass.\<member>_)  
	`SensorDeviceClass.VOLUME`  
  
- **`state_class`** (_SensorStateClass.\<member>_)  
	Set appropriately for the given sensor  
  
- **`extra_state_attributes`** (_dict_)  
	Expose conversions for **milliliters** and **fluid ounces**  
  
- **`petlibro_unit`** (_APIKey.\<member>_)  
	`APIKey.WATER_UNIT`  
  
<div style="font-size: 1.25em; font-weight: 600;">
Example
</div>  
```python  
from homeassistant.components.sensor.const import (  
    SensorStateClass,  
    SensorDeviceClass,  
)  
from homeassistant.const import UnitOfVolume  
from homeassistant.util.unit_conversion import VolumeConverter  
from .const import Unit, APIKey, VALID_UNIT_TYPES  
  
class PetLibroSensorEntity(PetLibroEntity, SensorEntity):  
	@property  
	def native_value(self):  
		# Weight of the fountain water in grams (equivalent to milliliters)  
		return self.device.weight  
  
    @property  
    def suggested_unit_of_measurement(self):  
	    # The user's selected water unit symbol  
	    return self.member.waterUnitType.symbol  
  
	@property  
	def extra_state_attributes(self):  
		# Convert raw value -> fluid ounces and milliliters  
		return {  
			unit.symbol: VolumeConverter.convert(  
				value=self.device.weight, # weight in grams == milliliters  
				from_unit=UnitOfVolume.MILLILITERS,  
				to_unit=unit.symbol  
			)  
			for unit in VALID_UNIT_TYPES[APIKey.WATER_UNIT] if unit  
        }  
  
  
DEVICE_SENSOR_MAP = {  
    DockstreamSmartFountain: [  
		PetLibroSensorEntityDescription[DockstreamSmartFountain](  
			key="remaining_water",  
			translation_key="remaining_water",  
			name="Remaining Water",  
			icon="mdi:water",  
			native_unit_of_measurement=UnitOfVolume.MILLILITERS,  
			state_class=SensorStateClass.TOTAL,  
			device_class=SensorDeviceClass.VOLUME,  
			petlibro_unit=APIKey.WATER_UNIT  
		)  
	]  
```  
  
### Weight Sensors  
  
Each sensor has a fixed native unit to ensure continuous statistics tracking.  
  
<div style="font-size: 1.25em; font-weight: 600;">
Entity attributes
</div>  
- **`native_value`** (_float_ | _int_)  
    The raw API value is likely already **kilograms**  
    if not, convert to `UnitOfMass.KILOGRAMS` using `MassConverter`  
  
- **`native_unit_of_measurement`** (_UnitOfMass.\<member>_)  
    `UnitOfMass.KILOGRAMS`  
  
- **`suggested_unit_of_measurement`** (_UnitOfMass.\<member>_ | _Unit.\<member>.symbol_)  
    The user's chosen weight unit symbol  
  
- **`device_class`** (_SensorDeviceClass.\<member>_)  
	`SensorDeviceClass.WEIGHT`  
  
- **`state_class`** (_SensorStateClass.\<member>_)  
	Set appropriately for the given sensor  
  
- **`extra_state_attributes`** (_dict_)  
	Expose conversions for **pounds** and **kilograms**  
  
- **`petlibro_unit`** (_APIKey.\<member>_)  
	`APIKey.WEIGHT_UNIT`  
  
<div style="font-size: 1.25em; font-weight: 600;">
Example
</div>  
```python  
from homeassistant.components.sensor.const import (  
    SensorStateClass,  
    SensorDeviceClass,  
)  
from homeassistant.const import UnitOfMass  
from homeassistant.util.unit_conversion import MassConverter  
from .const import Unit, APIKey, VALID_UNIT_TYPES  
  
class PetLibroSensorEntity(PetLibroEntity, SensorEntity):  
	def __init__(self):  
		self.pet = get_pet() # Not yet implemented  
  
	@property  
	def native_value(self):  
		# Weight of the pet in kilograms  
		return self.pet.weight  
  
    @property  
    def suggested_unit_of_measurement(self):  
	    # The user's selected weight unit symbol  
	    return self.member.weightUnitType.symbol  
  
	@property  
	def extra_state_attributes(self):  
		# Convert raw value -> pounds and kilograms  
		return {  
			unit.symbol: MassConverter.convert(  
				value=self.pet.weight,  
				from_unit=UnitOfMass.KILOGRAMS,  
				to_unit=unit.symbol  
			)  
			for unit in VALID_UNIT_TYPES[APIKey.WEIGHT_UNIT] if unit  
        }  
  
  
PET_SENSOR_MAP = {  
    ExamplePet1: [  
		PetLibroSensorEntityDescription[ExamplePet1](  
			key="weight",  
			translation_key="weight",  
			name="Weight",  
			icon="mdi:scales",  
			native_unit_of_measurement=UnitOfMass.KILOGRAMS,  
			state_class=SensorStateClass.TOTAL,  
			device_class=SensorDeviceClass.WEIGHT,  
			petlibro_unit=APIKey.WEIGHT_UNIT  
		)  
	]  
```  
*(Pets are not yet implemented, this is just an example and is likely to change)*  
  
  
## Number Entities  
  
### Manual Feeding Number  
  
When "**cups**" are selected as the unit for pet food, Petlibro splits them into fractional portion sizes such as ¹/₁₂th of a cup, ¹/₂₄th of a cup.  
These portion sizes are difficult to represent in a number slider with human-readable states.  
  
```  
¹/₁₂ = 0.08333333333333  
¹/₂₄ = 0.04166666666667  
```  
  
For this reason, the number entity is disabled when "**cups**" are selected as the unit for pet food, and a select entity is used instead. *Unless* "Set Manual Feed amount by Portions" is enabled, then the number entity is used regardless.  
  
<div style="font-size: 1.25em; font-weight: 600;">
Entity attributes
</div>  
- **`native_value`** (_float_ | _int_)  
    Convert the API value to the user's feed unit  
    Or use the raw API value if **Portions** are enabled  
  
- **`native_unit_of_measurement`** (_Unit.\<member>.symbol_)  
	The user's feed unit symbol  
    Or `"portions"` if **Portions** are enabled  
  
- **`native_min_value`** (_float_ | _int_)  
	The user's feed unit conversion factor  
	Or `1` if **Portions** are enabled  
  
- **`native_max_value`** (_float_ | _int_)  
	The device's maximum feed portions converted to the user's feed unit  
	Or the device's maximum feed portions if **Portions** are enabled  
  
- **`native_step`** (_float_ | _int_)  
	The user's feed unit conversion factor  
	Or `1` if **Portions** are enabled  
  
- **`available`** (_bool_)  
	`False` if **Portions** are enabled, else `True`  
  
- **`entity_registry_visible_default`** (_bool_)  
	`False` if **Portions** are enabled, else `True`  
  
- **`entity_registry_enabled_default`** (_bool_)  
	`False` if **Portions** are enabled, else `True`  
  
- **`petlibro_unit`** (_APIKey.\<member>_)  
	`APIKey.FEED_UNIT`  
  
<div style="font-size: 1.25em; font-weight: 600;">
Entity methods
</div>  
- **`async_set_native_value`** (_float_ | _int_ -> _int_)  
	Convert the value to a raw API integer  
  
<div style="font-size: 1.25em; font-weight: 600;">
Example
</div>  
```python  
from homeassistant.components.number import NumberMode  
  
from .const import Unit, APIKey  
  
class PetLibroNumberEntity(PetLibroEntity, NumberEntity):  
	@property  
	def native_value(self):  
		return (  
			Unit.convert_feed(  
				self.device.manual_feed_quantity * self.device.feed_conv_factor,  
				None,  
				self.member.feedUnitType,  
				True  
			)  
			if not self.portions_enabled  
			else self.device.manual_feed_quantity  
		)  
  
    @property  
    def native_unit_of_measurement(self):  
		return (  
			self.member.feedUnitType.symbol  
			if not self.portions_enabled  
			else "portions"  
		)  
  
	@property  
	def native_min_value(self):  
		return (  
			self.member.feedUnitType.factor * self.device.feed_conv_factor  
			if not self.portions_enabled  
			else 1  
		)  
  
	@property  
	def native_max_value(self):  
		return (  
			Unit.round(  
				value=(  
					( self.member.feedUnitType.factor  
					* self.device.feed_conv_factor )  
					* self.device.max_feed_portions  
				),  
				unit=self.member.feedUnitType  
			)  
			if not self.portions_enabled  
			else self.device.max_feed_portions  
		)  
  
	@property  
	def native_step(self):  
		return (  
			self.member.feedUnitType.factor * self.device.feed_conv_factor  
			if not self.portions_enabled  
			else 1  
		)  
  
	@property  
	def available(self):  
		return self.enable_for_manual_feed  
	@property  
	def entity_registry_visible_default(self):  
		return self.enable_for_manual_feed  
	@property  
	def entity_registry_enabled_default(self):  
		return self.enable_for_manual_feed  
  
	async def async_set_native_value(self, value):  
		await (  
			self.device.set_manual_feed_quantity(  
				round(Unit.convert_feed(  
					value / self.device.feed_conv_factor,  
					from_unit=self.member.feedUnitType,  
					to_unit=None # portions  
				))  
				if not self.portions_enabled  
				else round(value)  
			)  
		)  
		self.async_write_ha_state()  
  
DEVICE_NUMBER_MAP = {  
	GranarySmartFeeder: [  
		PetLibroNumberEntityDescription[GranarySmartFeeder](  
			key="manual_feed_quantity",  
			translation_key="manual_feed_quantity",  
			name="Manual Feed Quantity",  
			icon="mdi:scale",  
			mode=NumberMode.SLIDER,  
			petlibro_unit=APIKey.FEED_UNIT  
		)  
	]  
```  
  
  
## Select Entities  
  
### Manual Feeding Select (cups)  
  
<div style="font-size: 1.25em; font-weight: 600;">
Entity attributes
</div>  
- **`options`** (_list_)  
    List of available portion sizes in **cups**, ascending  
  
- **`current_option`** (_str_)  
	Get the current option by mapping the API value to the **`options`** index -1  
  
- **`unit_of_measurement`** (_float_ | _int_)  
	`Unit.CUPS.symbol`  
  
- **`available`** (_bool_)  
	`True` if the user's feed unit is **cups** and **Portions** are disabled  
	else `False`  
  
- **`entity_registry_visible_default`** (_bool_)  
	`True` if the user's feed unit is **cups** and **Portions** are disabled  
	else `False`  
  
- **`entity_registry_enabled_default`** (_bool_)  
	`True` if the user's feed unit is **cups** and **Portions** are disabled  
	else `False`  
  
- **`petlibro_unit`** (_APIKey.\<member>_)  
	`APIKey.FEED_UNIT`  
  
<div style="font-size: 1.25em; font-weight: 600;">
Entity methods
</div>  
- **`async_select_option`** (_str_ -> _int_)  
	Get the API value by mapping the selection to the **`options`** index +1  
  
<div style="font-size: 1.25em; font-weight: 600;">
Example
</div>  
```python  
from .const import Unit, APIKey, DEFAULT_PORTIONS_IN_CUP  
  
class PetLibroSelectEntity(PetLibroEntity, SelectEntity):  
	@property  
	def options(self):  
		denominator = round(DEFAULT_PORTIONS_IN_CUP / self.device.feed_conv_factor)  
		max_portions = self.device.max_feed_portions  
		numerator_trans = str.maketrans("0123456789", "⁰¹²³⁴⁵⁶⁷⁸⁹")  
		denominator_trans = str.maketrans("0123456789", "₀₁₂₃₄₅₆₇₈₉")  
		options = []  
		for portion in range(1, max_portions + 1):  
			whole, remainder = divmod(portion, denominator)  
			if remainder == 0:  
				label = f"{whole}"  
			else:  
				num = str(remainder).translate(numerator_trans)  
				den = str(denominator).translate(denominator_trans)  
				label = f"{num}/{den}" if whole == 0 else f"{whole} {num}/{den}"  
			options.append(label)  
		return options  
  
	@property  
	def current_option(self):  
		return self.options[self.device.manual_feed_quantity - 1]  
  
	@property  
	def available(self):  
		return self.enable_for_manual_feed  
	@property  
	def entity_registry_visible_default(self):  
		return self.enable_for_manual_feed  
	@property  
	def entity_registry_enabled_default(self):  
		return self.enable_for_manual_feed  
  
	async def async_select_option(self, selection):  
		await self.device.set_manual_feed_quantity(  
			self.options.index(selection) + 1  
		)  
		self.async_write_ha_state()  
  
DEVICE_SELECT_MAP = {  
	GranarySmartFeeder: [  
		PetLibroSelectEntityDescription[GranarySmartFeeder](  
			key="manual_feed_quantity_cups",  
			translation_key="manual_feed_quantity_cups",  
			icon="mdi:scale",  
			unit_of_measurement=Unit.CUPS.symbol,  
			name="Manual Feed Quantity",  
			petlibro_unit=APIKey.FEED_UNIT  
		)  
	]  
```  
