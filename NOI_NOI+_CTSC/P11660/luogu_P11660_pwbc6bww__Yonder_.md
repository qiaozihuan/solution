先把 $a$ 模上 $b$，然后考虑对每个 $b$ 求出 $a$ 在什么时候会出现多少个 $B_i=B_{i-1}$，这个可以考虑求不等式组，毕竟原式只涉及到两个量。

先考虑全局做法。

假设 $A_{i-1}=x,A_{i}=y,k=\frac{A_{i-1}}{b}$。这里假定 $x<y$。

原式为 $\lfloor \frac{x}{b}+\frac{a}{b} \rfloor=\lfloor \frac{y}{b}+\frac{a}{b} \rfloor$，可以注意到其中的 $\frac{a}{b}<1$，也就是说 $\lfloor \frac{x}{b}+\frac{a}{b} \rfloor$ 要么为 $k$，要么为 $k+1$，对其分类讨论。

当 $\lfloor \frac{x+a}{b} \rfloor=k$ 时，则有 $\lfloor \frac{y+a}{b} \rfloor=k$，可得 $a\in[bk-y,bk+b-y)$。

当 $\lfloor \frac{x+a}{b} \rfloor=k+1$ 时，则有 $\lfloor \frac{y+a}{b} \rfloor=k+1$，可得 $a\in[(k+1)b-x,(k+2)b-y)$。

我们在每个 $b$ 对应的数组上差分即可，同时要记得减去这两条线段的交集。

对于全局做法，我们只需要给原序列分块即可。
