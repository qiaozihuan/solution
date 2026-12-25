数论题，不知道和根号分治有什么关系。

手玩发现，高德纳箭头 $a\uparrow^1b=a, a\uparrow^2b=\text{TREE}(a,b)$ 表示 $b$ 个 $a$ 的幂塔，$a\uparrow^3 b=a\uparrow\uparrow (a\uparrow^3 (b-1))$ 是一个很大的数。

对于 $n=1$，求解 $a^x\equiv b\bmod p$ 是离散对数问题，用 BSGS 即可。思路是记 $mod=M$，$x=A\lceil\sqrt M\rceil-B,0\le A,B\le \lceil\sqrt M\rceil$。然后转化为 $a^{A\lceil\sqrt M\rceil}\equiv ba^B \bmod p$。$O(\sqrt M)$ 枚举 $B$ 然后把右边所有可能取值用 unordered_map 存储，再枚举左边即可。

对于 $n=2$，我们知道 $\varphi(p)$ 连续迭代 $O(\log p)$ 次之后会得到 $1$。证明是奇数 $\varphi$ 为偶数，偶数的 $\varphi(x)\le \dfrac x 2$。所以我们枚举 $x$ 的个数就是 $O(\log p)$ 的。

对于 $n=3$，高德纳箭头表示出来的数是 $a$ 的幂塔，并且幂塔的层数也是一个高德纳箭头。这个层数可想而知地远超过 $O(\log p)$，除了一些边界条件如 $a=1,a=2,b\equiv a\pmod p$ 就只需要枚举 $x=2$ 和 $x=3$ 的情况即可。

[代码](https://www.luogu.com.cn/record/144176869)。
