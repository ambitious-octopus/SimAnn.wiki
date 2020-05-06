# Report of the first three months of the project

Author: Francesco Mattioli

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

In general, all indicators show stability reflecting an inflationary economy and a low stochasticity between runs. The `unemployment rate`, on the other hand, shows strong rhythmic instability, in the first 150 ticks and then stabilizes. This factor suggested the study of the model from the point of view of the first 150 ticks of the `unemployment rate`.

## Step #3 Run#6

In order to further study the unemployment rate, a new simulation **[run#6]** was generated using the following parameters:

`["credit-market-H" 2 4 6 8 10]`
`["number-of-firms" 50 100 200 400 800]`
`["production-shock-rho" 0.1]`
`["v" 0.13 0.23 0.43 0.63 0.83]`
`["price-shock-eta" 0.1]`
`["wages-shock-xi" 0.05]`
`["labor-market-M" 2 4 6 8 10]`
`["dividends-delta" 0.05 0.15 0.25 0.35 0.45]`
`["beta" 0.87]`
`["interest-shock-phi" 0.1]`
`["goods-market-Z" 2 5 8 11 14]`
`["size-replacing-firms" 0.10 0.20 0.30 0.40 0.50]`

Only the first 150 ticks of the unemployment rate were taken as output, for a total of 78125 runs.

## Step #4 Divergence from default curve

The first step was to define a topos curve that describes the behavior of the unemployment rate with default paremeters for the first 150 tick. Second, using two methods distance indexes of each run#6 curve have been extracted according to the topos curve. Methods:

1. **Dynamic time warping**
2. **Discrete Frechet Distance**

The validity of the indicators was analysed, only the Discrete Frechet Distance (dfd) proved discriminatory. 90% of the run#6 curves have a dfd value lower than 0.2, indicating that they are very similar to the topos curve generated with the default values. Curves with a dfd value greater than 0.2 have been set aside and a subset has been created (Subset dfd).  

## Step #5 Subset dfd analysis

Various classification algorithms have been tested on subset #1:
### Kmeans

<a href="https://ibb.co/k0BYdWk"><img src="https://i.ibb.co/bLmpf8q/Annotazione-2020-05-06-112442.png" alt="Annotazione-2020-05-06-112442" border="0"></a>

<a href="https://ibb.co/6JcbW5n"><img src="https://i.ibb.co/JFW2sPB/Annotazione-2020-05-06-112456.png" alt="Annotazione-2020-05-06-112456" border="0"></a>

the clustering shows 4 groups of curves.. Then for each cluster a polynomial regression was tested (through the generation parameters). From this clustering emerges a set of curves (cluster 4) that are generated by a simulation bug.

### DBSCAN

<a href="https://ibb.co/THvdxjx"><img src="https://i.ibb.co/p305BVB/Annotazione-2020-05-06-113434.png" alt="Annotazione-2020-05-06-113434" border="0"></a>

Through clustering with the DBSCAN algorithm an additional group with curves generated by a bug emerges (cluster 1).

## Step #6 Bug Detection

Since the bug problem generated errors in the clustering, all bugs were eliminated through the gradient calculation. 

<a href="https://ibb.co/D1XnY8z"><img src="https://i.ibb.co/8m3VbdN/Annotazione-2020-05-06-114435.png" alt="Annotazione-2020-05-06-114435" border="0"></a>

## Step #7 No-bugs clustering, Classification and Regression

### Clustering

The dfd subset has been bug cleaned and a clustering has been done. 4 clusters have been identified.

<a href="https://ibb.co/6bxN3Bn"><img src="https://i.ibb.co/VDZ37mj/Annotazione-2020-05-06-114435.png" alt="Annotazione-2020-05-06-114435" border="0"></a>

<a href="https://ibb.co/yPdMyqL"><img src="https://i.ibb.co/kB5r8XY/Annotazione-2020-05-06-132142.png" alt="Annotazione-2020-05-06-132142" border="0"></a>

A regression through a RandomForestRegressor was applied on each cluster. The regression parameters are the input variables and the predicted values are the frechet distances. Below are described the values of the root mean square error and the index of importance of the features in order to calculate the value of the distance of freshness for each cluster.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/Q6njYVf/Annotazione-2020-05-06-132904.png" alt="Annotazione-2020-05-06-132904" border="0"></a>
<a href="https://imgbb.com/"><img src="https://i.ibb.co/r0v4dqw/Annotazione-2020-05-06-132917.png" alt="Annotazione-2020-05-06-132917" border="0"></a>
<a href="https://imgbb.com/"><img src="https://i.ibb.co/Dpgrr5J/Annotazione-2020-05-06-132930.png" alt="Annotazione-2020-05-06-132930" border="0"></a>
<a href="https://imgbb.com/"><img src="https://i.ibb.co/G9w5s7c/Annotazione-2020-05-06-132944.png" alt="Annotazione-2020-05-06-132944" border="0"></a>

### Classification (In progress)

**RandomForestClassifier:**

<a href="https://imgbb.com/"><img src="https://i.ibb.co/y4FKNJT/Annotazione-2020-05-06-114435.png" alt="Annotazione-2020-05-06-114435" border="0"></a>

**KNearestNeighborsClassifier**

<a href="https://imgbb.com/"><img src="https://i.ibb.co/56QZg82/Annotazione-2020-05-06-154042.png" alt="Annotazione-2020-05-06-154042" border="0"></a>



***
