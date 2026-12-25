# 前言
此内容难度较高，请确保您已经学会这些内容：

1. $\sum$ 符号。
2. 高一数学第一章全部（集合与简单逻辑用语），并且可以理解集合之差。

在阅读此文章时，**请随时跟随演算**，否则可能会导致无法理解文章全部内容。

如果您的目的并非完全理解线性规划与单纯形法的全部内容，可以只看【题意】和【解决】两部分，这样你可能会觉得单纯形法与高斯消元法难度相同，但是**应当看证明部分的定理 $8$**。

在本文，所有的下标都是整数。

祝好运。

# 题意

给定标准型线性规划（只有 $x_i$ 是变量）：

最大化目标函数 $z$ 
$$z=\sum_{i=1}^nc_ix_i$$

满足约束
$$\forall 1\le i\le m,\sum_{j=1}^nA_{i,j}x_j\le b_i$$
$$\forall 1\le i\le n,x_i\ge 0$$

如果不存在满足所有约束的解，输出`Infeasible`。

如果解可以取到无穷大，输出一行`Unbounded`。

否则输出使目标函数最大的解中目标函数的值，并输出一组变量的构造。
# 解决
## I·松弛

我们新增一些变量 $x_{n+1},x_{n+2},\dots x_{n+m}$，让 $b$ 的所有下标都增加 $n$ ，将主要的约束（上文第 $2$ 行）化作等式约束和非零约束（看不懂的话就回去看题干）：
$$\forall 1\le i\le m,x_{i+n}= b_{i+n}-\sum_{j=1}^nA_{i,j}x_j$$
$$\forall 1\le i\le m,x_{i+n}\ge 0$$

于是，约束变为：
$$\forall 1\le i\le m,x_{i+n}= b_{i+n}-\sum_{j=1}^nA_{i,j}x_j$$
$$\forall 1\le i\le n+m,x_{i}\ge 0$$

我们把等式约束中等号左边的变量称作**基本变量**，等号右边的变量称作**非基本变量**。规定基本变量的下标所构成的集合为集合 $B$，非基本变量的下标所构成的集合为集合 $N$。

那么，最终的约束可以简化为
$$\forall i\in B,x_{i}= b_{i}-\sum_{j\in N}A_{i,j}x_j$$
$$\forall 1\le i\le n+m,x_{i}\ge 0$$

在此后，我们都将会省略非负约束，即只写等式约束：
$$\forall i\in B,x_{i}= b_{i}-\sum_{j\in N}A_{i,j}x_j$$

我们将目标函数稍加扩展，可以得到
$$z=v+\sum_{i\in N}c_ix_i$$

刚开始，$v=0$。

于是我们得到了一个完整的松弛型：
$$z=v+\sum_{i\in N }c_ix_i$$
$$\forall i\in  B ,x_{i}= b_{i}-\sum_{j\in  N }A_{i,j}x_j$$

容易发现，松弛型与标准型是等价的。

我们在后续中，只讨论**基本解**，即**所有非基本变量都为 $0$ 的解**，可能这是不满足所有约束条件的，但最终本算法会得到应有的答案。

可以说，单纯形法的本质就是转换松弛型，实现基本变量与非基本变量之间的等价变换，并不断优化基本可行解，最终找到最优解。

## II·转动
在正式求解之前，我们要先介绍一个很重要的操作。

我们选取一个非基本变量作为**替入变量**，选取一个基本变量作为**替出变量**，假设替入变量为 $x_k$，替出变量为 $x_i$。

在进行转动（PIVOT）操作时，我们会有以下几个假设：
1. $A_{i,k}\ne 0$
2. $i\in  B $
3. $k\in  N $

我们的目标是将以 $x_i$ 为基本变量的等式约束转换为以 $x_k$ 为基本变量的等式约束。

对于 $x_i$ 所在的等式约束，有
$$x_i=b_{i}-\sum_{j\in  N }A_{i,j}x_j$$

即为
$$x_i=b_{i}-A_{i,k}x_k-\sum_{j\in  N -\{k\}}A_{i,j}x_j$$
$$\frac{1}{A_{i,k}}x_i=\frac{b_{i}}{A_{i,k}}-x_k-\sum_{j\in  N -\{k\}}\frac{A_{i,j}}{A_{i,k}}\cdot x_j$$
$$x_k=\frac{b_{i}}{A_{i,k}}-\frac{1}{A_{i,k}}x_i-\sum_{j\in  N -\{k\}}\frac{A_{i,j}}{A_{i,k}}\cdot x_j$$

此时，如果我们将 $ N \gets N \cup \{i\}-\{k\}$，$ B \gets B \cup \{k\}-\{i\}$，那么这一行就成为了一个**以 $x_k$ 为基本变量的等式约束**。

但是，对于其它的约束，其仍含有 $x_k$ 这一基本变量项，不满足等式约束的要求。

怎么办呢？用类似高斯消元法的思路将这一个以 $x_k$ 为基本变量的等式约束**代入所有的等式约束（不含自己）**，自然，剩余的等式约束都回归正常了。

当然，容易发现，转动前后的两个松弛型等价。

## III·求解
我们假设我们有了一个**基本解可行**（基本解满足所有约束）的松弛型线性规划，所以有：
$$\forall i\in  B ,b_i\ge 0$$

我们如果可以选取目标函数中含有正系数的非基本变量，让其增大，而其它不变，便可以使目标函数变大。

我们可以通过**转动**来使一个正系数的非基本变量变成基本变量，让其拥有变大的可能。

我们取**下标最小的一个在目标函数中系数为正的非基本变量**作为**替入变量（$x_k$）**。

将**对替入变量约束最紧的等式约束中下标最小的所对应的基本变量**作为**替出变量（$x_i$）**。

何意味？替入变量的选取规则十分易懂，但是什么叫“约束最紧”？

所谓“约束最紧”，指的是迫使替入变量增长最小的等式约束，即对于以 $x_i$ 为基本变量的等式约束：
$$x_{i}= b_{i}-\sum_{j\in  N }A_{i,j}x_j$$

即
$$x_i=b_{i}-A_{i,k}x_k-\sum_{j\in  N -\{k\}}A_{i,j}x_j$$

由于非基本变量皆为 $0$，所以有
$$0\le x_i=b_{i}-A_{i,k}x_k$$

即
$$A_{i,k}x_k\le b_{i}$$

若 $A_{i,k}\le0$，由于 $b_i\ge 0$ ，故在此约束中 $x_k$ 可以无限增长，此约束对 $x_k$ 没有限制作用。

当 $A_{i,k}>0$ 时，有
$$x_k\le \frac{b_{i}}{A_{i,k}}$$

对于替入变量 $x_k$ 所有的这些约束中，对其限制最强，即 $\frac{b_{i}}{A_{i,k}}$ 最小的为**约束最紧的等式约束**。

(当然，如果你连一个这样的约束都找不到，那说明目标函数可以通过 $x_k$ 的无限增长而无限增长，即**无界**。)

我们每次找到替入、替出变量之后将其**转动**，然后继续找替入、替出变量、转动……直到目标函数无正系数，此时的最优解便是原线性规划的最优解（证明见后文）。

## IV·初始

现在，唯一的问题就是如何找到一组初始的基本解可行的松弛型线性规划。

我们再次回到标准型线性规划：

最大化目标函数 $z$ 
$$z=\sum_{i=1}^nc_ix_i$$

满足约束
$$\forall 1\le i\le m,\sum_{j=1}^nA_{i,j}x_j\le b_i$$
$$\forall 1\le i\le n,x_i\ge 0$$

我们重新设立一个和它有关的标准型线性规划 $L$ ：

最大化目标函数 $z$ 
$$z=-x_0$$

满足约束
$$\forall 1\le i\le m,-x_0+\sum_{j=1}^nA_{i,j}x_j\le b_i$$
$$\forall 0\le i\le n,x_i\ge 0$$

容易发现，如果此线性规划的目标函数最大值为 $0$ ，那么，此时的约束为：
$$\forall 1\le i\le m,\sum_{j=1}^nA_{i,j}x_j\le b_i$$
$$\forall 1\le i\le n,x_i\ge 0$$

恰好是原线性规划的约束！

所以，我们可以通过解这个线性规划 $L$ 来获得原线性规划的一组可行解。

那么，我们如何解呢？

如果 $b_i\ge0$ 对于任意 $i\in[1,m]$ ，都成立。那么所有变量都为零便是一组初始可行解。

否则，

[$\text{\color{white}以上完成于2026.1.16 21:51:??}$]()

我们找到最小的一个 $b_i$，即 $b_i$ 之中为负数且绝对值最大的那个，设为  $b_j$，那么以 $x_0$ 为替入变量，$x_j$ 为替出变量，进行一次转动，那么转动之后，就可以得到一组与 $L$ 等价的，基本初始解可行的松弛型。（证明见后文）

之后，使用 III 中介绍的方法，将其解出，若目标函数值可以取到 $0$，那么可以将所有 $x_0$ 项删去，得到
$$\forall i\in  B ,x_{i}= b_{i}-\sum_{j\in  N }A_{i,j}x_j$$

这是什么？这就是与最初线性规划约束等价的约束。当然，我们应当防备一下，如果 $x_0$ 成为基本变量，我们应该将其 PIVOT 成非基本变量。（此处可行性证明见后文）

我们把原目标函数
$$z=\sum_{i=1}^nc_ix_i$$

通过与高斯消元类似的思路代入所有的非基本变量，可以得到
$$z=v+\sum_{i\in N }c_i'x_i$$

至此，我们得到了一个初始可行基本解。

那么，如果 $L$ 取不到 $0$，怎么办？

容易发现，如果原线性规划有可行解，那么必然 $L$ 可以取到 $0$。既然并未取到，说明原线性规划无解！

至此算法描述部分结束。

# 证明

最终目标：证明线性规划基本定理：上述算法正确。
## 引理 $1$

这是一个很有用的引理。

引理 $1$:若对于任意一组 $x_1,x_2,x_3,\dots,x_n$ 都有
$$\sum_{i=1}^nc_ix_i=v+\sum_{i=1}^nb_ix_i$$

则有
$$\forall 1\le i\le n,c_i=b_i$$
$$v=0$$

证明：

代入 $x_1=0,x_2=0,x_3=0,\dots,x_n=0$，可得
$$0=v$$

记 $1\le k\le n$ ,代入
$$x_i=\begin{cases}0,i\ne k\\1,i=k\end{cases}$$

则有
$$c_k=c_k$$

令 $k$ 遍历 $1$ 到 $n$，则原命题得证。

证毕！

[$\text{\color{white}以上完成于2026.1.17 10:32:29}$]()

## 引理 $2$ 

我们再次看向标准型线性规划：

最大化目标函数 $z$ 
$$z=\sum_{i=1}^nc_ix_i$$

满足约束
$$\forall 1\le i\le m,\sum_{j=1}^nA_{i,j}x_j\le b_i$$
$$\forall 1\le i\le n,x_i\ge 0$$

我们重新设一个线性规划 $R$

**最小化**目标函数 $z'$ 
$$z'=\sum_{i=1}^mb_iy_i$$

满足约束
$$\forall 1\le i\le n,\sum_{j=1}^mA_{j,i}y_j\ge c_i$$
$$\forall 1\le i\le m,y_i\ge 0$$

引理 $2$（线性规划弱对偶性）： 对于任意一组 $x_1,x_2,x_3,\dots,x_n$ 和任意一组 $y_1,y_2,y_3,\dots,y_m$，恒有
$$z\le z'$$

证明：

[$\text{\color{white}以上完成于2026.1.17 10:47:40}$]()

注意到 $y_i\ge0,x_i\ge0$，所以有 

$$\begin{aligned}z'&=\sum_{i=1}^mb_iy_i\\&\ge\sum_{i=1}^m(\sum_{j=1}^nA_{i,j}x_j)y_i\\&=\sum_{j=1}^nx_j\sum_{i=1}^mA_{i,j}y_i\\&\ge\sum_{j=1}^nc_jx_j\\&=z\end{aligned}$$

证毕！

## 引理 $3$

引理 $3$:**解决 III** 中介绍的方法可以在算法结束之后得到一个可行解。

[$\text{\color{white}以上完成于2026.1.17 22:19:05}$]()

我们要使用一种非常好用的一种证明思路：循环不变式。其本质与数学归纳法略有相同。

**循环伊始**：此方法已要求为一个基本解可行的松弛型。

**循环途中**：这一次循环之前，为一个基本解可行的松弛型。我们选择对于此替入变量限制最紧的变量。对于 PIVOT 过程之后的以原替入变量（$x_k$）为新基本变量的等式约束，其为
$$x_k=\frac{b_{i}}{A_{i,k}}-\frac{1}{A_{i,k}}x_i-\sum_{j\in  N -\{k\}}\frac{A_{i,j}}{A_{i,k}}\cdot x_j$$

由 $A_{i,k}>0,b_i\ge 0$，可知 $\dfrac{b_{i}}{A_{i,k}}\ge0$，当此等式中非基本变量皆取 $0$ 时，有
$$x_k=\frac{b_{i}}{A_{i,k}}\ge0$$

满足约束。

对于其余等式约束，在 PIVOT 之后依然等价于原式，即
$$x_{t}= b_{t}-\sum_{j\in  N }A_{t,j}x_j$$

等号右边除了 $x_k$ 以外的所有变量皆属于非基本变量，在基本解中等于 $0$。那么此时有
$$x_{t}= b_{t}-A_{t,k}x_k$$

即
$$x_{t}= b_{t}-A_{t,k}\frac{b_{i}}{A_{i,k}}$$

若 $A_{t,k}\le0$，则又由 $b_t\ge0$ 有 $b_{t}-A_{t,k}\dfrac{b_{i}}{A_{i,k}}\ge0$ 满足约束。

否则由于选择的约束最紧，根据解决 III 所描述，有
$$\frac{b_{t}}{A_{t,k}}\ge \frac{b_{i}}{A_{i,k}}$$

变形可得
$$x_t=b_{t}-A_{t,k}\dfrac{b_{i}}{A_{i,k}}\ge0$$

因此，所有约束皆满足。

**循环终末**：到此时，**约束皆满足【循环不变】**，因此在此时依旧满足约束。

由此，证毕！

[$\text{\color{white}以上完成于2026.1.17 23:47:46}$]()

## 引理 $4$

引理 $4$：若 $ N , B $ 确定，则只有一组 $A,b,c,v$ 与原线性规划完全等价。

证明：假设最初的基本解可行的松弛型为

$$z=v+\sum_{i\in N }c_ix_i$$
$$\forall i\in  B ,x_{i}= b_{i}-\sum_{j\in  N }A_{i,j}x_j$$

新的 $ B , N $ 分别记作 $ B' , N' $ 

考虑反证法，若有两组分别满足，分别记为 $A',b',c',v'$ 和 $A'',b'',c'',v''$，则有

$$z=v''+\sum_{i\in N' }c''_ix_i$$
$$\forall i\in  B' ,x_{i}= b''_{i}-\sum_{j\in  N' }A''_{i,j}x_j$$

$$z'=v'+\sum_{i\in N' }c_i'x_i$$
$$\forall i\in  B' ,x_{i}= b'_{i}-\sum_{j\in  N' }A'_{i,j}x_j$$

由于三者等价，所以对于任意一组 $N'$ 所描述的基本变量，都有（由于等价，所以任意一组基本变量算出来的目标函数应当相等，即 $z''=z'$）
$$v''+\sum_{i\in N' }c''_ix_i=z''=z'=v'+\sum_{i\in N' }c_i'x_i$$

也就是
$$\sum_{i\in N' }c''_ix_i=(v'-v')'+\sum_{i\in N' }c_i'x_i$$

由引理 $1$ 可知

$$v'=v'',\forall i\in  N' ,c_i''=c_i'$$

同理，对于任意一组 $N'$ 所描述的基本变量，都有（同样的，由于等价，所以非基本变量与基本变量之间关系应当相同，故两种方式计算出的 $x_i$ 应当相等）
$$\forall i\in  B' , b''_{i}-\sum_{j\in  N' }A''_{i,j}x_j= b'_{i}-\sum_{j\in  N' }A'_{i,j}x_j$$

同理可得
$$\forall i\in  B' ,j\in  N' ,A'_{i,j}=A''_{i,j},b'_i=b''_i$$

证毕！

[$\text{\color{white}以上完成于2026:1:18 01:02:43}$]()

## 引理 $5$

我们规定，若在解决 III 中，先后出现两次完全相同的松弛型，那么称作算法陷入【**循环**】。

引理 $5$:在 $(^{n+m}_m)$ 次循环之后，要么 解决 III 陷入【**循环**】，要么结束。

证明：由引理 $4$，

[$\text{\color{white}以上完成于2026.1.18 01:07:29}$]()

容易得到在所有等价的松弛型中，其异同只与 $\mathbb{N,B}$ 选择有关。

因此，在所有与初始松弛型等价的松弛型共有 $(^{n+m}_m)$ 种。

由鸽巢原理，当超过 $(^{n+m}_m)$ 次循环后，如果循环仍未结束，则必有两次松弛型完全相同，即陷入【**循环**】。

证毕！

## 引理 $6$

[$\text{\color{white}以上完成于2026.1.18 11:49:57}$]()

引理 $6$：解决 III 中每一次 PIVOT 操作后，目标函数单调不降。

证明：每一次 PIVOT 操作之后，替入变量都从基本变量变为了非基本变量，一定不会变小（因为基本变量在基本解中皆为 $0$，而由于非负约束，基本变量 $\ge0$），而原目标函数中替入变量的系数 $>0$，所以目标函数一定不减。

证毕！

## 引理 $7$

引理 $7$：解决 III  不会陷入【**循环**】。

证明：我不会证。

对，我确实不会证。

拜托，这个引理连恨不得什么都给你证了的《算法导论》都说：
> 此处略去对这个引理的证明。

如有需要，请自己查询`Bland 规则`。

~证毕！~

[$\text{\color{white}以上完成于2026.1.19 22:24:47}$]()

## 定理 $8$

定理 $8$（线性规划强对偶性）：在解决 III 中的方法结束之后，如果答案并非无界，则会得到一组最优解。

如果你是被前言指引过来的，那么此定理可以被理解为：当线性规划有解有界时，其对偶型线性规划（详见引理 $2$）的解与原始线性规划的解**相同**。

证明：
由引理 $3$，可以得到在循环终末，所得解合法。

先规定，最初的线性规划标准型为：

最大化目标函数 $z$ 
$$z=\sum_{i=1}^nc_ix_i$$

满足约束
$$\forall 1\le i\le m,\sum_{j=1}^nA_{i,j}x_j\le b_i$$
$$\forall 1\le i\le n,x_i\ge 0$$

初始的线性规划松弛型为：

$$z=\sum_{i=1}^nc_ix_i$$
$$\forall 1\le i\le m,x_{i+n}= b_{i+n}-\sum_{j=1}^nA_{i,j}x_j$$

把目光放到引理 $2$ 中定义的对偶型线性规划中：

**最小化**目标函数 $z'$ 
$$z'=\sum_{i=1}^mb_iy_i$$

满足约束
$$\forall 1\le i\le n,\sum_{j=1}^mA_{j,i}y_j\ge c_i$$
$$\forall 1\le i\le m,y_i\ge 0$$

我们取解决 III 中最后的松弛型：
$$z=v'+\sum_{i\in N }c_i'x_i$$
$$\forall i\in  B ,x_{i}= b_{i}'-\sum_{j\in  N }A'_{i,j}x_j$$

我们规定，当 $i\in  B $ 时有：
$$c_i'=0$$

如果我们令

$$y_i=\begin{cases}0,i+n\notin  B \\-c'_{i+n},i+n\in  B \end{cases}$$

自然满足对偶型线性规划的所有非负约束。

由上，有
$$y_i=-c'_{i+n}$$

那么对于任意一组 $x_1,x_2,\dots,x_n$ 都有

$$\begin{aligned}\sum_{i=1}^nc_ix_i&=z\\&=v'+\sum_{i\in N }c_i'x_i\\&=v'+\sum_{i=1}^{n+m}c_i'x_i\\&=v'+\sum_{i=1}^{n}c_i'x_i+\sum_{i=1}^mc'_{i+n}x_{i+n}\\&=v'+\sum_{i=1}^{n}c_i'x_i-\sum_{i=1}^my_ix_{i+n}\\&=v'+\sum_{i=1}^{n}c_i'x_i-\sum_{i=1}^my_i(b_{i}-\sum_{j=1}^nA_{i,j}x_j)\\&=v'+\sum_{i=1}^{n}c_i'x_i-\sum_{i=1}^my_ib_{i}+\sum_{i=1}^my_i\sum_{j=1}^nA_{i,j}x_j\\&=(v'-\sum_{i=1}^mb_{i}y_i)+\sum_{j=1}^n(c'_j+\sum_{i=1}^my_iA_{i,j})x_j\end{aligned}$$

由引理 $1$，得

$$z=v'=\sum_{i=1}^mb_{i}y_i=z'$$

$$\forall j\in [1,m],c'_j+\sum_{i=1}^my_iA_{i,j}=c_j$$

又由 $c_j'\le0$，有
$$\forall j\in [1,m],\sum_{i=1}^my_iA_{i,j}=c_j-c'_j\ge c_j$$

因此，所有约束满足，即我们所构造的一组 $y$ 为对偶线性规划的一组合法解。

又由引理 $2$，可得原始线性规划最大值与对偶线性规划最小值都为 $z$。（如不理解，思考反证）

所以此时解决 III 所得的基本解为目标函数最优解。

证毕！

## 定理 $9$

定理 $9$：若原基本解无界，解决 III 报告无界。否则给出最优解并给出一组构造。

证明：根据上面的引理和说明，易证，留做习题答案略。

~~证毕！~~
## 定理 $10$

定理 $10$：若原线性规划无解，则解决 IV 报告无解，否则其将返回一组合法解。

证明：前半段在文本中有说明，故此处略。

重点是，为什么以下成立？
> 我们找到最小的一个 $b_i$，即 $b_i$ 之中为负数且绝对值最大的那个，设为  $b_j$，那么以 $x_0$ 为替入变量，$x_j$ 为替出变量，进行一次转动，那么转动之后，就可以得到一组与 $L$ 等价的，基本初始解可行的松弛型。

因为在 PIVOT 以后，对于以 $x_0$ 为基本变量的等式约束，有
$$x_0=\frac{b_{i}}{A_{i,0}}-\frac{1}{A_{i,0}}x_i-\sum_{j\in  N -\{0\}}\frac{A_{i,j}}{A_{i,0}}\cdot x_j$$

由于 $b_i\le0,A_{i,0}=-1\le0$，所以有 $\dfrac{b_{i}}{A_{i,0}}\ge0$。也就是满足约束。

所以对于其余的以 $x_t$ 为等式约束，由于 $A_{t,0}=A_{i,0}=-1$,可知它们的常数项变成了：
$$b_t-A_{t,0}\frac{b_{i}}{A_{i,0}}=b_t-b_i\ge0$$

于是，所有约束均合法。


证毕！
## 定理 $11$

定理 $11$（线性规划基本定理）：上述算法正确。

证明：同定理 $9$ 的证明。

~~证毕！~~

于是，算法正确性和可结束性证毕！

## 题外话·时间复杂度

那么其时间复杂度是什么呢？

——$\operatorname{O}(nmf)$，其中 $f$ 为转动次数。

那么 $f$ 是什么量级呢？由引理 $5$，$6$，为指数量级。

看似无法通过。但是，由于本题数据随机，所以使用此种方式就可以过。

这就是单纯形法的特点：理论最坏复杂度较差，但是平均时间复杂度较优。

[$\text{\color{white}以上完成于2026.1.21 19:05:40}$]()

# 代码

他喵的看了我这一通还不会写也是没救了（包括我自己）。

慢慢调整精度，注意数组要开 $201$！！！！！

代码：

```cpp
#include <cstdio>
#include <algorithm>
#include <cmath>
#include <set>
#include <cstring>
#include <iostream>
#define eps 1e-15l
using namespace std;
const int maxn=210;
long double fA[maxn][maxn],fb[maxn],fc[maxn];
long double A[maxn][maxn],b[maxn],c[maxn];
long double v;
bool B[maxn],N[maxn];
int n,m;
bool fail=0;
//bool start;
//void ptx(bool x=1)
//{
//	printf("z=%f",v);
//	for(int i=x;i<=n+m;++i)
//	{
//		if(N[i])
//		{
//			printf("+%fx_%d",c[i],i);
//		}
//	}
//	printf("\n");
//	for(int i=x;i<=n+m;i++)
//	{
//		if(B[i])
//		{
//			printf("x_%d=%f",i,b[i]);
//			for(int j=x;j<=n+m;++j)
//			{
//				if(N[j])
//				{
//					printf("-%fx_%d",A[i][j],j);
//				}
//			}
//			printf("\n");
//		}
//	}
//	printf("\n");
//}
void PRINT_ANS()
{
	// for(int i=1;i<=n+m;++i)
	// {
	// 	if(B[i]&&b[i]<0)
	// 	throw"";
	// }
	printf("%.10f\n",(double)v);
	// cout<<v<<endl;
	for(int i=1;i<n;++i)
	{
		if(B[i])
		{
			printf("%.10f ",(double)b[i]);
			// cout<<b[i]<<' ';
		}
		else
		{
			printf("0.00000000 ");
		}
	}
	if(B[n])
	{
		printf("%.10f\n",(double)b[n]);
		// cout<<b[n]<<endl;
	}
	else
	{
		printf("0.00000000\n");
	}
}
void PIVOT(int pin,int pout,bool x)
{
	for(int i=x;i<=n+m;++i)
	{
		if(i!=pout&&N[i])A[pin][i]=A[pout][i]/A[pout][pin];
		else A[pin][i]=0;
	}
	A[pin][pin]=0;
	A[pin][pout]=1/A[pout][pin];
	b[pin]=b[pout]/A[pout][pin];
	b[pout]=0;
	for(int i=x;i<=n+m;++i)
	{
		A[pout][i]=0;
	}
	B[pin]=1;
	N[pin]=0;
	B[pout]=0;
	N[pout]=1;
	for(int i=x;i<=n+m;++i)
	{
		if(i==pin||i==pout)continue;
		if(B[i])
		{
			//if(abs(A[i][pin])<eps)throw"";
			for(int j=x;j<=n+m;++j)
			{
				if(N[j]&&j!=pin)
				{
					A[i][j]-=A[i][pin]*A[pin][j];
				}
			}
			long double t=b[i];
			b[i]-=A[i][pin]*b[pin];
			
			A[i][pin]=0;
		}
	}
	for(int i=x;i<=n+m;++i)
	{
		if(N[i])
		{
			c[i]-=c[pin]*A[pin][i];
		}
	}
	v+=c[pin]*b[pin];
	c[pin]=0;
}
bool S(bool x)
{
	while(1)
	{
		int k=-12;
		long double tth=eps;
		for(int i=x;i<=n+m;++i)
		{
			if(N[i]&&c[i]>tth)
			{
				k=i;
				tth=c[i];
			}
		}
		if(k==-12)
		{
			return 1;
		}
		long double th=1e18;
		int pout=-12;
		for(int i=x;i<=n+m;++i)
		{
			if(B[i])
			{
				if(A[i][k]>eps)
				{
					if(pout==-1||b[i]/A[i][k]<th)
					{
						th=b[i]/A[i][k];
						pout=i;
					}
				}
			}
		}
		if(pout==-12)
		{
			return 0;
		}
		PIVOT(k,pout,x);
		//ptx();
	}
}
bool INIT_S()
{
	long double minr=-eps;
	int k=-12;
	for(int i=1;i<=m;++i)
	{
		if(fb[i]<minr)
		{
			minr=fb[i];
			k=i;
		}
	}
	for(int i=1;i<=m;++i)
	{
		for(int j=1;j<=n;++j)
		{
			A[i+n][j]=fA[i][j];
		}
		b[i+n]=fb[i];
		B[i+n]=1;
	}
	for(int i=1;i<=n;++i)
	{
		N[i]=1;
	}
	if(k==-12)
	{
		for(int i=1;i<=n;++i)
		{
			c[i]=fc[i];
		}
		//exit(0);
		return 1;
	}
	c[0]=-1;
	for(int i=1;i<=n+m;++i)
	{
		if(B[i])A[i][0]=-1;
	}
	N[0]=1;
//	for(int i=1;i<=m;++i)
//	{
//		if(b[i+n]<b[k+n])
//		{
//			throw"";
//		}
//	}
	//ptx(0);
	PIVOT(0,k+n,0);
	for(int i=0;i<=n+m;++i)
	{
		if(B[i])
		{
			if(b[i]<-eps);//throw"";
		}
	}
	//printf("%d-%d\n",k+n,0);
	//ptx(0);
	if(!S(0));//throw"";
	if(abs(v)>eps)
	{
		return 0;
	}
	v=0;
	for(int i=0;i<=n+m;++i)
	{
		A[i][0]=c[i]=A[0][i]=0;
	}
	for(int i=1;i<=n;++i)
	{
		if(B[i])
		{
			for(int j=1;j<=n+m;++j)
			{
				if(N[j])c[j]-=fc[i]*A[i][j];
			}
			v+=fc[i]*b[i];
		}
		else
		{
			c[i]+=fc[i];
		}
	}
	N[0]=B[0]=0;
	return 1;
}
int main()
{
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;++i)
	{
//		scanf("%lf",&fc[i]);
		cin>>fc[i];
	}
	for(int i=1;i<=m;++i)
	{
		for(int j=1;j<=n;++j)
		{
//			scanf("%lf",&fA[i][j]);
			cin>>fA[i][j];
		}
//		scanf("%lf",&fb[i]);
		cin>>fb[i];
	}
	if(!INIT_S())
	{
		printf("Infeasible\n");
		return 0;
	}
//	start=1;
	//ptx();
	if(!S(1))
	{
		printf("Unbounded\n");
		return 0;
	}
	PRINT_ANS();
	return 0;
}
```


# 后记

喵。

如有错误，请私聊联系。

THANKS FOR READING.

喵。

[$\text{\color{white}以上完成于2026.1.21 20:55:30}$]()

# SPECAIL THANKS

《算法导论》第三版-电子工业出版社-第 $29$ 章。

我的肝。

再见~~~喵。

[$\text{\color{white}本文完成于2026.1.22 14:09:50}$]()

[$\text{\color{white}本文第一次修改于2026.1.23 18:06:59}$]()

[$\text{\color{white}本文第二次修改于2026.4.10 21:19:50}$]()

# 后记 II

Update on 2026.4.10 21:03.

这是本人在今年一月份从《算法导论》中学习线性规划后对其的总结，因为可以加咕值就写了这道模板题的第一篇题解，依稀记得为了发这一篇题解写单纯性法的代码，一直 WA+TLE 最后一个 Subtask，用一个周交了 $120$ 发代码，最终发现自己数组少开了一位时 的那种欣喜若狂又无语至极的感觉。

但是，那 TM 是一月份的我啊，四月份的我再看我写的这一篇，只有一种感觉：这玩意是我写的？我咋看不懂呢？

没办法，正好发现一些错别字，我找到一些看着费劲的地方稍作修改，让这一篇更加易懂一些，可能也就是我这种不懂装懂自作聪明的蒟蒻能为世界做的唯一贡献了（好吧，这一项也做不好）。

于是，我就听着《学习时间到》《ティアドロップス》《超级自卑情结》《冬華色》完成了这一版的修改。（~~注：这些歌都好听~~）

（以及评论区一位大佬说我的代码没过 UOJ，我出于某些原因，在 $7$ 月之前可以说无法进 UOJ 了，所以很抱歉无法处理。）

希望读此篇的诸位大佬轻喷，诸位学习者看懂，以及（深吸一口气）R！P！+！+！！

以及，希望审核通过，谢谢你们的付出。

ciallo(∠・ω)~~~~~

watermouthhang 2026-4-10

# 后记 III

被卡精度，遂改代码。

watermouthhang 2026-6-12
