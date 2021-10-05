# Block Pay

Con base a los requerimientos presentados por BIK Solutions y bajo la dirección de la compañía Ingeniería RRRR, se desarrolla un software descentralizado del control de pagos utilizando la filosofía blockchain. Como petición de BIK Solutions, para el almacenamientos y control óptimo de la información se usará la teoría de grafos para la implementación de la estructura de datos principal del programa - reemplazando la estructura de árboles usada en la versión anterior.

En el presente manual se busca brindar la información necesaria para el mantenimiento del software presentado. Para ello, se mostrarán las herramientas utilizadas durante el desarrollo, el diseño de software (diagramas de clases y diseño del grafo), funcionalidades básicas (diagramas del caso de uso), mapa o movilidad de la aplicación y requerimientos del software.

## Requerimientos mínimos:  
1. La estructura para guardar toda la información debe ser un grafo 
2. Las relaciones entre objetos deben guardarse como direcciones en memorias (no identificadores únicos) 
3. Cada usuario puede tener más de una billetera a su nombre, cada una con un identificador diferente 
4. Las transacciones y bloques deben hacer referencia a las billeteras más no a los usuarios 
5. Ya no habrá nodo “raíz” 