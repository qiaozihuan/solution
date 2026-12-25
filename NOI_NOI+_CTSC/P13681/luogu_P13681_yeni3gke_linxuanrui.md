一个直观的想法是，对于每个推理公式，我们都将合法的 $a$ 代入，然后检查它能否让表达式为真。

然而这样是 $O(2^nm|S_i|)$ 的，需要优化。具体方法如下：

![](https://cdn.luogu.com.cn/upload/image_hosting/adc4693s.png)

我们原本是一行一行算的，优化的方法是把一列捆绑起来，当作 bitset 来运算。因此时间复杂度为 $O\left(\dfrac{2^nm|S_i|}{\omega}\right)$。

接下来考虑状压。我们将一组 $(A_1,A_2,\cdots,A_n)$ 压成一个整数 $S$。根据上面的过程，我们可以求出所有的 $(S,T)$，且满足状态 $S$ 对应的 $A$ 能推出 $[A_{T_i}=\texttt{true}]$。

所以我们可以直接 DP。设 $f_{i,j}$ 为当前状态为 $i$，想要推出 $[A_j=\texttt{true}]$ 的最小推理次数。则有转移式：
$$
f_{i,j}=\begin{cases}
0&i\cup 2^j=i\\
\min(f_{i\cup x,j}+1)&\text{状态 }i\text{ 可以推出 }x
\end{cases}
$$
直接转移是 $O(2^nn^2)$ 的，（应该？）不能通过。注意到 $f_{i,j}\le n$，所以我们可以定义 $g_{i,j,k}$ 表示当前状态为 $i$，能否通过 $k$ 次推理得出 $[A_j=\texttt{true}]$，其中 $k\le n$。则 $g$ 的转移式为：
$$
g_{i,j,k}=\begin{cases}
1&i\cup2^j=i\land k=0\\
\bigcup\limits_{\text{状态 }i\text{ 可以推出 }x}g_{i\cup x,j,k-1}&\text{otherwise}
\end{cases}
$$
注意到这个转移是可以 bitset 优化的，所以这部分的时间复杂度为 $O(\dfrac{2^nn^3}{\omega})$。

综上，时间复杂度为 $O\left(\dfrac{2^nm|S_i|+2^nn^3}{\omega}+qn\right)$。
