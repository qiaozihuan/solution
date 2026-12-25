注意到：$1, 3$ 操作直接上树剖 + 可持久化线段树即可，关键是如何处理 $2$ 操作。

$(x, y)$ 路径上的点 $i$ 到 $y$ 的距离为 $s$，则这个点对答案的贡献为 $\sum_{k = 1}^s k \times a_i$，也就是 $\dfrac{s(s + 1)}{2} \times a_i$。

我们要求的就是：

$$\sum_{i \in (x, y)} \dfrac{dis(i, y) \times (dis(i, y) + 1)}{2} \times a_i$$

现在考虑这个东西怎么维护。

我们首先找到 $x, y$ 的 LCA，设这个 LCA 为 $z$。

那么答案可以分成两段：

$$\sum_{i \in (z, y)} \dfrac{dis(i, y) \times (dis(i, y) + 1)}{2} \times a_i$$

$$\sum_{i \in (x, z)} \dfrac{dis(i, y) \times (dis(i, y) + 1)}{2} \times a_i$$

注意这两段里 $z$ 只能算一次，如果你计算了两次 $z$ 的贡献记得在后面减掉。

我们考虑如何维护这两段的答案。

首先，针对 $(z, y)$ 路径上的点，我们不难发现它到 $y$ 的距离就是 $dep_y - dep_i$。

上面的式子转化为：

$$\sum_{i \in (z, y)} \dfrac{(dep_y - dep_i) \times (dep_y - dep_i + 1)}{2} \times a_i$$

我们把括号拆开：

$$\sum_{i \in (z, y)} \dfrac{dep_y^2 + dep_y - 2dep_idep_y - dep_i + dep_i^2}{2} \times a_i$$

把项拆开，得到以下几个式子：

$$dep_y^2\sum_{i \in (z, y)}a_i$$

$$dep_y\sum_{i \in (z, y)}a_i$$

$$-2 dep_y\sum_{i \in (z, y)}dep_i \times a_i$$

$$-\sum_{i \in (z, y)}dep_i \times a_i$$

$$\sum_{i \in (z, y)}dep_i^2 \times a_i$$

不难发现，我们只需要分别维护：$\sum a_i$，$\sum dep_i \times a_i$ 和 $\sum dep_i^2 \times a_i$ 即可，而这三项都很容易维护。

然后我们再来看 $(x, z)$ 路径上的点，不难发现这条路径上的点到 $y$ 的距离都可以转化成 $dep_y - dep_z + dep_i - dep_z$。

不难发现：$dep_y$ 和 $dep_z$ 都是定值，我们令 $k = dep_y - dep_z - dep_z$，距离就是 $k + dep_i$。

代回原式中得到：

$$\sum_{i \in (x, z)} \dfrac{(k + dep_i) \times (k + dep_i + 1)}{2} \times a_i$$

把括号拆开：

$$\sum_{i \in (x, z)} \dfrac{k^2 + k + 2k dep_i + dep_i + dep_i^2}{2} \times a_i$$

还是把项拆开：

$$k^2\sum_{i \in (x, z)}a_i$$

$$k \sum_{i \in (x, z)}a_i$$

$$2k \sum_{i \in (x, z)}dep_i \times a_i$$

$$\sum_{i \in (x, z)} dep_i \times a_i$$

$$\sum_{i \in (x, z)} dep_i^2 \times a_i$$

和刚才一样，分别维护 $\sum a_i$，$\sum dep_i \times a_i$ 和 $\sum dep_i^2 \times a_i$ 即可。

计算过程中记得随时取模，否则会爆 `long long`。

另外两段计算完之后，$z$ 被重复计算了两次，记得单独减去 $z$ 的贡献。

我的可持久化线段树写得比较独特，没啥参考价值，代码就不放了。
