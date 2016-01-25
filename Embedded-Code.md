# Embedded Code
The code will be divided in three different layers:
* app
* hw_services
* libs

## app
### car controller
### remote controller
## hw_services
### display_vga
### hal_core
## libs
### state machine

Definición de la estructura TS_AUTOMATA para la máquina de estados.
```c
/*Definicion del tipo Maquina de Estados*/
typedef struct {
	  BYTE          id;             /* Identificador del automata */
	  BYTE 			id_estado_actual;
	  char        * nombre;         /* Nombre identificativo de depuraci¢n */
	  TPFN_EVE      StopCond;       /* Condici¢n necesaria para la ejecuci¢n */
	  TS_ESTADO   **estado;         /* Matriz de punteros a los ESTADOS */
} TS_AUTOMATA; 
```
En la macro para utilizar el  automata se define de la siguiente manera:
```c
#define FIN_AUTOMATA(nombre,ident, StopC)          \
	   ,NULL };                                \
	 const TS_AUTOMATA nombre =          \
      {ident, 0 ,#nombre, StopC, (TS_ESTADO **) x##nombre};
```
Como usamos el automata y la condición de Stop es E_nulo.
```c
FIN_AUTOMATA(car_logic,1,E_nulo)
```

Libreria

```c
void EjecutaAutomata(TS_AUTOMATA *elAutomata)
{
	TS_ESTADO **Indx;    /* Valor indice rastreador */
```
Se ejecuta la condición de Stop del automata que es E_nulo. Este retorna false.
```c
	if (elAutomata->StopCond())  return;
```

```c
	for (Indx = elAutomata->estado; *Indx != NULL; ++Indx)
	{
```
```c
	    if (elAutomata->id_estado_actual == (*Indx)->id)
	    {
```
```c
			EjecutaEstado(*Indx , elAutomata);
			return;
	    }
	}

}
```
```c
void EjecutaEstado(TS_ESTADO *elEstado , TS_AUTOMATA *elAutomata)
{
	TS_EVEACC *Indx;   /* Indice de rastreo */
```
```c
	(*elEstado->controles)();
```
```c
	for (Indx = elEstado->funcion; Indx->evento != NULL; ++Indx)
	{
```
```c
		if (Indx->evento() == TRUE)
		{
```
```c
			if (Indx->accion != NULL)
			{
				Indx->accion();
			}
```
```c
			if (Indx->id != elAutomata->id_estado_actual)
			{
				elAutomata->id_estado_actual = Indx->id;
				return;
			}

		}
	}
}
```

### circular buffer
![](D:\Mondragon\Asignaturas\1-Semestre\6.-MÉTODOS Y ESTÁNDARES DE PROGRAMACIÓN\remotCar.png)