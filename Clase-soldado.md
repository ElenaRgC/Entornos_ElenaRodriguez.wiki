# Clase soldado

## Atributos
```
    var nombre = ""
    var fuerza: Int=0
    var vida: Int=0
```

Según los requisitos, los soldados debían tener un nombre, una fuerza y una vida. Además, deberán pertenecer a un [ejército](https://github.com/ElenaRgC/Entornos_ElenaRodriguez/wiki/Clase-ej%C3%A9rcito#clase-ej%C3%A9rcito).
## Constructor

```
    constructor(){}

    constructor(nombre: String) {
        this.nombre = nombre
        fuerza = Random.nextInt(1,101)
        vida = Random.nextInt(1,101)
    }
```

Los soldados tendrán un constructor vacío, que permitirán modificar sus atributos con un `get` y un constructor que solicita su nombre y les otorga una fuerza y una vida aleatorias entre 1 y 100.
