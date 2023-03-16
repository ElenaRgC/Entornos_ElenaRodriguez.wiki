# Clase ejército

## Atributos

```
    var nombre: String = ""
    var jefe: String = ""
    var soldados = ArrayList<Soldado>()
```

El ejército tendrá un nombre, un jefe y un conjunto de [soldados](https://github.com/ElenaRgC/Entornos_ElenaRodriguez/wiki/Clase-soldado#clase-soldado) en una `ArrayList()`.

## Constructor

```
    constructor() {}

    constructor(nombre: String, jefe: String) {
        this.nombre = nombre
        this.jefe = jefe
        }
```

El ejército tendrá dos constructores, uno vacío, y otro que permitirá introducir su nombre y su jefe como parámetros.

## Métodos

### Crear Soldados

```
    fun crearSoldados(nombres:List<String>){
        for (i in 1 .. 10){
            var nombreAleatorio = nombres[Random.nextInt(nombres.size)]
            soldados.add(Soldado(nombreAleatorio))
        }
    }
```

Esta función añadirá [soldados](https://github.com/ElenaRgC/Entornos_ElenaRodriguez/wiki/Clase-soldado#clase-soldado) aleatorios al `ArrayList()` definido en los atributos.

### Escoger Soldado

```
    fun escogerSoldado():Soldado{
        var soldadoAleatorio = Random.nextInt(soldados.size)
        return soldados[soldadoAleatorio]
    }
```

Esta función seleccionará un [soldado](https://github.com/ElenaRgC/Entornos_ElenaRodriguez/wiki/Clase-soldado#clase-soldado) aleatorio que combatirá en la [función principal](https://github.com/ElenaRgC/Entornos_ElenaRodriguez/wiki#funci%C3%B3n-principal).