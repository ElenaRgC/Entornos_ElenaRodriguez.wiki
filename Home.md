# Batalla Cristianos Musulmanes

En este ejercicio se debían resolver una serie de requisitos, indicados en el [README](https://github.com/ElenaRgC/Entornos_ElenaRodriguez#readme) del repositorio.

## Función Principal

``` 
    var ejercitoCristiano = Ejercito("Cristiano", "Alfonso X")
    ejercitoCristiano.crearSoldados(nombresCristianos)

    var ejercitoIslamico = Ejercito("Islamico", "Yusuf")
    ejercitoIslamico.crearSoldados(nombresIslamicos)
```

En la función principal se crearán dos instancias de la clase Ejército, que serán las que combatirán según lo que especificaban los requisitos.

A estos ejércitos se les añaden sus soldados, con unos nombres dados por una array creada previamente.

```
do {
        var soldadoCristiano = ejercitoCristiano.escogerSoldado()
        var soldadoIslamico = ejercitoIslamico.escogerSoldado()

        println("El soldado ${soldadoCristiano.nombre} se enfrenta a ${soldadoIslamico.nombre} ")

            soldadoCristiano.vida -= soldadoCristiano.fuerza - soldadoIslamico.fuerza
            soldadoIslamico.vida -= soldadoIslamico.fuerza - soldadoCristiano.fuerza


        if (soldadoCristiano.fuerza > soldadoIslamico.fuerza) {
            println("Ha ganado ${soldadoCristiano.nombre} y le queda ${soldadoCristiano.vida} puntos de vida")
            if (soldadoCristiano.vida <= 0){
                ejercitoCristiano.soldados.remove(soldadoCristiano)
                println("Pero ha muerto en la batalla porque no le queda más vida")
            }
        }else{
            ejercitoCristiano.soldados.remove(soldadoCristiano)
            println("Ha ganado ${soldadoIslamico.nombre} y le queda ${soldadoIslamico.vida} puntos de vida")
            if (soldadoIslamico.vida <= 0){
                ejercitoIslamico.soldados.remove(soldadoIslamico)
                println("Pero ha muerto en la batalla porque no le queda más vida")
            }
        }

        println("${ejercitoCristiano.jefe} dice que a su ejército le quedan ${ejercitoCristiano.soldados.size} soldados vivos")
        println("${ejercitoIslamico.jefe} dice que a su ejército le quedan ${ejercitoIslamico.soldados.size} soldados vivos")

    }while (ejercitoCristiano.soldados.isNotEmpty() && ejercitoIslamico.soldados.isNotEmpty())
```

El resto de la función se encuentra bajo un bucle `do()`, que seguirá funcionando mientras al menos quede vivo un soldado en alguno de los ejércitos.

## Clase Soldado

Échale un vistazo a la [clase soldado](https://github.com/ElenaRgC/Entornos_ElenaRodriguez/wiki/Clase-soldado#clase-soldado).

## Clase Ejército 

Échale un vistazo a la [clase ejército](https://github.com/ElenaRgC/Entornos_ElenaRodriguez/wiki/Clase-ej%C3%A9rcito#clase-ej%C3%A9rcito).