# Report of the first three months of the project

**BAM Model Theory:**
> **[1]** Gatti, D. D., Desiderio, S., Gaffeo, E., Cirillo, P., & Gallegati, M. (2011). Macroeconomics from the Bottom-up (Vol. 1). Springer Science & Business Media.

**Original NetLogo Model:**
> **[2]** Platas-López, A., Guerra-Hernández, A., Cruz-Ramírez, N., Quiroz-Castellanos, M., Grimaldo, F., Paolucci, M., & Cecconi, F. (2020). Towards an Agent-Based Model for the Analysis of Macroeconomic Signals. In Intuitionistic and Type-2 Fuzzy Logic Enhancements in Neural and Optimization Algorithms: Theory and Applications (pp. 551-565). Springer, Cham.


## Step #1, Understanding the model
The first step of the project investigated the simulation architecture and internal dynamics. 
The simulation is based on three main entities:

* **Houselholds**, the entities that consume and offer labour 
* **Firms**, those who turn the workforce into goods 
* **Banks**, offer loans to firms

The entities interact with each other in 3 environments according to the conceptualization of the BAM model:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/d6jyWHK/Annotazione-2020-05-06-095408.png" alt="Annotazione-2020-05-06-095408" border="0"></a>
_Source: [2] pp. 4_

## Step #2, Understanding stochasticity
The second step was to check the stochasticity of the model. We know that the model has elements of stochasticity, but the question is how much they affect the model. 

Elements with stochastic properties are:
* Choice of wages, `wages-shock-xi`.
* Contractual interest rate offered by banks to firms, `interest-shock-phi`.
* Prices, `price-shock-eta`.
* Quantity to produce, `production-shock-rho`.

To verify this, 1000 simulations were run with the default parameters and collecting some indicators as output. If we imagine the output as a tensor, the `x axis` represents the `ticks`, the `y axis` represents the `value of the variable` and the `z axis` represents `the values of x and y for each run`. The following graphs show some indicators calculated by compressing the `z-axis`.

<a href="https://ibb.co/ThQLR6s"><img src="https://i.ibb.co/4NbdMzH/Annotazione-2020-05-06-103640.png" alt="Annotazione-2020-05-06-103640" border="0"></a>

<a href="https://ibb.co/ySSbpSH"><img src="https://i.ibb.co/0ttdKtH/Annotazione-2020-05-06-103659.png" alt="Annotazione-2020-05-06-103659" border="0"></a>

<a href="https://ibb.co/gSzFnzB"><img src="https://i.ibb.co/fk4Gc4P/Annotazione-2020-05-06-103714.png" alt="Annotazione-2020-05-06-103714" border="0"></a>

<a href="https://ibb.co/VgQ4r4G"><img src="https://i.ibb.co/LxJ7b7y/Annotazione-2020-05-06-103730.png" alt="Annotazione-2020-05-06-103730" border="0"></a>

## Step #3

Cosa avviene nei primi 150 tick?

## Step #4

Nuova simulazione run#6 con parametri specifici

## Step #5

Clusterizzazione
Trovati Bug
Classificazione

***
