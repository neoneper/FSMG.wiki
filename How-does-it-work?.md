# **How does it work?**

1. **We have the Unity.**
2. **We have graphs.**
3. **There are many Nodes at Graphs!**
4. **These nodes are for (States, Actions and Decisions). **
5. **We have FSM Component (Finite State Machine).** This is the component added to any AI (agent) in scene, which needs some graphics made by you. Keep in mind that you can have a lot of AI (agents) working with the same graph. When Play mode is activated, each AI will create a copy of the original graph to work on its own modifications. By default, there is only one abstract component so that you can create your own WSF components. It is called FSMBehaviour. You must derive it in its own component instead of Monobehavior.
There is everything necessary to work with the flow of graphics. However, you may want to create your own intelligence implementation. You may want to work with NavMeshAgent, native to Unity, or work with A *, or just something crazy to drive AI crazy. Anyway. You can have many things in mind and it is for this reason that you have the freedom to create your own WSF component. Note that the new chart node or custom actions and custom decisions you create will be based on this new WSF component. Each node, each action or decision will communicate directly with the WSF that you have created.
6. States, Actions and Decisions. Look It:

* **States**:
States are responsible for transitions to other nodes. Only states can to transition to other nodes. 
They are also the only ones who receive the request to update from FSM component and they are also the only nodes that can receive actions and decisions.
By default, the graph has a state node called Loop. This node receives actions and decisions node connections and these actions and decisions are updated whenever the FSM component is updated. For this state node, the requirement to transition to another state node is that all decisions connected to it are true.
There are other types of state nodes and you can create others whenever you need.

* **Actions**
Action nodes are connected to transition states nodes. They are executed whenever the state node requests.
They are responsible for any action you deem necessary. By default, the graph contain a single action node fro AI, the custom action. It allows you to create an action in an asset file (scriptableObject) and attach it to be performed directly on the node. You can create a custom action to make your NavMeshAgent go to a specified route, for example.

* **Decisions**
Decisions are responsible for notifying the connected state that it is true or false. Just like the custom action node, there is also a custom decision node, allowing you to create an asset, (scriptableObject), directly on the node to be executed from the connected state.

# **How to Create an New Graph?**
Project Panel -> Right Click -> (Context Menu) Create -> FSMG -> Graphs -> State Graph.

![Context Menu](https://i.gyazo.com/d03558a3882dee8be0db59f7a6b66315.png)

# How the StateGraph flow works?

![flowgraph](https://i.gyazo.com/57e9a4d292bec578bd58519493e42620.png)

* Left is request input for any StateNode. 
* Right is response output for any StateNode.
* The Color Dot: Colors dot of the Input or Output, are colors of the nodes to this connection node. Connections are typically restricted to their colors dot.
* Start Node: Special node, created only once on the chart. This is the first node or the root node. From there, the flow of the graph starts.

![nodeSample](https://i.gyazo.com/7019f20f76fc22473dfc7059961123ab.png)

In the image above, we are seeing an example with the loop state.
There can be several actions and decisions connected to the loop state. All actions will be executed when this state is also being executed, and all decisions will be executed. Note that if there is more than one decision connected to the loop state, all must be true for the loop state to move to the next state connected to it.

