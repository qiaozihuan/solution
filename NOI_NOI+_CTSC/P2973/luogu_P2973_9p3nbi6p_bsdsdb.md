题意：一个无向图，$1$ 号节点有个炸弹，每一个时刻他有 $\frac PQ$ 的概率爆炸，此时游戏结束；如果他没爆炸，他会在所有邻点中随机选择一个走过去。对于每个节点 $x$ 求炸弹在 $x$ 爆炸的概率。$n\le300$。

事实上，本篇题解解决的是这个问题的强化版：对每一对 $(x,y)\in[1,n]^2$，求炸弹从 $x$ 开始走到 $y$ 爆炸的概率。但是好像对着原题面也不难想到这个思路（？

为了方便记 $p:=\frac PQ$。设 $\mathrm{dp}_{i,j}$ 表示炸弹从 $i$ 出发在 $j$ 爆炸的概率。容易写出方程：

$$
\mathrm{dp}_{i,j}=[i=j]p+\frac{1-p}{d_i}\sum_{(i,k)\in E}\mathrm{dp}_{k,j}
$$

其中，$E$ 表示边集，$d_i$ 表示点 $i$ 的度。发现方程有点类似矩阵？于是考虑构造两个矩阵 $M,I'$：

$$
M_{i,j}\gets[(i,j\in E)]\frac{1-p}{d_i}\\
I'\gets[i=j]p
$$

然后就有：

$$
\mathrm{dp}=I'+M\mathrm{dp}=(I-M)^{-1}I'
$$

由于 $I,M,I'$ 已知，矩阵求逆即可。

要是 $I-M$ 不可逆呢？

[Gershgorin 圆盘定理](https://en.wikipedia.org/wiki/Gershgorin_circle_theorem)：对于一个复数组成的方阵 $A$，令 $\displaystyle R_i:=\sum_{j\neq i}A_{i,j},D_i:=\{z\in\Complex\mid\lvert z-A_{i,i}\rvert\le R_i\},D:=\bigcup_{i=1}^nD_i$，则对于 $A$ 的每个[特征值](https://www.bilibili.com/video/BV1Ls411b7oL/) $\lambda$，有：

$$
\lambda\in D
$$

特征值的某个性质：一个 $n$ 阶方阵有 $n$ 个特征值。

特征值的另一个性质：设 $A$ 的 $n$ 个特征值为 $\{\lambda_i\}_{i=1}^n$，则：

$$
\prod_{i=1}^n\lambda_i=\det(A)
$$

组合在一起，我们得到：如果 $0\notin D$，则 $\det(A)\neq0$，则 $A$ 可逆。

回到本题，设 $J:=I-M$，由于图没有自环（有也可以直接去掉，不影响答案），$J_{i,i}=1$，又根据定义有 $R_i=\displaystyle\sum_{j\neq i}=p$，所以 $0\in D_i$ 只有可能是 $p=1$，这种情况直接输出答案即可。$p<1$ 时，$0\notin D$，$I-M$ 可逆。
