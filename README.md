# Repositorio-de-introduccion-Markdown
Repositorio-de-introduccion-Markdown 2ASIR

# Ejercicios #

**Texto en negrita**

*Texto en cursiva*

texto `resaltado`

```
Bloque de codigo
```

```bash

Bloque de codigo para bash
#!/bin/bash
echo "Hola mundo"

```

```python

 Para phyton

celsius = float(input('Introduce una temperatura en grados Celsius: '))
farenheit = (1.8 * celsius) + 32
print(f'La temperatura en grados Farenheit es: {farenheit}')
```

```yaml

Para YAML 

version: '3'

services: 
  apache:
    build: ./apache
    ports: 
      - 80:80
    volumes:
      - ./src:/var/www/html
```


***Para añadir enlaces***



[Nombre que quieras poner EJ: celiabvilas web](https://iescelia.org)

Enlaces a la página web del [IES Celia Viñas][1] y a [GitHub][2].

[1]: https://iescelia.org
[2]: https://github.com

*Añadiendo un ! delante se combierte en imagen*

![](https://iescelia.org/web/wp-content/uploads/2012/05/iescelia_1950.jpg)

