感觉题解中仅有的一个题解证明方法太过麻烦，所以这里给出另一种证明。

首先考虑依据题目条件建图；具体的，如果有 $i$ 胜率大于 $j$，那么连一条有向边 $i\rightarrow j$。

由于每个点有且仅有一条出边，所以我们得到一个基环内向树森林。

那么我们可以将环部分和树部分分开了讨论；对于树部分，是非常显然的构造：如果我们要让 $i$ 胜率大于 $j$，让 $\min{d_{i,k}}>\max{d_{j,k}}$ 即可。具体实现方法是我们对其进行拓扑排序，依照拓扑序由小到大，将数值由大到小地填入即可。

然后重点是环部分，先给出构造方案的伪代码：

$$
\begin{aligned}
& \text{SOLVE}(G,s)\\
& 1\quad k\gets s\\
& 2\quad \textbf{for } i \textbf{ from } 1 \textbf{ to } m\\
& 3\quad\quad\quad tot\gets tot+1\\
& 4\quad\quad\quad d_{k,i}\gets tot\\
& 5\quad\quad\quad p\gets pre_k\\
& 6\quad\quad\quad \textbf{while }p \neq k\\
& 7\quad\quad\quad\quad\quad tot\gets tot+1\\
& 8\quad\quad\quad\quad\quad d_{p,i}\gets tot\\
& 9\quad\quad\quad\quad\quad p\gets pre_k\\
& 10\quad\quad\quad k\gets pre_k
\end{aligned}
$$

其中 $tot$ 的初值为当前待填的值，$s$ 的初值任取，$G$ 为给定的环，$pre_u$ 为 $u$ 在 $G$ 上的前驱节点，$\{d\}$ 即为所求。

然后是证明：

- 首先容易发现的是，对于任意的 $d_{pre_i,j}$ 必然都有 $d_{pre_i,j}>d_{i,1},d_{i,2},\cdots,d_{i,j-1}$，所以这肯定有 $pre_i$ 对于 $i$ 的胜率不小于 $\frac{m(m-1)}{2}$，然后可以看出的是每当伪代码中的 $k$ 循环至 $i$ 时，$d_{pre_i,j}<d_{i,j}$ 否则 $d_{pre_i,j}>d_{i,j}$，而 $k$ 至少有 $\lfloor \frac{m}{|G|}\rfloor$，至多有 $\lceil \frac{m}{|G|}\rceil$ 次循环到 $i$，即 $pre_i$ 对 $i$ 有额外的 $[m-\lceil \frac{m}{|G|}\rceil,m-\lfloor \frac{m}{|G|}\rfloor]$ 次胜率，则 $pre_i$ 对 $i$ 的胜率不小于 $\lceil\frac{m(m-1)}{2}+m-\frac{m}{|G|}\rceil$ 的胜率，右由于 $|G|>2$，所以 $\frac{m(m-1)}{2}+m-\frac{m}{|G|}>\frac{m(m-1)}{2}+m-\frac{m}{2}=\frac{m^2}{2}$。所以其胜率必然大于 $\lceil \frac{m^2}{2}\rceil$。

QED.
