---
title: "MVP Colas"
tags:
  - io2
  - semestre-vii
  - teoria-de-colas
---

1. crisis y cuellos: se situa en el sismo de venezuela y se necesita saber distribuir el equipo de los voluntariados
2. modelos de cola: M/M/c:GD/infinito/infinito

M -> Llegada Poisson
M -> Servicio exponencial
c -> Estaciones 
GD -> Disciplina general
infinito/infinito -> capacidad infinita

cuando ocurre un cuello de botella tira de las formulas de erlangs 

 3. motor web

Se desarrollo una aplicacion web la cual automatiza este proceso
3 fases:
fase critica: 72h
fase 1-2 sem: fase de estabilizacion
fase 3 sem: fase de recuperacion

 4. costes y sociedad
 
 el coste es lo que se le da a los voluntarios y sociedad tiene que ver con los voluntarios 
 
 5. limitaciones del sistema
porque utilizar M/M/c y no M/M/1, eso pasa porque se necesitan mas mesas para atender a mas cantidad de gente

c -> cantidad de mesas
p  -> tiempo de mesa ocupada
p0 -> tiempo que la mesa va a estar libre
pwait -> formula de erlangs: tiempo que la persona espera en la cola 
lq -> longitud de la fila, esta variable es util para medir es costo (sufrimiento) social de las personas para poder ser atendidas
wq (min): tiempo de espera en la fila
L: familias en el sistema
W (min): tiempo de espera en que su familia pasa en el centro de acopio
TC ($/h): costo por estacion abierta