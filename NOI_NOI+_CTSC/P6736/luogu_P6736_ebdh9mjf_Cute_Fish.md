## Subtask 1

由定义可得 $a \uparrow b=a^b$ 那么原方程即为 $a ^ x \equiv b \pmod p$。

题目保证了 $p$ 为质数，使用 BSGS 求解即可。时间复杂度 $O(T\sqrt p \log p)$。

## Subtask 2

由定义得 $a \uparrow \uparrow b=a^{a \uparrow \uparrow (b-1)}=a^{a ^{a\uparrow \uparrow (b-2)}}=a^{a^{a^{a^\dots}}}$ 即 $b$ 层的幂塔。

根据扩展欧拉定理，每一层分别可以 $\bmod \ p,\varphi(p),\varphi(\varphi (p)),...$。

不难发现迭代 $O(\log p)$ 层后模数就为 $1$ 了。

于是我们可以预处理欧拉函数，枚举 $x$ 暴力算幂塔。

时间复杂度 $O(T \sqrt p \log p)$。

## Subtask 3

还是根据定义得：

$$a \uparrow \uparrow \uparrow b=a\uparrow\uparrow (a \uparrow \uparrow \uparrow (b-1))$$

那么其实就是一个有 $a \uparrow \uparrow \uparrow (b-1)$ 层的幂塔，注意到当 $a\ge3$ 且 $b\ge3$ 时 $a \uparrow \uparrow \uparrow (b-1)$ 远大于 $\log p$。

于是我们特判 $a=1,2$。对于 $a\ge 3$ 情况，只需计算 $x=0,1,2,3$ 的情况即可。套用 Subtask 2 求 $k$ 层幂塔值的方法，容易做到 $O(T\sqrt p \log p)$。
