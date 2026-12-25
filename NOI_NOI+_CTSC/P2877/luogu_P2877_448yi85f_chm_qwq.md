# P2877 [USACO07JAN] Cow School G

题目传送门：[洛谷](https://www.luogu.com.cn/problem/P2877)

## 题目大意

一共 $n$ 场考试，每场考试满分为 $p_i$，得分为 $t_i$，最终成绩为 $\large \frac {\sum t_i} {\sum p_i} $。

问对于哪些 $D \in [1,n)$，删去 $\large \frac {t_i} {p_i} $ 最小的 $D$ 场考试，得到的**不是**删去 $D$ 场考试可以得到的最优最终成绩。

## 思路

虽然这显然是一个分数规划的模型，但似乎用不到分数规划的知识。

要删去 $\large \frac {t_i} {p_i} $ 最小的 $D$ 场考试，那么先按照 $\large \frac {t_i} {p_i} $ 从大到小给考试排序。

排序后，删除最小的 $D$ 场就是选择最大的 $n-D$ 场，则这种方式得出的最终成绩为 $\large \frac {\sum_{i\in [1,D]} t_i} {\sum_{i\in [1,D]} p_i}$。

若其并非最优成绩，说明一定存在 $i\in[1,D],j\in (D,n]$ 不选择 $i$ 而选择 $j$ 得出的最终成绩比当前小，即：

$$$\exist i\in [1,D],j \in (D,n],\large \frac {\sum_{k\in [1,D]} t_k - t_i + t_j} {\sum_{k\in [1,D]} p_k- p_i + p_j} > \large \frac {\sum_{k\in [1,D]} t_k} {\sum_{k\in [1,D]} p_k}$$$

记录前缀和 $st_i = \sum_{k\in [1,i]} t_k,sp_i = \sum_{k\in [1,i]} p_k$，则该式子化为：

$$$\exist i\in [1,D],j \in (D,n],\large \frac {st_D - t_i + t_j} {sp_D- p_i + p_j} > \large \frac {st_D} {sp_D}$$$

显然，分母均为正数，交叉相乘：

$$$\exist i\in [1,D],j \in (D,n], sp_D(st_D - t_i + t_j) > st_D(sp_D- p_i + p_j)$$$

消去相同项 $st_Dsp_D$，分离变量：

$$$\exist i\in [1,D],j \in (D,n], sp_Dt_j-st_Dp_j > sp_Dt_i-st_Dp_i$$$

根据不等号的传递性易得，该式子等价于：

$$$\max_{j\in(D,n)} sp_Dt_j-st_Dp_j > \min_{i\in[1,n]} sp_Dt_i-st_Dp_i$$$

那么记：

$$$ f_D = \min_{i\in[1,n]} sp_Dt_i-st_Dp_i\\g_D =\max_{j\in(D,n)} sp_Dt_j-st_Dp_j$$$

求得 $f_D$ 和 $g_D$ 后直接比较就可以得出答案了。

那么，问题转化为快速求 $f_D$ 和 $g_D$，这是个类似DP的转移式，考虑使用常见的DP优化方法。

下面以 $f$ 为例，$g$ 同理可得。

### 斜率优化

$$$ f_i = \min_{j\in[1,n]} sp_it_j-st_ip_j$$$

注意到，转移中含有关于 $i,j$ 的乘积项，于是考虑改写为斜率优化的式子，那么对于每个决策点有：


$$$ f_i =  sp_it_j-st_ip_j = sp_i(t_j-\frac {st_i} {sp_i}p_j)$$$

则：

$$$\left\{\begin{matrix}
 K = &\large \frac {st_i} {sp_i}\\
 X = &p_j\\
 B = &f_i \\
 Y = &t_j
\end{matrix}\right.$$$

要最小化 $B$，显然答案在下凸壳上，维护即可。可以证明，$K$ 是单调给出的，但是 $X$ 不是单调给出的，因此需要用平衡树维护动态凸包或者用CDQ分治，比较麻烦。

> 证明 $K$ 在排序后是单调减小的：
> 
> 由排序可得：$\large \frac {t_1} {p_1} > \frac {t_2} {p_2} \Rightarrow \small t_1p_2 >p_1t_2$
>
> 则：$\large \frac {t_1} {p_1} / \frac {t_1+t_2} {p_1+p_2} = \frac {t_1p_1+t_1p_2} {t_1p_1+t_2p_1} \small > 1$
>
> 因此有：$\large \frac {t_1} {p_1} \small > \large \frac {t_1+t_2} {p_1+p_2}$
>
> 使用数学归纳法，可知 $K=\frac {st_i} {sp_i}$ 是单调递减的。

### 分治优化

斜率不好做，那么考虑决策单调性，记录代价函数：

$$$w(j,i) = sp_it_j-st_ip_j,j\le i$$$

考虑证明其二阶混合差分非正（即四边形不等式的充要条件）

$$$\begin{matrix}
\Delta_i \Delta_j w 
\\=& w(j,i)+w(j-1,i-1) - [w(j-1,i)+w(j,i-1)]

\\ =& [sp_it_j-st_ip_j+sp_{i-1}t_{j-1}-st_{i-1}p_{j-1}]-[sp_it_{j-1}-st_ip_{j-1}+sp_{i-1}t_j-st_{i-1}p_j]

\\ =& [sp_it_j-st_ip_j+(sp_i-p_i)t_{j-1}-(st_i-t_i)p_{j-1}]-[sp_it_{j-1}-st_ip_{j-1}+(sp_i-p_i)t_j-(st_i-t_i)p_j]

\\ =& [sp_i(t_j+t_{j-1})-(st_ip_j+p_{j-1})+t_ip_{j-1}-t_{j-1}p_i]-[sp_i(t_j+t_{j-1})-st_i(p_j+p_{j-1})+t_ip_j-t_jp_i]

\\ =& t_ip_{j-1}-t_{j-1}p_i-t_ip_j+t_jp_i

\\ =& t_i(p_{j-1}-p_j)-p_i(t_{j-1}-t_j)
\end{matrix}
$$$

由排序可以得到：

$$$\frac {t_i} {p_i} \small < \frac {t_j} {p_j} \small < \frac {t_{j-1}} {p_{j-1}} \small$$$

因此可得 $t_jp_{j-1} < p_jt_{j-1}$，则当 $t_{j-1}-t_j >0,p_{j-1}-p_j>0$：

$$$\frac {t_j} {p_j} / \frac {t_{j-1}-t_j} {p_{j-1}-p_j} = \frac {-t_jp_j+t_jp_{j-1}} {-t_jp_j+p_jt_{j-1}} < 1$$$

$$$\frac {t_i} {p_i} < \frac {t_j} {p_j} < \frac {t_{j-1}-t_j} {p_{j-1}-p_j} $$$


$$$ {t_i}({p_{j-1}-p_j})  < {p_i}({t_{j-1}-t_j})  $$$

当 $t_{j-1}-t_j <0,p_{j-1}-p_j<0$，同理依然有：

$$$ {t_i}({p_{j-1}-p_j}) - {p_i}({t_{j-1}-t_j}) < 0$$$

那么得证：$\Delta_i \Delta_j w < 0$ 满足四边形不等式，根据定理，$f_{i} = \min_{j\in[1,i]} w(j,i)$ 具有决策单调性，且转移中不含有 $f$ 可以使用分治优化。

具体的，分治子结构为 $(l,r,kl,kr)$ 表示求解 $[l,r]$ 内的 $f$ 且确定了最优决策点落在区间 $[kl,kr]$ 内。

对于每一层，暴力找到中点 $mid = \frac {l+r} 2$ 的最优决策点，则由决策单调性：

$$$\forall i \in [l,mid ),\operatorname{opt}(i)\le \operatorname{opt}(mid)\\\forall i \in (mid,n],\operatorname{opt}(mid)\le \operatorname{opt}(i)$$$

其中 $\operatorname{opt}(i)$ 表示 $f_i$ 的最优决策点。

这样就变为了两个规模减半的子问题，递归求解即可，复杂度 $O(n\log n)$。

当然，得出了决策单调性，也可以二分队列优化，不过性质和分治优化用的是一样的。

## Code

只给出较为简单的分治法的代码。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 5e4+5;

#define ll long long
int n;
struct qwq {
	ll t,p;
}d[N];
bool cmp (qwq a,qwq b) {
	return 1ll*a.t*b.p>1ll*b.t*a.p;//除法改乘法防止精度误差
}
ll st[N],sp[N];
ll mn[N],mx[N];
vector<int> ans;
ll w (int j,int i) {
	return sp[i]*d[j].t-st[i]*d[j].p;
}
void DPmn (int l,int r,int kl,int kr) {
	int mid = l + r >> 1,k = kl;
	mn[mid] = 1e16;
	for (int i = kl;i <= min(kr,mid);i++) 
		if (w(i,mid) <= w(k,mid)) 
			k = i;
	mn[mid] = w(k,mid);
	if (l < mid) DPmn(l,mid-1,kl,k);
	if (r > mid) DPmn(mid+1,r,k,kr);
}
void DPmx (int l,int r,int kl,int kr) {
	int mid = l + r >> 1,k = kr;
	mx[mid] = -1e16;
	for (int i = kr;i >= max(kl,mid+1);i--) // 注意 j 是左开右闭区间
		if (w(i,mid) >= w(k,mid)) 
			k = i;
	mx[mid] = w(k,mid);
	if (l < mid) DPmx(l,mid-1,kl,k);
	if (r > mid) DPmx(mid+1,r,k,kr);
}

int main () {
	scanf("%d",&n);
	for (int i = 1;i <= n;i++) 
		scanf("%lld%lld",&d[i].t,&d[i].p);
	sort(d+1,d+n+1,cmp);
	for (int i = 1;i <= n;i++) 
		st[i] = st[i-1]+d[i].t,sp[i] = sp[i-1]+d[i].p;
	DPmn(1,n-1,1,n);
	DPmx(1,n-1,1,n);
	mx[n] = -1e9-7;
	for (int i = 1;i < n;i++) {
		//printf("%lld %lld\n",mn[i],mx[i]);
		if (mx[i] > mn[i]) ans.push_back(n-i);
	}
		
	printf("%d\n",ans.size());
	sort(ans.begin(),ans.end());
	for (int p : ans) printf("%d\n",p);
}

```
## End
