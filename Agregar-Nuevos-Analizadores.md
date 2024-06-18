
#### Agregar Nuevos Analizadores
```markdown
# Agregar Nuevos Analizadores

Para extender la funcionalidad de `jpcli`, puedes agregar nuevos analizadores para manejar comandos adicionales.

### Paso a Paso

1. **Crear un Nuevo Analizador**: Crea un nuevo archivo en el directorio `jpcli/parsers`, por ejemplo, `df_parser.py`.

2. **Definir la Función de Análisis**: Implementa la lógica de análisis para el nuevo comando en el archivo `df_parser.py`.

3. **Registrar el Analizador**: Actualiza la función `parse_command_output` en `main.py` para incluir el nuevo analizador.

### Ejemplo

#### df_parser.py
```python
def parse(command_output):
    lines = command_output.splitlines()
    data = []
    headers = [header.strip() for header in lines[0].split()]
    for line in lines[1:]:
        if not line.strip():
            continue
        values = line.split()
        entry = {headers[i]: values[i] for i in range(len(headers))}
        data.append(entry)
    return data
