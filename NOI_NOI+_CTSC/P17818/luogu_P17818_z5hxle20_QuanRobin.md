我说实话，这题卡常数卡忒狠了吧。\
我看其他题解的神犇都在讲离线扫描 + 分层分块，这种思路我这个蒟蒻肯定是想不到的啦。\
只能带来 AVX2 指令集优化的根号版本了（不用 AVX2 优化过不去）。

---

# 一、根号分治 + AVX2

## 1. 根号分治

先上一个经典恒等式：

$$
\gcd(i,j)=\sum_{\substack{d\mid i\\d\mid j}}\varphi(d)
$$

交换求和顺序，原问题变成 $S=\sum_{d=1}^{D}\varphi(d)X_dY_d$。

其中，$X_d=\left\lfloor\frac{r_1}{d}\right\rfloor-\left\lfloor\frac{l_1-1}{d}\right\rfloor$，$Y_d=\left\lfloor\frac{r_2}{d}\right\rfloor-\left\lfloor\frac{l_2-1}{d}\right\rfloor$，$D=\min(r_1,r_2)$。

取阈值 $B$，对于 $d\le B$，直接暴力计算。

对于 $d>B$，利用整除分块维护四个整除函数的变化事件。两个端点在同一位置发生变化时，可以直接抵消；只有 $X_dY_d$ 真正变化时，才利用欧拉函数前缀和结算。

对于一个值不变的区间 $[L,R]$，其贡献为：

$$
\sum_{d=L}^{R}\varphi(d)X_dY_d
=X_LY_L\bigl(\Phi(R)-\Phi(L-1)\bigr)
$$

其中，$\Phi(x)=\sum_{i=1}^{x}\varphi(i)$。

这样，单次询问仍然是根号级别的复杂度。

## 2. 致敬最不卡常数的题

这题普通整除分块的常数实在太大了（天知道我 `sub3` 被卡了多少次 TLE），所以只能祭出终极硬件杀招：AVX2。

预处理倒数表：

$$
\texttt{iv}[d]=\left\lceil\frac{2^{32}}{d}\right\rceil
$$

在满足范围条件时：

$$
\left\lfloor\frac{a}{d}\right\rfloor
=
\left\lfloor\frac{a\cdot\texttt{iv}[d]}{2^{32}}\right\rfloor
$$

于是可以用乘法和移位代替整数除法。

小 $d$ 部分每次处理四个约数，利用 AVX2 并行计算商、区间倍数数量以及最终贡献。

另外注意，$\varphi(d)\le d$，且 $X_d\le\frac{N}{d}$，所以 $\varphi(d)X_d\le N$。

可以先计算 $\varphi(d)X_d$，再乘 $Y_d$，减少 SIMD 中乘法拆分的开销。

阈值方面，最终建议采用：

$$
B=\left\lfloor
4.3\sqrt{\frac{r_1+(l_1-1)+r_2+(l_2-1)}{4}}
\right\rfloor
$$

其中，$4.3$ 为微调系数。

这个系数是实测调出来的，并不是理论最优值。不同阈值的运行时间差异还挺明显。（系数的理论通过阈值在 $3.5\sim 4.5$ 区间。）

---

# 二、Tail 超几何分解

其实还有第二种思路，就是我从 ForgetMe 大佬的代码中取得的思路：**Tail 超几何分解**。

先定义欧拉函数前缀和：$\Phi(x)=\sum_{i=1}^{x}\varphi(i)$。

设 $a=l_1-1$，$b=r_1$，$c=l_2-1$，$e=r_2$。

仍然取阈值 $B$。小于等于 $B$ 的部分直接计算：

$$
S_{\text{small}}=\sum_{k=1}^{B}\varphi(k)\left(\left\lfloor\frac{b}{k}\right\rfloor-\left\lfloor\frac{a}{k}\right\rfloor\right)\left(\left\lfloor\frac{e}{k}\right\rfloor-\left\lfloor\frac{c}{k}\right\rfloor\right)
$$

接下来处理大于 $B$ 的部分。定义两个 Tail 函数：

$$
T_0(x;y,z)=\sum_{i=1}^{\lfloor x/(B+1)\rfloor}\Phi\left(\left\lfloor\frac{x}{i}\right\rfloor\right)\left(\left\lfloor\frac{y}{\lfloor x/i\rfloor}\right\rfloor-\left\lfloor\frac{z}{\lfloor x/i\rfloor}\right\rfloor\right)
$$

以及：

$$
T_1(x;y,z)=\sum_{i=1}^{\lfloor x/(B+1)\rfloor}\Phi\left(\left\lfloor\frac{x}{i}\right\rfloor\right)\left(\left\lfloor\frac{y}{\lfloor x/i\rfloor+1}\right\rfloor-\left\lfloor\frac{z}{\lfloor x/i\rfloor+1}\right\rfloor\right)
$$

那么，大于 $B$ 的贡献可以整理成：

$$
\begin{aligned}
S_{\text{large}}={}&T_0(b;e,c)-T_0(a;e,c)\\
&+T_1(e;b,a)-T_1(c;b,a)\\
&-\Phi(B)\left(\left\lfloor\frac{b}{B+1}\right\rfloor-\left\lfloor\frac{a}{B+1}\right\rfloor\right)\\
&\qquad\cdot\left(\left\lfloor\frac{e}{B+1}\right\rfloor-\left\lfloor\frac{c}{B+1}\right\rfloor\right)
\end{aligned}
$$

这就是 Tail 超几何分解的核心。

原本需要对大 $d$ 的求和进行整除分块，现在转化成两组较短的求和，规模分别与 $\frac{x}{B+1}$、$\frac{y}{B+1}$ 有关。

因此，单次询问的复杂度仍然是 $O\left(B+\frac{N}{B}\right)$。

~~（前提是开 `O3` 才快，可这儿不行。）~~

该做法同样可以使用倒数预处理和 SIMD 优化。其优点是完全不需要维护复杂的事件流，代码结构更直接。

---

**只能说：为了这点分数，老一辈子仍在手（吃）搓（使）。**

（二改）由于第一次提交因格式问题被退回，这次借助 GPT 对题解格式进行了调整。
