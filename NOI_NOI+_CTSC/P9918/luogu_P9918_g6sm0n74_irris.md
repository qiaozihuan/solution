下文用记号 $\langle R \rangle$ 表示可重集合 $R$ 内所有元素 $u$ 在序列中对应元素 $q_u$ 的乘积。

记上一次询问的集合为 $S$。同时，考虑维护 $S$ 的符号。  
为了尽量减少 $Q$ 对后续状态的影响，不妨维护 $\lvert Q \rvert \leq \lvert \langle S \rangle \rvert$。

类似 Easy Version 地，我们在原序列上做二分。  
把当前的候选位置集合划分成两半 $A, B$，尝试操作 $S \cup A$。如果 $Q$ 的符号改变，那么 $\langle S \rangle \cdot \langle A \rangle$ 的符号是确定的，令 $S \gets S \cup A$ 后继续二分即可。  
否则，我们令 $S \gets S \cup A \cup B$，且最多对新的 $S$ 执行 $2$ 次操作，就可以改变 $Q$ 的符号（使其仍然符合 $\lvert Q \rvert \leq \lvert \langle S \rangle \rvert$）。

第一次询问一定让 $Q$ 符号改变，因此 $S_{\max} \leq \frac{n}{2} + 2(\lceil \frac{n}{4} \rceil + \lceil \frac{n}{8} \rceil + \ldots) = 1.5n + O(\log_2 n)$。

交互次数始终是期望 $2.5n$，并且保证了 $q_i < 0$ 的下标 $i$ 随机，因此不做任何特殊处理，直接实现上述策略，无法一次通过最后一个子任务的概率很低。

实际上没有卡交互次数，反正都是期望 $2.5n$，就直接保证负号位置随机了。

Subtask 1 有一个古老做法，本来是想要听的人可以私聊我的，但现在的我不一定找得到了。
