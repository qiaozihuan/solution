一个容易发现的事实是，凸多边形至多有 $3$ 个锐角。

证明：众所周知，$n$ 边形的内角和为 $(n - 2) \pi$，而 $k$ 个锐角时的内角和小于 $k \frac \pi 2 + (n - k) \pi = (n - \frac k 2) \pi$，因此一定有 $k \le 3$。

接下来，问题的核心在于在 $10 ^ 8$ 的值域限制下构造出长度为 $\mathcal O(n)$ 的凸壳。一种自然的思路是，构造 $\mathcal O(n)$ 个不同的斜率，并将这些斜率从小到大构造线段，最后按顺序连接在一起。具体而言，取阈值 $B$，考虑所有 $1 \le x, y \le B \land \gcd(x, y) = 1$，其对应的最简分数 $\frac x y$ 即为一个可能的斜率。这样的 $(x, y)$ 对数量为 $2 \sum _ {i = 1} ^ B \varphi(i) - 1 = \frac 6 {\pi ^ 2} B^2 + \mathcal O(B \log B)$，因此 $B$ 只需取到 $\mathcal O(\sqrt n)$ 级别即可构造出足量的斜率。这样我们就能很容易的构造出一个长度 $\mathcal O(n)$ 的凸壳。

有了凸壳后，构造 $k$ 个锐角就显得比较简单了。以下是我的构造方法：

![](https://cdn.luogu.com.cn/upload/image_hosting/tdn2yas8.png)

其中红色段代表凸壳。最终总复杂度 $\mathcal O(n)$。
