设 $dp_{i,j,k}$ 为走到 $(i,j,k)$ 的方案数。则 $dp_{i,j,k}=\sum\limits_{x\subseteq i}dp_{x,j,k}+\sum\limits_{x\subseteq j}dp_{i,x,k}+\sum\limits_{x\subseteq k}dp_{i,j,x}$。时间复杂度巨大，完全过不了。

---
$o=0$。

所有位本质上是相同的，换句话说 $dp_{i,j,k}$ 只和 $\operatorname{popcount}(i),\operatorname{popcount}(j)$ 和 $\operatorname{popcount}(k)$ 有关。所以转换一下状态，定义 $dp_{i,j,k}$ 为走到 $\operatorname{popcount}(x)=i,\operatorname{popcount}(y)=j,\operatorname{popcount}(z)=k$ 的点的方案数。

相当于有三个维度，每次选择一个维度往前走任意格。对于第一维，容易想到枚举之前的 $\operatorname{popcount}$ 为 $p$，因为之前可以是任意 $p$ 位，相当于 $i$ 位中选 $p$ 位，所以系数为 $\dbinom ip$。第二、三维同理。

所以 $dp_{i,j,k}=\sum\limits_{p=0}^{i-1}\dbinom ip dp_{p,j,k}+\sum\limits_{p=0}^{j-1}\dbinom jp dp_{i,p,k}+\sum\limits_{p=0}^{k-1}\dbinom kp dp_{i,j,p}$。

---
$o\le10$。

数据范围提示我们去容斥。

假设可以且必须经过障碍。当经过一个障碍 $(x,y,z)$ 且经过它后可达 $(n,m,r)$ 时方案数为 $dp_{\operatorname{popcount}(x),\operatorname{popcount}(y),\operatorname{popcount}(z)}\cdot dp_{\operatorname{popcount}(n-x_i),\operatorname{popcount}(m-y_i),\operatorname{popcount}(r-z_i)}$。经过多个障碍的方案数就是把所有相邻的产生的贡献给乘起来。

枚举经过哪些障碍（要保证依次经过可以到达），答案即为不经过方案数，减去经过一个方案数，加上经过两个方案数，再减去经过三个方案数，以此类推。

---
$o\le10^4$ 正解。

注意到虽然范围很大，但障碍不多，甚至可以 $O(o^2)$ 冲过，考虑 $O(o^2)$ 做法。

以下将障碍和目标点统称为关键点，共有 $o+1$ 个。设 $f_i$ 为到达第 $i$ 个关键点的方案数。

考虑优化 $o\le10$ 的容斥。因为肯定是先经过 $x,y,z$ 小的点在经过大的点所以不妨以 $x$ 为第一关键字，$y$ 为第二关键字，$z$ 为第三关键字把关键点排个序。

如果可以无障碍地到达第 $i$ 个点，则方案为 $dp_{\operatorname{popcount}(x_i),\operatorname{popcount}(y_i),\operatorname{popcount}(z_i)}$。

枚举上一个关键点 $j$，保证 $j$ 可到 $i$。则从 $(0,0,0)$ 到第 $j$ 个关键点的方案数为 $f_j$；从第 $j$ 个关键点到第 $i$ 个关键点的方案数为 $dp_{\operatorname{popcount}(x_i-x_j),\operatorname{popcount}(y_i-y_j),\operatorname{popcount}(z_i-z_j)}$，相乘即可。不难发现其本质就是容斥的过程，只不过经过有个先后顺序就可以这样 dp。
