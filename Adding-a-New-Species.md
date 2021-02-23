For new species or organism such as corn or pennycress:
1. Open up the `rsa-gui` application
2. Navigate to `Add Metadata` > `Add Organism`.
3. A new window will appear with two required fields: `name` & `code`.

The name is the alias you want to call it (e.g., corn).
The code is a two-character length alias for the organism, often the initial of the species. (e.g., corn is encoded as Zm for _Zea mays_).

*Remember* to add an entry into the `default.properties` file. The list is comma separated.
```properties
species_names=corn,pennycress
species_codes=Zm,Ta
```
The properties file is loaded when the application starts, so restart it after any changes.