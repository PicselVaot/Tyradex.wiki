This page assumes you have already installed the library. If not, go to the "[Installing Tyradex](https://github.com/LassaInora/Tyradex/wiki/Installing-Tyradex)" Wiki page.

# Library Interface (Python API)
This allows deeper integration with your projects, such as bots, scripts, or data tools.

## Example of use
* Query a Pokémon by ID to get its French name.
```python
import Tyradex

pokemon = Tyradex.Pokemon.get(801)
print(f"{pokemon.name} :\n\tFrench: {pokemon.name.fr}\n\tJapan : {pokemon.name.jp}")
```

# Command Line Interface
The script allows you to request the API directly from the terminal.

## Example of use
* Show help: 
```cmd
python3 -m Tyradex --help
```
* Show version
```cmd
python3 -m Tyradex --version
```
* Query on an endpoint
```cmd
python3 -m Tyradex pokemon 801
```