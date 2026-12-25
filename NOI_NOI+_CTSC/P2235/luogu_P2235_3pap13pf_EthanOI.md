[题目传送门](https://www.luogu.com.cn/problem/P2235)

随机跳题进来的，就写一个思路。首先看到递推式就很容易联想到二进制，因此我们将 $n$ 的二进制设出为 $(\overline{a_ka_{k-1}\cdots a_1a_0})_2$。方便起见用 $g(a_k\cdots a_0)$ 表示 $f(n)$，下对递推式进行翻译：

(1) $g(1)=(1)_2,g(11)=(11)_2$。

(2) $g(\boxed{\quad}0)=g(\boxed{\quad})$，其中 $\boxed{\quad}$ 为一些二进制数码。

(3) $g(\boxed{\quad}01)=2g(\boxed{\quad}1)-g(\boxed{\quad})$。

(4) $g(\boxed{\quad}11)=3g(\boxed{\quad}1)-2g(\boxed{\quad})$。

好像化完效果也没有那么好（还是我菜），做几个小情况试一下：
$$g(10)=g(1)=(01)_2,\quad g(101)_2=2g(11)-g(1)=(101)_2$$
$$g(1011)=3g(101)-2g(10)=(1101)_2$$
好像挺神奇的，到这里自然的会有猜测 $g(x_k\cdots x_1)=(\overline{x_1x_2\cdots x_k})_2$，事实上如果有这个即可得到 $f(n)=n$ 的充要条件为 $n$ 在二进制下是回文数，还是挺好判断的，乱做都行。

这个结论估计有什么深层背景，但我只能想到归纳法，这是直接的。小情况随便验证一下就可以了。下面分三种情况用归纳假设验证即可：

(1) $g(x_k\cdots x_1 0)=g(x_k\cdots x_1)=(0x_1\cdots x_k)_2$，成立。

(2) $\begin{aligned}g(x_k\cdots x_101)&=2g(x_k\cdots x_11)-g(x_k\cdots x_1)\\&=(1x_1\cdots x_k0)_2-(x_1\cdots x_k)_2\\&=(10x_1\cdots x_k)_2\end{aligned}$，成立。

(3) $\begin{aligned}g(x_k\cdots x_111)&=3g(x_k\cdots x_11)-2g(x_k\cdots x_1)\\&=3(1x_1\cdots x_k)_2-(x_1\cdots x_k0)_2\\&=(11x_1\cdots x_k)_2\end{aligned}$，成立。
那就证完了。剩下的数位 dp 就好了，贴一个这部分的[相关问题](https://www.luogu.com.cn/problem/B3883)。如果实在不懂可以参考其他题解，在这一部分有较详细的介绍。
