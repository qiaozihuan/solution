我的做题顺序：

$$
1 \rightarrow 9 \rightarrow 4 \rightarrow 8 \rightarrow 2 \rightarrow 3 \rightarrow 7 \rightarrow 5 \rightarrow 6
$$

## 小工具

[十进制转十六进制](https://www.8jz.cn/hex/?d=255&form=10&to=16)

[十六进制转字符串](https://lzltool.cn/Toolkit/ConvertStringToHexadecimal)

## case 1

$n$ 只有 $39$ 位，可以直接在[这个网站](https://zh.numberempire.com/numberfactorizer.php)上得到结果。

flag 没有明显的中文意思。

## case 9

$m$ 已经告诉你了哦。

flag 的中文意思是：感谢你的游玩。

## case 4

$p_1=p_2,n_1 \neq n_2$。所以 $p_1=\gcd(n_1,n_2)$，相应地，$q_1$ 和 $q_2$ 就能算出来。

你可能发现之后的很多操作的对象是大整数，所以我建议使用 python 来完成这题的绝大多数工作。

flag 的中文意思是：gcd 解决这个问题。

## case 8

给定了 $a=(p-2)(q-2)=pq-2p-2q+4$。

所以

$$
pq=n \\
p+q=\frac{n+4-a}{2}
$$

解这个一元二次方程即可。

flag 的中文意思是：注意力是你所需要的全部东西。

## case 2

$p$ 比 $q$ 至少大了 $298$ 个数量级。而 $n$ 只有 $318$ 位，所以 $q$ 的数量级很可能在 $20$ 个数量级附近。使用 pollard-rho 分解 $n$ 即可。

flag 的中文意思是：rollard-rho 是 ok 的。

## case 3

$p$ 和 $q$ 的差值非常小。不妨设 $p=q+k$，其中 $k \in [0,1000)$ 且 $k \in \mathbb{N}$。枚举 $k$，那么原问题就变成了已知 $p-q$ 和 $pq$，求解 $p$ 和 $q$。同样方法去解就行了，将非正整数解排除掉。

flag 的中文意思是：费马很强。

## case 7

除了 $e_1=e_2=e_3=3$，$m_1=m_2=m_3$，你应该还能发现 $c_1=c_2=c_3$ 且 $c$ 远远小于 $n$。猜测直接对 $c$ 开立方根就是答案。实际上直接开立方根就是答案。

flag 的中文意思是：$3$ 倍也很弱的。

## case 5

$e=3$。经过一些简易的推倒可以得到 $m^3=kn+c$，其中 $k \in \mathbb{N}$。大胆猜想符合的 $k$ 会很小。直接枚举 $k$ 就能得到 $m$。实际上，$k=0$ 即满足题意。

flag 的中文意思是：$e$ 并非无用。

## case 6

**这个测试点我参考了网络资料。**

首先，$n_1=n_2$。考虑共模攻击。

注意到 $\gcd(e_1,e_2)=1$，所以解方程 $e_1s_1+e_2s_2=1$，需要解出的 $s_1$ 与 $s_2$ 是一正一负。使用 exgcd 即可。

再次注意到 $c_1^{s_1} \cdot c_2^{s_2} \equiv m \pmod n$，所以直接据此计算即可。另外，$\texttt{pow}$ 函数在指数为负时确实可以正常求解。

flag 的中文意思是：憋把话说两次。

于是这题就做完了。另：本题是一堆原题的集合。

于是这题就做完了。另：本题是一堆原题的集合。
