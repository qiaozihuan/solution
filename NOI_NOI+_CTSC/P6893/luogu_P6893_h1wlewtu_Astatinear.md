### [P6893 [ICPC 2014 WF] Buffed Buffet](https://www.luogu.com.cn/problem/P6893)

注意到离散事物是容易的，将所有重量为 $w$ 的放在一起（对于一个食物把 $t_0-(i-1)\times \Delta t$ 都放进去），显然只有最大的 $\frac{W}{i}$ 是有效的，复杂度为调和级数：$\mathcal{O}(W^2\ln W)$。

考虑如何算连续食物。好了又不会了，感觉这几个凸壳合并很难办啊。

显然有贪心策略，一直吃收益最高的，直到当前收益与次高的相同。但是发现到了这里就不太好进行下去了。

考虑对于两种食物，$(t_0,\Delta t_1),(t_0,\Delta t_2),\Delta t_1\not= \Delta t_2$，考虑他们怎么样的比例吃最优：如果 $(t_0,\Delta t_i)$ 吃了 $w_i$ 的重量，那么显然在 $t_0-\Delta t_1\times w_1=t_0-\Delta t_2\times w_2$ 时最优。（类似于一个微元的思想，每次选瞬时收益更多的）此时得到的收益是：$t_0\times w_1-\frac{1}{2}\Delta t_1w_1^2+t_0\times w_2-\frac{1}{2}\Delta t_2 w_2^2$。

注意到 $\frac{w_1}{w_2}=\frac{\Delta t_2}{\Delta t_1}$。令 $w_1=k\times \Delta t_2,w_2=k\times \Delta t_1$。

带回收益：$t_0\times k\times (\Delta t_2+\Delta t_1)-\frac{1}{2}\Delta t_1k^2\Delta t_2^2-\frac{1}{2}\Delta t_2k^2\Delta t_1^2$

可以等效看作是对于食物 $(t_0,\frac{\Delta t_1\times \Delta {t_2}}{\Delta t_1+\Delta t_2})$，吃了 $k\times (\Delta t_1+\Delta t_2)$ 的重量。

也就是说，对于 $t_0$ 相同的两个食物，我们可以看作是一个的等效的食物 $(t_0,\frac{\Delta t_1\times \Delta {t_2}}{\Delta t_1+\Delta t_2})$。

那么回到我们的贪心策略，如果收益与次高的相同了，也就相当于当前 $t_0$ 相同了，那么可以将这两者进行等效合并，然后等到收益到后面和次次高相同，再进行合并，以此贪心。

注意到你要将离散食物和连续食物的重量和价值进行合并，所以算连续食物的复杂度应该是 $\mathcal{O}(nW)$。

发现可以通过，这个等效的思想还是很重要的。
