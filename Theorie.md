# **S-Parameters**

In general, the S21 parameter represents the transmission coefficient from Port m to Port n. When a good transmission from Port 1 to Port 2 is desired, a low insertion loss, and thus, a high magnitude and ideally low phase shift for S21 is wanted

In the notation Sij:

"i" represents the port where the signal is incident.
"j" represents the port where the signal is either reflected or transmitted.

So, for good transmission from Port 1 to Port 2 the following is wanted:

* A low magnitude for S11 (reflection coefficient at Port 1).
* A high magnitude and low phase shift for S21 (transmission coefficient from Port 1 to Port 2).

In summary, focus on optimising S21 for low insertion loss to achieve good transmission from Port 1 to Port 2 in your system.

## Port Mode
In this scenario, S-Parameters of the form Si(p1)j(p2) are given by CST because of the two possible modes of each port. The number p1 is the mode of port i and the number p2 is the mode of port j. For example, the coefficient S2(1),1(1) means simply parameter S21 when the port 2 is in mode 1 and the port 1 is in mode 1.