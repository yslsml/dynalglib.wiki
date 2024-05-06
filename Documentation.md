## About dynalglib
Dynalglib is a dynamic algorithms library designed to provide efficient and scalable solutions for various algorithmic problems. 
This project is open for contributions and aims to serve as a resource for those interested in advanced algorithmic concepts implemented in Python.

## Released algorithms
- Fibonacci
- Knapsack Problem
- Traveling Salesman Problem
- Resource Allocation Problem
- Coin Change Problem


## Installing
To install this library you should run:
``` bash
pip install dynalglib    
```
     
To update the library you should run:
``` bash 
pip install -U dynalglib
```


## Documentation
### Item

Class Item is used to store data about an item.

#### Attributes

    name : Union[str, int]
        The name of the item.
    weight : int
        The weight of the item.
    value : int
        The value of the item.
    quantity : int
        The quantity of the item.

#### Methods

    __str__()
        Returns a string representation of a class object.

#### Example
``` python
from dynalglib import Item
apple = Item(name="apple", weight=2, value=3, quantity=6)
print(apple)
```

***

### Fibonacci

Class Fibonacci is used to calculate a series of Fibonacci numbers.

#### Attributes

    _cache : List[int]
        A list of already calculated Fibonacci numbers.

#### Methods

    __str__()
        Returns a string representation of a class object.
    __getitem__()
        Returns item by its index.
    __extend_cache()
        Is used to extend cache list of Fibonacci numbers up to given index.

#### Example
``` python
from dynalglib import Fibonacci
fibonacci = Fibonacci()
print(fibonacci[5]) # prints 5th Fibonacci number
```

***

### Coin Change

Class Coin_Change is used to solve the Coin Change Problem.

#### Attributes

    coins : dict[]
        A dictionary in which the key is the denomination of the coin, and the value is the number of coins needed.
    denominations : List[int]
        A list of available denominations.
    count_coins: int
        A minimum possible number of used coins.

#### Methods

    __str__()
        Returns a string representation of a class object.
    __getitem__()
        Returns number of used coins of specified denomination.
    solve()
        Finds the combination of coins that makes up the given amount or the closest possible amount.

#### Example
``` python
from dynalglib import Coin_Change
coin_change = Coin_Change()
coin_change.solve(32)
print(coin_change.coins) # prints the result "{1: 0, 2: 1, 5: 0, 10: 3}"
```

***

### Resource Allocation

Class Resource_Allocation is used to solve the Resource Allocation problem.

#### Attributes

    profit_matrix : List[List[int]]
        A matrix with profits of each company.
    invest_in_company : List[int]
        A list representing the amount we allocate to each company.
    max_profit : int
        A maximum profit that can be obtained.

#### Methods

    __getitem__()
        Returns the amount that we allocate in company by its index.
    collect_answers()
        Returns list representing the amount we allocate to each company.
    solve()
        Solves the Resource Allocation problem.
    generate_random_profit_matrix()
        Generates random profit matrix.

#### Example
``` python
from dynalglib import Resource_Allocation
profit_matrix = Resource_Allocation.generate_random_profit_matrix(5,10,1,50)
resource_allocation = Resource_Allocation(profit_matrix)
resource_allocation.solve()
print(resource_allocation.max_profit) # prints max profit that we obtain
print(resource_allocation.invest_in_company) # prints the allocation
```

***

### Knapsack

Class Knapsack is used to solve the Knapsack problem.

#### Attributes

    all_items : List[Items]
        A List of all items which are available.
    capacity : int
        A maximum capacity of the knapsack.
    chosen_items : List[Items]
        A List of the chosen items to fill the knapsack.
    total_value : int
        A resulting maximum value that we obtain when knapsack is filled.

#### Methods

    __len__()
        Returns number of uniq items in the knapsack.
    __str__()
        Returns a string representation of the filled knapsack.
    __getitem__()
        Returns item from filled knapsack by its index.
    _collect_answers()
        Returns List of chosen items. This function uses result_matrix to form List of answers.
    fill()
        Fills the knapsack. This function solves the knapsack problem.

#### Example
``` python
from dynalglib import Knapsack
from dynalglib import Item
item1 = Item(name="apple", weight=2, value=3, quantity=6)
item2 = Item(name="pineapple", weight=4, value=8, quantity=3)
item3 = Item(name="kiwi", weight=3, value=6, quantity=3)
knapsack = Knapsack(items=[item1, item2, item3], capacity=10)
knapsack.fill()
print(knapsack.total_value) # prints max value that we obtain
print(knapsack) # prints which items we choose
```

***

### Traveling Salesman Problem

Class TSP is used to solve the Traveling Salesman Problem.

#### Attributes

    distance_matrix : List[List[int]]
        A two-dimensional List (symmetric matrix) of distances between cities.
    min_distance : int
        The minimum distance for which all cities can be visited.
    path : List[int]
        A List of cities which represent the shortest possible path.

#### Methods

    __str__()
        Returns a string representation of the minimum distance and resulting path.
    _dfs()
        Depth-First Search algorithm to find the shortest path in the TSP.
    solve()
        Solves the Traveling Salesman Problem.
    generate_random_distance_matrix()
        Returns two-dimensional List of random distances between cities.

#### Example
``` python
from dynalglib import TSP
distance_matrix = TSP.generate_random_distance_matrix(city_count=5)
tsp = TSP(distance_matrix=distance_matrix)
tsp.solve()
print(tsp.min_distance) # prints minimum possible distance
print(tsp.path) # prints the best path
```
