这个题和 AT_arc214_c 有啥区别不。

考虑把这些圆环按照对于 $x,y$ 轴的贡献分成 $(+,+),(+,-),(-,+),(-,-)$ 四种，这四种分别对应 $A,B,C,D$ 四个集合，然后我们就能得出 $\sum_{i \in A} r_i + \sum_{i \in B} r_i = \sum_{i \in C} r_i + \sum_{i \in D} r_i$ 和 $\sum_{i \in A} r_i + \sum_{i \in C} r_i = \sum_{i \in B} r_i + \sum_{i \in D} r_i$。然后你发现这个不就是 AT_arc214_c 吗？

具体的，你考虑令 $X = A \cup B,Y = A \cup C$，然后你发现一对 $X,Y$ 可以对应唯一的 $A,B,C,D$。所以你只需要统计 $(X,Y)$ 即可。而因为 $\sum_{i \in X} r_i$ 和 $\sum_{i \in Y} r_i$ 都是 $\frac{\sum r_i}{2}$，所以你只需要做一个背包就行了。然后你看一下是否还有两个即可。~~甚至比 AT_arc214_c 少一个计数。~~
