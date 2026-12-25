$f(x)=|x-a_i|=\begin{cases}x-a_i&x\ge a_i\\-x+a_i &x<a_i\end{cases}$

对序列分块，散块显然是好做的，问题转换为维护整块所有函数依次执行的结果。

我们设 $solve(i,t,l,r,s,k)$ 表示处理第 $[i,t]$ 个函数，把 $[l,r]$ 映射到了 $\{s+pk|p\in[0,r-l]\}$。

当 $a_i\le l$ 时，我们递归处理 $solve(i+1,t,l-a_i,r-a_i,s,k)$。

当 $a_i\ge r$ 时，我们递归处理 $solve(i+1,t,a_i-r,a_i-l,s+(r-l)k,-k)$。

当 $l<a_i<r$ 时，我们发现以 $a_i$ 为中心，左右两侧的表现是完全一致的，所以我们递归长的一侧，然后再翻转回来即可。

时间复杂度：$O\left(\dfrac{n}{B}\times V+m\left(B+\dfrac{n}{B}\right)\right)=O\left(\dfrac{n(V+m)}{B}+mB\right)$。根号平衡一下，当 $B=O\left(\sqrt{\dfrac{n(V+m)}{m}}\right)$ 时，总时间复杂度取到最优值 $O(\sqrt{nm(V+m)})$。

空间复杂度：$O\left(n+\dfrac{n}{B}\times V\right)$，此时为 $O\left(n+V\sqrt{\dfrac{nm}{V+m}}\right)$。

这个做法的常数很小，实现难度低，且能处理更大值域。
