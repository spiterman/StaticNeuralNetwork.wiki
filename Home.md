# SNN

The idea for this project came to me when I was studying how the brain works. I realized that a network of neurons behaves a lot like nodes on a directed graph. They take signals in through their dendrites and, if triggered, they send out a signal through their axon.

![Neuron Anatomy](http://shajitheodore.com/wp-content/uploads/2015/09/Neuron.png)

When activated, a neuron fires a signal that transfers to all neurons downstream from itself, causing them to fire as well, if their action potential is reached. This triggers a chain reaction that propagates throughout the neural net, which, if structured properly, will self-perpetuate. 

Neurons are obviously the information processing units of the body, so I decided to abstract their most important functionality and create an intuitive simulation of how they work. The ultimate goal of this simulation is to use some straightforward data structures and some simple one-way data-binding to perform relatively complex tasks that model basic brain behavior. 

###The Data Structures

A directed graph of **N** nodes can be represented by an **NxN** matrix, which I call a **connectivity matrix**. This matrix preserves the state of all the connections between the nodes in the graph. So graph below:

![example](https://s31.postimg.org/k3a2p9hnv/SNNexample.png)

becomes:

##|0010|
##|1000|
##|0100|
##|0010|