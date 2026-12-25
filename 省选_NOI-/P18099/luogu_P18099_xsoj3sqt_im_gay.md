考虑哈夫曼构造。一个想法是，不存在长度为 $3$ 连续段，等价于连续段长度为 $1$ 或 $2$。于是，用长度为 $1$ 的连续段表示较多者，用长度为 $2$ 的连续段表示较少者。比如：

$$\texttt{101110010} \to \texttt{\underline 1 \color{red}\underline {00} \color{black}\underline {1} \underline {0} \underline {1} \color{red}\underline {00} \underline {11} \color{black}\underline {0} \underline {1}}$$

红色代表非众数 $0$（当然若两种字符出现次数相同，可钦定一个众数），所以我们构造出了 $\lfloor \frac{3n}{2} \rfloor$ 的做法。

这个做法需要知道哪个字符更多，所以强制要求 $s_1$ 是钦定的众数就行。这样就做完了。
