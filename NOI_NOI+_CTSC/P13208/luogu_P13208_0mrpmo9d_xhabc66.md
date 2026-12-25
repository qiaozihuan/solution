我怎么能独立切紫了？

-------

首先注意到连线可以是观景台到圆上任意一点， 这很乱斗。考虑到 $\lim_{R \to 0}$ 时的本问题是一个经典问题，于是考虑是否可以将本题转化为“圆心到观景台的连线”进行考虑。

注意到当线过圆心时**过线的圆关于线段中点中心对称**，于是当该线与某一圆相切时，一定会与另一圆在另一侧相切。所以此时无法通过移动线来避免相切的情况。

故当过圆心线不合法时，其它线一定不合法。所以可以以过圆心线代替所有线。

接下来考虑如何判断线过不过圆。

首先，当 $\gcd(x,y)\neq 1$ 时一定不过圆。所以下文默认 $\gcd(x,y)=1$。

设直线为 $l$，则对于任意点 $A_{x,y}$，过 $A_{x,y}$ 作 $l$ 的垂线，垂足为 $B_{x,y}$，过 $A_{x,y}$ 作竖直方向直线与 $l$ 交于 $C_{x,y}$，则有 $\forall (x_1,y_1),(x_2,y_2),(\triangle ABC)_{x_1,y_1} \sim (\triangle ABC)_{x_2,y_2}$，证明显然。

显然，$l$ 合法的充要条件是 $\forall(x,y),(AB)_{x,y}>\dfrac{R}{10^6}$，也就是 $\min(AB)_{x,y}>\dfrac{R}{10^6}$。由上文可知，$\dfrac{AB}{AC}=k$（$k$ 为定值），那么 $AC$ 最短等价于 $AB$ 最短。

设观景台为原点，$l$ 连接 $(0,0)$ 和 $(X,Y)$，则 $l:y=\dfrac{Y}{X}x$。故 $(AC)_{x,y}=|\dfrac{Y}{X}x-y|$。不妨设 $\dfrac{Y}{X}x>y$。

注意到 $y\in Z$，所以在 $x$ 固定的情况下，$\min(AC)_{x,y}=\dfrac{Y}{X}x-y=\dfrac{Y}{X}x-\lfloor \dfrac{Y}{X}x \rfloor=\dfrac{Yx \bmod X}{X}$。

由于 $\gcd(X,Y)=1$，且 $x$ 有 $X$ 中取值，故 $Yx \bmod X$ 是模 $X$ 的**完全剩余系**，其最小值为 $1$。故 $\min AC = \dfrac{1}{X}$。再有初等几何不难得出 $\min AB = \dfrac{1}{\sqrt{X^2+Y^2}}$，也就是有 $\dfrac{1}{\sqrt{X^2+Y^2}}>\dfrac{R}{10^6}$。设 $a=\dfrac{10^6}{R}$，也就是：
$$X^2+Y^2<a^2$$

那么可以得出一个式子：
$$ans=\sum_{i=1}^{N}\sum_{j=1}^{N}[\gcd(i,j)=1][i^2+j^2<a^2]$$
运用经典莫比乌斯反演 $[n=1]=\sum_{d|n}\mu(d)$ 推式子：

$$ans=\sum_{i=1}^{N}\sum_{j=1}^{N}([i^2+j^2<a^2]\sum_{d|\gcd(i,j)}\mu(d)$$
$$ans=\sum_{i=1}^{N}\sum_{j=1}^{N}([i^2+j^2<a^2]\sum_{d|i,d|j}\mu(d)$$
$$ans=\sum_{d=1}(\mu(d)\sum_{i=1}^{\frac{N}{d}}\sum_{j=1}^{\frac{N}{d}}([d^2(i^2+j^2)<a^2])$$
$$ans=\sum_{d=1}(\mu(d)\sum_{i=1}^{\frac{N}{d}}\sum_{j=1}^{\frac{N}{d}}([j<\sqrt{\dfrac{a^2}{d^2}-i^2}])$$
$$ans=\sum_{d=1}(\mu(d)\sum_{i=1}^{\frac{N}{d}}\sum_{j=1}^{\min(\frac{N}{d},\sqrt{\frac{a^2}{d^2}-i^2}-eps)}1$$
$$ans=\sum_{d=1}(\mu(d)\sum_{i=1}^{\frac{N}{d}}\lfloor\min(\frac{N}{d},\sqrt{\frac{a^2}{d^2}-i^2}-eps)\rfloor$$
减去 $eps$ 是因为不能取等。

现在这个式子爆算的时间复杂度是 $O(\sum_{d=1}^{N}\frac{N}{d})=O(N\log N)$，完全不能接受。接下来进行优化。

首先注意到当 $\dfrac{a^2}{d^2}-i^2 \le 1$ 时完全不用计算。即当 $\dfrac{a^2}{d^2}> i^2$ 才需计算，这样 $i$ 的上界就变为了 $\dfrac{a}{d}$。

其次，若当 $i=1$ 时仍然满足 $\dfrac{a^2}{d^2}-i^2 \le 1$，则当 $d$ 取本值时完全没有贡献，无需计算，即 $d<\dfrac{\sqrt{2}}{2}a$ 时才需计算。

这样时间复杂度即变成了 $O(\sum_{d=1}^{a}\frac{a}{d})=O(a\log a)$，总时间复杂度是 $O(T\dfrac{10^6}{R}\log\dfrac{10^6}{R})=O(13815510T)$。由于此算法常数较小，故可以通过（我用了 $3.15s$）。

**最后，一定记得要开 `long long` ！**
