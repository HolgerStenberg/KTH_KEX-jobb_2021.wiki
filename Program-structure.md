this is where the project is described
# Warehouse_Environment
The environment of the RL simulation can be found implemented in [warehouse_environments.py](code_base/main/warehouse_environments/README.md). This module is responsible to generate a modelled environment that is later used in the main module, to set up the rules of how the agents can behave in the "world". 

As of now the plan is to implement a few default environment maps, that can be chosen via parameters in main. The default maps will grow in complexity and size, adding more obstacles and small passages. 

The end goal is to have the choice to generate a map that is randomised with a few key parameters to decide the amount of obstacle filled areas and size.

## Interface
because a matrix will be created, each element of the matrix can have a certain value. 
- 0: accessible slots
- 1: shelves/walls 
- a,b,c,..,z : agents 
- A,B,C,...,Z: agent targets 
note : The amount of 0 slots will depend on how many agents that will be inserted into the simulation. 

