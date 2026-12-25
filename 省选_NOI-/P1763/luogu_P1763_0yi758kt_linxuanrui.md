首先这题显然是迭代加深搜索。我们枚举最终拆分出的分数个数，以及分母最大的数，并进行 DFS。

接下来开始剪枝。首先，因为我们保证了分母的大小递增，所以，如果填这个分母会导致分数之和小于 $\dfrac{a}{b}$，我们可以提前 `break`。

然后是一个最重要的剪枝。我们可以对于最后两个分数作特殊处理。

假设我们有 $\dfrac{1}{x}+\dfrac{1}{y}=\dfrac{a}{b}$，则我们有两种处理方法：

---

法一：原式等价于 $bx+by=axy$，即 $a^2xy-abx-aby=0$，$(ax-b)(ay-b)=b^2$。

而 $ax-b$ 和 $ay-b$ 显然都是整数，所以 $ax-b\mid b^2$，枚举这个东西可以做到 $O(\sqrt b+d(b^2))$，其中前面的 $\sqrt b$ 是分解质因数，后面的 $d(x)$ 表示 $x$ 的因数个数。

---

法二：不妨设 $\dfrac{1}{x}+\dfrac{1}{y}=\dfrac{x+y}{xy}=\dfrac{ak}{bk}$，即 $\begin{cases}x+y=ak\\xy=bk\end{cases}$。整理可得 $x^2-akx+bk=0$。

因为这个方程有解，所以 $\Delta=a^2k^2-4bk\ge 0$，即 $k\ge\dfrac{4b}{a^2}$。

同时，我们需要有 $x,y\le lim$，其中 $lim$ 是“前面最优解的最大分母”和“迭代加深搜索枚举的最大分母”取 $\min$。

所以我们有：$\begin{cases}ak=x+y\le2lim\\bk=xy\le lim^2\end{cases}$，即 $k\le\min\left(\dfrac{2lim}{a},\dfrac{lim^2}{b}\right)$。

---

可以发现，上面的做法在 $b$ 小的时候跑得快，下面的做法在 $b$ 大的时候跑得快。所以说，我们只需要将两者结合起来，就可以通过此题。
