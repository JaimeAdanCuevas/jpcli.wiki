## ## Requisitos
Python 3.6 o superior.


#### Uso Básico
```markdown
# Uso Básico

`jpcli` se puede usar para ejecutar comandos de Linux y analizar su salida. Aquí hay algunos ejemplos de cómo usarlo.

### Ejemplo en la Línea de Comandos

```sh
# Analizar la salida de lsmem
jpcli lsmem

# Analizar la salida de free
jpcli free

Ejemplo en un Script de Python

from jpcli.main import jpcli
import json

# Ejemplo para el comando lsmem
parsed_data = jpcli('lsmem')
print(json.dumps(parsed_data, indent=2))

print("\n\n")

# Ejemplo para el comando free
parsed_data = jpcli('free')
print(json.dumps(parsed_data, indent=2))

