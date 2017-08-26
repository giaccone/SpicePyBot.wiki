Welcome to the **SpicePyBot** wiki!

#Introduction
**SpicePyBot** is a [Telegram](https://telegram.org/) Bot. Once you have Telegram installed on your smartphone (or tablet or laptop) you just need to look for it as **@SpicePyBot** (below to the left) and start chatting with it (below to the right).

<p align="center">
<img src="./img/searchBot.png" width="160">
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img src="./img/startBot.png" width="160">
</p>

#How to use the Bot
In this section I assume you know what a _netlist_ is. If this is not the case please read the related SpicePy [documentatio](https://github.com/giaccone/SpicePy/wiki/User's-guide). Also SpicePy [examples](https://github.com/giaccone/SpicePy/wiki/Examples) can clarify the _netlist_ concept.

Assuming you what a _netlist_ is, there are two available approaches for using the Bot:

* writing the netlist directly in the bot
* sending a text file including the netlist to the Bot 


## Writing the netlist directly in the bot
The netlist can be written directly in the Bot using the command:


`/netlist`

* After using this command, the Bot asks for the netlist (left figure, below).
* Assuming to have a voltage generator (10 V) in series to two resistors (R1, 1 ohm and R2, 9 ohm), you can write the netlist shown in the central figure (below).
* As soon as you press the send button, the Bot provide you voltages and currents at all branches (right figure, below)


<p align="center">
<img src="./img/byBOT_1.png" width="160">
&nbsp;&nbsp;&nbsp;
<img src="./img/byBOT_2.png" width="160">
&nbsp;&nbsp;&nbsp;
<img src="./img/byBOT_3.png" width="160">
</p>

