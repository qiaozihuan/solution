> 本来搓了个同 ```trick``` 的题的，没想到这个 ```trick``` 已经有原了，流泪了。

设当前权值为 $v$，那么显然有 $dp_{i,j,v}$ 表示现在在格子 $(i,j)$ 权值为 $v$，转移显然。

考虑记 $t=\lfloor \frac{n-1}{v} \rfloor$，把第三维换成 $t$，$t=0$ 就是合法路径，不难注意到 $t$ 的数量级是 $O(\sqrt{n})$ 的，于是做完了。

正确性来自 $\lfloor \frac{\lfloor \frac{x}{a} \rfloor}{b} \rfloor=\lfloor \frac{x}{ab} \rfloor$，证明是容易的，考虑前者只有当 $x$ 每增加 $ab$ 才会加一，和后者定义相同。
