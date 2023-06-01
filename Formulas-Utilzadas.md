## Ecuación de transferencia de calor:
Se utiliza para saber cuanto calor se transfiere del exterior del ambiente al interior en un cuarto cerrado 

**$$T_{int} = \frac{T_{ext} + Q_{total}}{(A \cdot U)}$$** 

**Donde:**
* $T_{int}$ es la temperatura interna del apartamento en grados Celsius. 
* $T_{ext}$ es la temperatura ambiente externa en grados Celsius. 
* $Q_{total}$ es la ganancia de calor total en el apartamento en vatios. Se calcula como la suma de las ganancias de calor debidas a la radiación solar y la presencia de personas. 
* $A$ es el área total de la superficie del apartamento en metros cuadrados. 
* $U$ es el coeficiente de transferencia de calor global en vatios por metro cuadrado y grado Celsius. 

## Area Superficial del Prisma pentagonal
Se utiliza para hallar el area de todo el edificio

**$$As= 5a(h + (\frac{5}{4})\cdot ap)$$**

**Donde:**
* $a$ es la medida de un lado de la base pentagonal del prisma. 
* $l$ es la medida de la altura del prisma (es decir, la distancia entre las bases pentagonales). 
* $p$ es la medida del perímetro de la base pentagonal. 
* $ap$ es la medida de la apotema de la base pentagonal (es decir, la distancia desde el centro de la base pentagonal hasta uno de los lados)
las medidas son: 
* $h=(7*3m)=21m$
* $Ap=37.42$
* $L=44$

![prisma](https://github.com/d3vjh/HabitabilityBuilding/assets/92498586/0c39ac38-2040-4bd5-bf70-a9fc86269728)

## fórmula del índice de vestimenta (Icl)
Se utiliza para hallar cuantos vatios produce una persona dependiendo de la ropa que use

$$**Icl = 0.155 × Clo^{0.425} × (\frac{1.0 }{ (1.0 + 0.09115 × \sqrt{m})})**$$

Lo convierto en vatios:
 
**$$Q = \frac{(T - Ta)}{Icl}$$**

**Donde:**
* $T$ es la temperatura de la piel en grados Celsius (aproximadamente 33°C en reposo). 
* $Ta$ es la temperatura ambiente en grados Celsius. 
* $Icl$ es el índice de vestimenta obtenido anteriormente. 

![tabla](https://github.com/d3vjh/HabitabilityBuilding/assets/92498586/0a5b1186-dcf9-4131-8fa1-048fcb1a6dfb)

## ganancias de calor debidas a la radiación solar
Se calcula en vatios de cuanto calor se transmite en promedio en bogota para un edificio con las dimenciones antes calculadas

**$$Qs = A * Rs * η$$**

**Donde:**  
* $A$ es el área de la superficie que recibe la radiación solar en metros cuadrados. 
* $Rs$ es la radiación solar incidente en watts por metro cuadrado. 
* $η$ es la eficiencia de absorción de la superficie. (30% en promedio) 

Suponemos que a cada apartamento le llega la misma cantidad de radiación a sus paredes

$5$ apartamentos por piso $\times 7$ niveles $= 35$ apartamentos totales 

$$\frac{11928.4 m^2}{35} = 340.811 m^2 $$

$$Qs = \frac{(340.811 m² * 4033.3 \frac{Wh}{m^2} * 0.3)}{24 h} = 17182.413 W$$

![radiacion](https://github.com/d3vjh/HabitabilityBuilding/assets/92498586/127c6f99-9722-45d5-926a-9ba89e50c63f)


## ley de Fourier del calor
Transferencia de calor entre paredes y pisos

$$Q=\frac{k \cdot A \cdot \Delta T}{d}$$

**Donde:**
* $Q$ es la cantidad de calor que se transfiere 
* $K$ es el coeficiente de conductividad térmica del hormigón 1.7 W/(m·K)
* $A$ es la superficie de contacto entre las paredes y pisos
* $ΔT$ es la diferencia de temperatura entre las dos paredes en C° (TemperaturaApartamento1 – TemperaturaApartamento2) 
* $D$ es el espesor de las dos paredes (se tomo $0.1m$ en base a lo minimo que deben tener las construcciones en ese matrial en colombia)

Se debe tener en cuenta las siguinetes superficies de contacto entre los diferentes apartamentos

* $17m*3m=51m^2$ pared apartamento pequeño
* $11.5m*3m=34.5m^2$ pared apartamento mediano 
* $17m*21m= 357m^2$ piso apartamento pequeño 
* $17m*23m=391m^2$ piso apartamento mediano
* $21m*23m= 483m^2$ piso apartamento grande

![1](https://github.com/d3vjh/HabitabilityBuilding/assets/92498586/5918c507-eb96-460c-963d-f0cf75e465f9)

![2](https://github.com/d3vjh/HabitabilityBuilding/assets/92498586/482186d3-14ce-4ddf-a555-6014ab2644be)

## Zona termal confortable 
La Temperaturas (ambiente) entre los $15.9 ºC$ y $17.1 ºC$, con una humedad relativa de $20\%$ a $80\%$ es considerada comoda para habitar un lugar

![confort](https://github.com/d3vjh/HabitabilityBuilding/assets/92498586/dd342467-608e-42b4-a8e7-08e8c68d8325)


 
