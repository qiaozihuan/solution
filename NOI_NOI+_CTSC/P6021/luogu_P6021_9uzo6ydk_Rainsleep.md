暴力 dp 考虑 $f_u$ 表示使得 $u$ 子树内叶子都不可达的最小代价。有转移

$$f_u = \min(a_u, \sum_{v \in son_u}f_v)$$

其中 $son_u$ 表示 $u$ 的儿子。

考虑带修改怎么关联到常用方法 ddp 上。先树剖，令 $s_u$ 表示 $u$ 的重儿子，然后把贡献拆成

$$f_u=  \min(a_u, g_u + f_{s_u})$$

其中 $g_u = \displaystyle\sum_{v \in son_u, v \neq s_u}f_v$。（事实上这样做的主要目的就是为了方便放到矩阵上。）

然后我们定义广义矩阵乘法是

$$C_{i, j} = \min_{k = 1}^n (A_{i, k} + B_{k, j})$$

>这么定义的目的，是为了让 $f$ 能从式子里的 $a_u + 0$ 和 $g_u + f_{s_u}$ 转移过来。

考虑答案矩阵一定要含有 $f_u$，并且转移矩阵还要有 $a_u, g_u, f_{s_u}$，不妨直接往上填然后补掉剩下的部分。

不难得到最终由

$$
\begin{bmatrix} g_u & a_u \\ 0 & 0\end{bmatrix} \times  
\begin{bmatrix} f_{s_u} \\ 0 \end{bmatrix} = 
\begin{bmatrix} f_u \\ 0\end{bmatrix} 
$$

直接按照 ddp 的方式跳重链就行了。

另外，因为我们的叶子节点上挂着的是 $1 \times 2$ 的**初始矩阵**，所以肯定要算出 $f$ 然后填在矩阵 $(0, 0)$ 处，这样出来的东西才不会是一堆转移矩阵乘出来的东西。

[code](https://www.luogu.com.cn/paste/126sh5u9)
