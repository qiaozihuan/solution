upd on 2025.07.10 修正了一些笔误。

一个以暴力代数推导为主做法，难点在于有继续推下去的勇气。

## $O(n^3)$ 做法

不妨设 $x<y$，$x=y$ 时答案为 $n!$。

同时，为避免边界，设 $p_0=n+1$。

考虑枚举 $p_x,p_y$，此时 $p_y$ 要是 $p_x$ 的祖先（反之则 $y$ 在 $x$ 的右子树中，矛盾），即 $p_y>p_x$。

然后考虑其他部分，对于 $x,y$  之间的位置 $i$ 一定有 $p_i<p_y$，否则 $x,y$ 分别在 $i$ 的两颗子树里，矛盾。

此时，对于 $y$ 右边的位置 $i$ 而言，没有对 $p_i$ 的限制。

同理，找到最大的满足 $i<x,p_i>p_y$ 的 $i$，记作 $ps$，$ps$ 左边没有限制，$ps,x$ 之间的位置 $i$ 有 $p_i<p_x$ 的限制（反之，$x$ 在 $i$ 的右子树里，矛盾）。

下记 $x-1$ 为 $l1$，$y-x-1$ 为 $l2$，$n-y$ 为 $l3$（$[1,x-1],[x+1,y-1],[y+1,n]$ 三段区间的长度）。

枚举 $x,y,ps$，用组合数算贡献。

具体的，$ps=0$ 时贡献为：
$$\binom{p_x-1}{l1}\binom{p_y-2-l1}{l2}(l1!)(l2!)(l3!)$$

否则，$l1$ 要变成 $x-ps-1$，$(l3!)$ 变为 $(n-3-l2-(x-ps-1))!$，还要乘上 $(n-p_y)$。

最后将贡献求和即可。[代码](https://www.luogu.com.cn/record/221789354)。

## $O(n^2)$ 做法

下记 $a=p_x-1$，$b=p_y-2$，$i=(x-ps-1)$。

想优化到 $n^2$，则需要优化枚举 $a,b,i$ 的部分，优化枚举 $a$，因为设计 $a$ 的项比较简洁。

固定 $b,i$，$a$ 的贡献是 $\sum\limits_{a\le b}\dbinom{a}{i}$，由 $\dbinom{i}{j}=\dbinom{i-1}{j}+\dbinom{i-1}{j-1}$ 知 $\sum\limits_{a\le b}\dbinom{a}{i}=\dbinom{b+1}{i+1}-\dbinom{i}{i+1}=\dbinom{b+1}{i+1}$。

然后就做到 $O(n^2)$ 了。

## $O(n)$ 做法

还要省一次枚举，考虑省掉 $b$，先从 $i=l1$ 的情况入手。

此时 $b$ 的贡献为 $\sum\limits_{b=0}^{n-2}\dbinom{b+1}{l1+1}\dbinom{b-l1}{l2}$。

用组合意义或代数推导转化一下，式子化为 $\sum\limits_{b=0}^{n-2}\dbinom{b+1}{l1+l2+1}\dbinom{l1+l2+1}{l2}$。

用上文方法可得结果为 $\dbinom{n}{l1+l2+2}\dbinom{l1+l2+1}{l2}$。

对于 $i\neq l1$，$b$ 的贡献为 $\sum\limits_{b=0}^{n-2}\dbinom{b+1}{i+1}\dbinom{b-i}{l2}(n-2-b)$。

还是化为 $\sum\limits_{b=0}^{n-2}\dbinom{b+1}{i+l2+1}\dbinom{i+l2+1}{l2}(n-2-b)$。

然后把括号拆掉，用上文方法求解即可。

$$
\begin{aligned}
& \sum\limits_{b=0}^{n-2}\dbinom{b+1}{i+l2+1}\dbinom{i+l2+1}{l2}(n-2-b)
\\= & \sum\limits_{b=0}^{n-2}(n\dbinom{b+1}{i+l2+1}\dbinom{i+l2+1}{l2}-(2+b)\dbinom{b+1}{i+l2+1}\dbinom{i+l2+1}{l2})
\\= & \sum\limits_{b=0}^{n-2}(n\dbinom{b+1}{i+l2+1}\dbinom{i+l2+1}{l2}-(i+l2+2)\dbinom{b+2}{i+l2+2}\dbinom{i+l2+1}{l2})
\\= & n\dbinom{n}{i+l2+2}\dbinom{i+l2+1}{l2}-(i+l2+2)\dbinom{n+1}{i+l2+3}\dbinom{i+l2+1}{l2}
\end{aligned}
$$

这样就 $O(n)$ 了。[代码](https://www.luogu.com.cn/record/221795548)。

## $O(n+T)$ 做法

对于 $i=l1$ 的情况，我们已经可以 $O(1)$ 计算了，接下来只需考虑 $i\neq l1$ 的情况。

先转化 $n\dbinom{n}{i+l2+2}\dbinom{i+l2+1}{l2}-(i+l2+2)\dbinom{n+1}{i+l2+3}\dbinom{i+l2+1}{l2}$，先提出 $\dbinom{i+l2+1}{l2}$，对余下的部分，有：

$$
\begin{aligned}
& n\dbinom{n}{i+l2+2}-(i+l2+2)\dbinom{n+1}{i+l2+3}
\\= & \dbinom{n}{i+l2+2}(n-\dfrac{n+1}{i+l2+3}(i+l2+2))
\\= & \dbinom{n}{i+l2+2}(\dfrac{n-2-l2-i}{i+l2+3})
\end{aligned}
$$

接下来，直接将组合数用阶乘形式展开，用式子中的 $i!,l2!,(n-3-l2-i)!$ 抵消，式子化为 $\dfrac{n!}{(i+1)(i+l2+2)(i+l2+3)}$。

然后把 $n!$ 提出来，用裂项的思想处理分数，与 $i$ 有关的部分为 $\dfrac{1}{(l2+1)(l2+2)}(\dfrac{1}{i+1}+\dfrac{l2+1}{i+l2+3}-\dfrac{l2+2}{i+l2+2})$。

预处理组合数，阶乘，$\dfrac{1}{i}$ 的前缀和即可 $O(1)$ 回答。[代码](https://www.luogu.com.cn/record/221803219)。
