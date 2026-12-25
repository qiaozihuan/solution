**该题解不是做法讲解**。

补充了了对时间复杂度上界 $O(A^{1/3})$ 的证明，优于目前的 $O(A^{3/8})$。

做法不再复述，以下记 $A,B$ 为题目中的 $a,b$，且有 $A>B$。记 $D$ 表示当前枚举到的最优答案。

---

这里使用下面的局部乘积逼近引理。

> 令 $H=\lceil N^{1/3}\rceil$。对于任意整数
> $$
> 1\le d\le\sqrt N,
> $$
> 存在正整数 $s,t$，使得
> $$
> |s-d|+|st-N|\le C H,
> $$
> 其中 $C$ 是绝对常数，可取 $8$。

- **$B\le\sqrt A$**：引理直接说明最优答案为 $O(H)$。向两边扫描 $B'$，要么更早结束，要么在 $O(H)$ 次扫描内找到这个量级的解，然后结束。
- **$B>\sqrt A$**：令 $K=\lfloor A/B\rfloor\le\sqrt A$，对 $K$ 使用引理。
  - 若 $K=O(H)$，初始候选倍数区间长度本来就是 $O(H)$。
  - 否则，在距 $K$ 为 $O(H)$ 的位置存在一个倍数，使答案收紧到
    $$
    D=O\!\left(\frac{BH}{K}\right).
    $$
    代入倍数剪枝区间，其长度变为
    $$
    O\!\left(\frac{AD}{B^2}\right)=O(H).
    $$

所以两个分支的最坏枚举次数均为 $O(A^{1/3})$，得证。

## 附引理证明
若 $d\le8H$，直接取 $s=d$，将 $N$ 四舍五入到 $d$ 的倍数即可。

否则令
$$
Q=\left\lfloor\frac dH\right\rfloor,\qquad
\alpha=\frac N{d^2}.
$$
由 Dirichlet 有理逼近，可以找到互质正整数 $p,q$，满足
$$
1\le q\le Q,\qquad
\left|\alpha-\frac pq\right|
\le\frac1{q(Q+1)}.
$$

考虑整数直线
$$
ps+qt=m,\qquad
m=\left\lceil2\sqrt{Npq}\right\rceil.
$$

这条直线与双曲线 $st=N$ 相交。由于
$$
pq\le H+1,\qquad
m^2-4Npq=O(H^2),
$$
交点的 $s$ 坐标距离 $d$ 为 $O(H)$。

直线上的整数点，其 $s$ 坐标构成公差为 $q$ 的等差数列。取距离交点最近的整数点，乘积误差也为 $O(H)$，得到引理。取 $m$ 向上取整，正是为了保证存在实交点。
