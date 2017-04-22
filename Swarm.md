# Swarm Effects
The swarm effect options work similar to abiotic factors, they modify an agent's parameter under certain conditions. Abiotic factors do this based on where the agent is in the environment, swarm does this based on how many agents are a certain distance away from this agent. Setting Radius to 0 disables the specific agent-swarm effect.

## Basic Example

#### Agent Page, Agent 1:
* Favourite food energy: 10

#### Swarm Page, Agent 1:
* Agent 1 Radius: 6
* Agent 1 Group Size Min: 1
* Agent 1 Group Size Peak 1: 3
* Agent 1 Peak 1 Effect: 1.1
* Agent 1 Group Size Peak 2: 10
* Agent 1 Peak 2 Effect: 1.2
* Agent 1 Group Size Max: 15
* Agent 1 Parameter: Favourite Food Energy

This means that agents get more energy from their favourite food when there are between 1 and 15 agents within 6 grid cells of them. Here is the graph of what the effective favourite food energy will be with the given number of nearby agents:

![Effective Favourite Food Energy vs number of nearby agents, example 1](images/swarm-graph1.png)


## Inter-agent example
Swarm Agent 1..4 options are there so you can have a food-web like matrix of how groups of agent types affect other agent types. Earlier example showed how a group of the same agent type could make the group more efficient, but you could also do things like make Agent 3 less efficient in presence of more than 3 Agent 4s:

#### Swarm Page, Agent 3:
* Agent 4 Radius: 5
* Agent 4 Group Size Min: 3
* Agent 4 Group Size Peak 1: 4
* Agent 4 Peak 1 Effect: 0.8
* Agent 4 Group Size Peak 2: 100
* Agent 4 Peak 1 Effect: 0.8
* Agent 4 Group Size Max: 101
* Agent 4 Parameter: Favourite Food Energy

![Effective Favourite Food Energy vs number of nearby agents, example 2](images/swarm-graph2.png)


# Swarm Behaviour
To get swarm behaviour out of swarm effects, you need to combine them with AI and preferably learning. Here is an example demonstrating it:

## Control experiment: [swarm-off.xml](examples/swarm-off.xml)
The swarm-off experiment is the default simulation with a couple changes to simplify it, and setup to enable the swarm:

#### Environment Tab
The default 80x80 environment is relatively small for any sort of group behaviour, and using only two agents instead of 4 makes it simpler.
* Width: 160
* Agent types: 2

#### Agents Tab
Next, we need to make agents work harder, since by default too many agents survive without any swarm behaviour.
* Favourite food energy: 20
* Other food energy: 10

#### AI Tab
For swarm behaviour to occur, the AI must have a sense of how big the group of agents around it is. Using two bits allows the agent to sense the group as none/small/medium/large. Even though we will only use swarm effects on Agent 1, we must have the same number of bits in Agent 2's AI to make their behaviour comparable.
* Agent 1 Swarm 1 Benefit bits: 2
* Agent 2 Swarm 2 Benefit bits: 2

#### Learning Tab
Swarm behaviour is very complicated compared to the agents' simple actions, so we will use learning so that the agents can learn in their lifetime instead of through generations of evolution. Again we enable it for both agents to make them comparable.
* Enable learning: ON for both agents

#### Simulation
Run the simulation for 10,000 ticks.
Nearly every agent dies very quickly, but Agent 2 makes a recovery around tick 5,000.
We can slow the simulation down around step 7,000 and use the Edit->Observation Mode to click on individual agents and see what kinds of paths they take.
Most of the agents do not stay in one spot, they move large distances in mostly straight lines.


## Test experiment: [swarm-on.xml](examples/swarm-on.xml)
The setup is the same as control, except with the following swarm effect:

Agent 1 gains more energy from other food when 1 or more Agent 1s are within 4 gridcells, 110% energy with 3 nearby agents, 120% energy with 10 nearby agents.

#### Swarm Tab
Agent 1 Swarm Agent 1
* Radius: 4 (changed from 0, which meant disabled)
* Group Size Min: 1
* Group Size Peak 1: 3
* Peak 1 Effect: 1.1 (110%)
* Group Size Peak 2: 10
* Peak 2 Effect: 1.2 (120%)
* Group Size Max: 15
* Parameter: Other food energy

#### Simulation
Run simulation for 10,000 ticks.
This time Agent 1 starts taking over the environment around tick 1,500.
It takes a bit of time for the agents AI to learn how to take advantage of the swarm effect, but after about tick 5,000 agents can be observed. They will be making smaller movements and staying closer to other agents.