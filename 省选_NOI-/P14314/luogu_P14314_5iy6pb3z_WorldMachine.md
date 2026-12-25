感觉会被狠狠爆标。

考虑阈值分治，设阈值为 $B$。

若 $p>B\land q>B$，直接把对应的序列拿出来排序然后归并起来就行了，排序用基排的话复杂度是 $\mathcal O\left(\dfrac nB\right)$ 的。

若 $p>B\land q\le B$，可以预处理 $\text{sum1}_{q,y,v}=\sum\limits_{j\equiv y\pmod q}[v<a_j]$，枚举 $q,j$ 然后对 $v<a_j$ 的 $\text{sum1}_{q,j\bmod q,v}$ 加一，差分即可，预处理复杂度为 $\mathcal O(nB^2)$，查询复杂度为 $\mathcal O\left(\dfrac nB\right)$。

若 $p\le B\land q>B$，同理预处理 $\text{sum2}_{p,x,v}=\sum\limits_{i\equiv x\pmod p}[a_i<v]$ 即可。

若 $p\le B\land q\le B$，考虑预处理 $\text{sum3}_{p,x,q,y}$ 表示答案，其实就等于 $\sum\limits_{i\equiv x\pmod p}\text{sum1}_{q,y,a_i}$，枚举 $p,i,q,y$ 然后直接累加就行了，这一块时间复杂度为 $\mathcal O(nB^3)$。

总复杂度为 $\mathcal O\left(nB^3+\dfrac{nm}{B}\right)$，取 $B=m^{0.25}$ 有最优复杂度 $\mathcal O(nm^{0.75})$，空间复杂度为 $\mathcal O(n\sqrt m)$。

然后你可能被卡常了，归并的常数大得一匹，改成用基排离散化然后前缀和就能快很多。

但是这个鸡排还是太邪恶了，每 $B$ 个询问放一起做桶排就能做到严格意义上的 $\mathcal O(nm^{0.75})$。

怎么还有 $\mathcal O\left(\dfrac{nm}w\right)$ 做法，哭了。

lxl 说存在 $\widetilde{\mathcal O}(n^{5/3})$ 做法，不过由于常数原因而 non-practical。
