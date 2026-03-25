## part1

- set_value

  > When set_value is called, it performs three primary actions: it stores the new val in the node’s own state, iterates through the list of its neighbors defined in self.peers, and constructs a new Message object for each neighbor with the gossip type, source, destination, and the actual payload. Finally, it calls the send method to dispatch these messages across the network.

  ![set_value1](./imgs/set_value1.jpg "set_value")
  ![set_value2](./imgs/set_value2.jpg "set_value2")

  The two images above show the node with id 87 successfully sets the picked value and generates a Message of type "gossip" and sends it to its peer.

- deliver

  >  When a message of type 'gossip' arrives, the node compares the incoming payload to its current self.value. If the node currently has no value (None) or if the incoming value is higher than the one it already holds, it calls set_value to update its state and—crucially—propagate that new, higher value to its own peers.

  ![deliver](./imgs/deliver.jpg "deliver")

  These 2 images show node with id 82 receives the Massage of type "gossip".
  


## part2

- initialize

  > This function initializes a peer-to-peer network of a specified number of Peer objects, then for each node, it generates a random subset of peers(up to **max_num_of_peers**) while ensuring self-exclusion, assigns their loss rates, sets the node’s own loss rate, and finally starts all the threads.

![initialize](./imgs/initialize.jpg "initialize")

The image is part of the `nodes` list, confirming the successful initialization of the peer-to-peer network objects.

- gossip

>  This function initializes the topology first, then injects a piece of data (the payload) into a single randomly selected node, allows the network a period of time to propagate that information, and then counts how many nodes successfully received it before shutting down the threads.

![gossip1](./imgs/gossip1.jpg "gossip1")

This image shows the function has chosen an initiator and picked a value.
![gossip2](./imgs/gossip2.jpg "gossip2")
This image shows after the infection time, there are 10 nodes set the value.

## part3

- estimate_PMF

  > For every max_num_peers, t he function performs 10 separate trials—each running the gossip simulation—to account for random variations in packet loss and peer selection. After these trials, it calculates the average number of nodes that successfully received the data, converts this into a percentage, and stores it for comparison.  Finally, the function generates a bar chart.

  ![result1](./imgs/result1.jpg "result1")

  ![result2](./imgs/pmf_plot.png "result2")

  These 2 images show the estimation process and the results.

- 







