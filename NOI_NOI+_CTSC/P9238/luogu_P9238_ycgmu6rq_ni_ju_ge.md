[题目传送门](https://www.luogu.com.cn/problem/P9238)。
## 思路
先假设翻转全部位置，那么根据经典结论，编号为 $a^2$ 的硬币仍朝下。

考虑仅翻转位置 $t$ 时需要翻转的硬币。发现只需要翻转编号为 $at$ 且 $\mu(a)\not=0$ 的硬币，这样对于第 $it$ 盏灯，它就会被改变 $\sum_{d\mid i} [\mu(d)\not= 0]$ 次，由于有 $\sum_{d\mid i} \mu(d)=[i=1]$，所以除了 $t$ 之外，编号为 $it$ 的灯都会被改变偶数次，相当于不变。

那么第 $j$ 次仅改变编号为 $j^2(j\not= 1)$ 的硬币，最终第 $i$ 枚硬币就需要改变 $\sum_{j=2}^{\sqrt{n}}[j^2\mid i\land\mu(\dfrac{i}{j^2})\not= 0]$ 次，其中 $\land$ 表示两边的条件需要同时成立。可以发现 $j^2\mid i\land\mu(\dfrac{i}{j^2})\not= 0$ 即要求 $j^2$ 是 $i$ 的因数且 $\dfrac{i}{j^2}$ 没有其它因子是完全平方数，也就是说，$j^2$ 是 $i$ 的因子中最大的完全平方数，显然这个 $j$ 是唯一确定的。

于是只有在 $i$ 对应的 $j=1$ 时，$\sum_{j=2}^{\sqrt{n}}[j^2\mid i\land\mu(\dfrac{i}{j^2})\not= 0]$ 的值才为 $0$，其它都为 $1$。因此需要翻转的硬币的编号 $i$ 没有相同质因子，即 $\mu(i)\not=0$，总数为 $\sum_{i=1}^n \mu^2(i)=\sum_{i=1}^{\sqrt{n}}\mu(i)\left\lfloor\dfrac{n}{i^2}\right\rfloor$。

$\mu(i)$ 的前缀和可以使用杜教筛求出，而 $\left\lfloor\dfrac{n}{i^2}\right\rfloor$ 整除分块即可。
