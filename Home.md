Welcome to the Python-Genetic-Algorithm wiki!

This is a general purpose Genetic Algorithm using python

To use, import the module run using  
`genetic.start()`

eg.  
`genetic.start(function_to_run=startGame, max_mutations=5, mutation_rate=0.3, population_size=2, crossover_rate=0.9, iterations=1000, num_inputs=7, num_outputs=4, layout=[7, 20, 4], fitness_function=fitness_f`unc)

function_to_start must return some value(s) to help calculate fitness

You can customize the fitness_function if needed
default fitness is otherwise taken to be value returned by function_to_start

The function_to_run must be modified to include 3 input parameters (weights, iteration, individual)
weights: Weights of all connections in neural network
iteration: Current generation
individual: Current member in current population

output will return neuron of output layer with highest output in range [0 ..... num_outputs-1]  
`output = genetic.predict(inputs, weights)`
