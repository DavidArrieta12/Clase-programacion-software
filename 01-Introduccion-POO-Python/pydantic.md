# Introducción a Pydantic en Python

## ¿Qué es Pydantic?

Pydantic es una biblioteca de Python que permite la validación de datos y la creación de modelos de datos usando anotaciones de tipos (type hints). Es ampliamente utilizada en aplicaciones modernas, especialmente en frameworks como FastAPI, para asegurar que los datos recibidos y enviados cumplen con ciertas reglas y estructuras.

## ¿Por qué usar Pydantic?

- **Validación automática:** Verifica que los datos sean del tipo correcto (por ejemplo, que una edad sea un número entero).
- **Conversión de datos:** Convierte automáticamente tipos compatibles (por ejemplo, cadenas a números).
- **Modelos claros:** Permite definir la estructura de los datos de manera sencilla y legible.
- **Errores descriptivos:** Informa claramente si los datos no cumplen con las reglas.

## Ejemplo Básico

```python
from pydantic import BaseModel

class Persona(BaseModel):
    nombre: str
    edad: int

# Crear una instancia válida
persona = Persona(nombre="Ana", edad=22)
print(persona)

# Intentar crear una instancia inválida
try:
    persona_invalida = Persona(nombre="Luis", edad="veinticinco")
except Exception as e:
    print(e)
```

**Salida esperada:**
```
nombre='Ana' edad=22
1 validation error for Persona
edad
  value is not a valid integer (type=type_error.integer)
```

## Características Principales

- **Definición de modelos:** Usa clases que heredan de `BaseModel`.
- **Validación automática:** Al crear una instancia, Pydantic valida los tipos.
- **Valores por defecto y opcionales:** Puedes definir campos opcionales o con valores por defecto.
- **Anidamiento de modelos:** Un modelo puede contener otros modelos.

## Ejemplo con valores opcionales y validaciones

```python
from typing import Optional
from pydantic import BaseModel, Field

class Producto(BaseModel):
    nombre: str
    precio: float = Field(gt=0, description="El precio debe ser mayor que cero")
    descripcion: Optional[str] = None

producto = Producto(nombre="Laptop", precio=1500.0)
print(producto)
```

## ¿Dónde se usa Pydantic?

- **APIs modernas:** FastAPI utiliza Pydantic para validar datos de entrada y salida.
- **Procesamiento de datos:** Validar archivos JSON, datos de formularios, etc.
- **Aplicaciones empresariales:** Garantizar integridad y consistencia de la información.

## Ventajas para estudiantes

- **Menos errores:** Detecta problemas de datos antes de que causen fallos en el programa.
- **Código más limpio:** Separas la lógica de validación de la lógica de negocio.
- **Facilita el trabajo en equipo:** Todos entienden claramente la estructura de los datos.

## Recursos adicionales

- [Documentación oficial de Pydantic](https://docs.pydantic.dev/)
- [Ejemplos en FastAPI](https://fastapi.tiangolo.com/tutorial/body/)

---

