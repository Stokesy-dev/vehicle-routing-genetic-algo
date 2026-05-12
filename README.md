# Vehicle Routing Problem using Genetic Algorithms

This repository contains a Python implementation of a Genetic Algorithm (GA) to solve a simplified version of the Vehicle Routing Problem (VRP). The VRP is a combinatorial optimization and integer programming problem which asks "What is the optimal set of routes for a fleet of vehicles to traverse in order to deliver to a given set of customers?".

## Overview

The goal of this project is to use evolutionary computation to find the optimal routes for a fleet of vehicles to visit a set of locations starting and ending at a central depot. The algorithm simultaneously optimizes for two objectives:
1. **Minimizing the total distance** traveled by all vehicles.
2. **Balancing the workload** (distance traveled) evenly across the different vehicles to prevent severe imbalances.

## Features

- **DEAP Framework Integration**: Uses the `deap` (Distributed Evolutionary Algorithms in Python) library for structuring the genetic algorithm.
- **Custom Fitness Evaluation**: A dual-objective fitness function that scores individuals based on total path length and standard deviation between vehicle distances.
- **Route Visualization**: Dynamic plotting of coordinates and calculated routes using `matplotlib`.
- **Parameter Tuning Analysis**: Experiments built in to analyze the convergence of the algorithm under different population sizes, mutation rates, and tournament sizes.
- **Diversity Tracking**: Calculates and reports the proportion of uniquely represented individuals in the population to analyze exploration vs. exploitation over generations.

## Technologies Used

- **Python 3**
- **DEAP**: Genetic Algorithms framework
- **Matplotlib**: For visualizations and plotting
- **NumPy**: For mathematical distance and standard deviation calculations
- **Jupyter Notebook**: For interactive development and data presentation

## Setup & Installation

To run this project locally, ensure you have Python 3 installed. 

1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/vrp-genetic-algorithm.git
   cd vrp-genetic-algorithm
   ```

2. Install the required dependencies:
   ```bash
   pip install deap matplotlib numpy jupyter
   ```

3. Open the Jupyter Notebook:
   ```bash
   jupyter notebook VRP_Genetic_Algorithm_Project.ipynb
   ```

## Usage

You can run the `VRP_Genetic_Algorithm_Project.ipynb` notebook cell by cell. The notebook is structured to seamlessly guide you through:
1. **Initialization**: Setting up coordinates, the depot, and the number of vehicles.
2. **GA Configuration**: Defining the Toolbox, population, and genetic operators (Tournament Selection, Partially Matched Crossover, Shuffle Mutation).
3. **Execution**: Running the evolutionary algorithm and logging statistical metrics.
4. **Visualization**: Plotting the historically optimal routes found by the Hall of Fame individual.
5. **Additional Experiments**: Exploring parameter impacts and logging diversity.

## Contributing
Feel free to open issues or submit pull requests if you have improvements for the algorithm, parameter tuning suggestions, or ideas for supporting more complex constraints (like vehicle capacities or time windows).
