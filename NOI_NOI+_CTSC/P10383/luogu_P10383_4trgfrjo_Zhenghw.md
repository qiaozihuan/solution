感觉[官方题解](https://www.luogu.com.cn/article/tn27td0x)并没有把为什么 $x$ 能够对应到原式的唯一解讲的非常明白，这里给出一个详细的证明。

命题：

已知 $p\in(0,P],q\in(0,Q],m\in[PQ,+\infty)$ 且 $m\in Prime$。

求证 $\forall p\in(0,P],q\in(0,Q],gcd(p,q)=1,x\equiv\frac{p}{q}\pmod m$, $x$ 只对应一对确定的 $p$ , $q$ 。

证明：

不妨假设 $\exist p_1,p_2\in(0,P],q_1,q_2\in(0,Q]$ 使得 $\frac{p_1}{q_1}\equiv\frac{p_2}{q_2}\pmod m$

那么此时有

$$\frac{p_1}{q_1}=\frac{p_2}{q_2}+km$$

即

$$p_1q_2=p_2q_1+q_1q_2km$$

$$p_1q_2-p_2q_1=k^{'}m$$

又

$$\because\frac{p_1}{q_1}\ne\frac{p_2}{q_2}$$

$$\therefore p_1q_2\ne p_2q_1$$

$$\therefore p_1q_2-p_2q_1\ne0$$

$$\therefore k^{'}m\ne0$$

不妨假设 $p_1q_2>p_2q_1$，则：

$$k^{'}>0$$

$$\because p_1q_2\in[1,PQ],p_2q_1\in[1,p_1q_2)$$

$$\therefore p_1q_2-p_2q_1\in(0,PQ)$$

$$\because k^{'}m\in[m,+\infty)$$

$$\therefore若\space m\in[PQ,+\infty),则\space p_1q_2-p_2q_1<k^{'}m,此时假设显然不成立$$

即我们证明了当 $m\in[PQ,+\infty)$ 时，$x$ 能对应到原式的唯一解。
