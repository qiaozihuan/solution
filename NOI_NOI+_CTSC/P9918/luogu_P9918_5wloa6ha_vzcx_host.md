如果询问之间没有任何影响，我们可以直接二分解决，询问次数 $\lceil\log n\rceil+1$。

现在考虑如何消除询问之间的影响。在每次询问前将变量 $Q$ 还原回 $0$ 不太可能，因此考虑在每次修改时增加修改幅度来达到消除影响的效果。

尽管我们可以大量增加询问位，但很遗憾，如果 $|q_i|=1$，增加更多的询问位没有任何意义。我们考虑“增加询问位”和“降低 $|Q|$ 的值”二者兼得，可以发现对于集合 $S$，设其补集为 $T$，则 $S$ 的乘积与 $T$ 的乘积必为一正一负，加和后 $|Q|$ 必然小于 $S$ 和 $T$ 的乘积的绝对值中较大者。考虑将较大者加入常驻集合$R$，在接下来所有的询问中都把 $R$ 加入询问即可。

考虑这样做为什么是对的，定义 $\operatorname{Mul}(S)=|\prod\limits_{i\in S}q_i|$，若某次操作前 $|Q|<\operatorname{Mul}(R)$，操作时变化幅度至少为 $\operatorname{Mul}(R)$，$Q$ 无法为询问带来任何影响；操作后 $|Q|$ 至多变化 $(\max(\operatorname{Mul}(S),\operatorname{Mul}(T))-1)\times \operatorname{Mul}(R)$，而 $\operatorname{Mul}(R)$ 一定会增加这么多，因此在操作后 $|Q|<\operatorname{Mul}(R)$ 仍然成立。第一次操作前 $Q=0,\operatorname{Mul}(R)=1$，这样做没有任何问题。

询问次数 $K_{\max}=2\lceil\log n\rceil+1$，集合上限 $S_{\max}=n+\lceil\log n\rceil$。
