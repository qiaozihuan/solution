浅浅学了一点 slope trick 来水一篇题解。

首先我们有朴素的 dp：令 $f_{i,j}$ 表示前 $i$ 个柱子、第 $i$ 根柱子被改成高度 $j$ 的最小修改次数，有递推式：$f_{i,j}=\min_{|j-k|\leq H}\{f_{i-1,k}\}+|s_i-j|$，所求即为 $f_n$ 的**最小值**。

我们尝试把 dp 状态抽象成函数 $f_i(x)$（即 $f_{i,j}=f_i(j)$），不难发现 $f_i(x)$ **总是下凸的**。考虑归纳证明：我们考虑把 $f_{i-1}(x) \rightarrow f_i(x)$ 的过程抽象成两步：取 $\min$，与 $|a_i-x|$ 相加。取 $\min$ 一步可视为 $f_{i-1}(x)$ 与 $g(x)=0,x\in[-h,h]$ 作卷积下确界，不影响凸性；$|s_i-x|$ 也是凸的，因此两个凸函数相加得到的 $f_i(x)$ 也是凸的。

我们如何维护这个凸函数？考虑维护凸函数的**拐点集合** $\{p_i\}$，并**钦定**相邻两段之间的斜率之差为 $1$（也就是说 $y=|x-1|$ 的拐点集合应表示成 $\{1,1\}$），观察两步对凸函数的影响：

1. 取 $\min$，相当于让所有负斜率的拐点减去 $H$、让所有正斜率的拐点加上 $H$。

2. 加上函数 $|s_i-x|$，相当于在拐点集中加入负斜率拐点 $s_i$、正斜率拐点 $s_i$。

正负斜率泾渭分明，启发我们将正负斜率分开来维护。对于负斜率，我们可以用一个**大根**堆维护；对于正斜率则使用**小根**堆，此时两堆堆顶构成区间取到 $f_i$ 的最小值。加减 $H$ 的操作可以用**懒标记**的思想快速维护，插入拐点也是容易的。

但是在插入新拐点后两个堆顶可能不满足大小关系，也就是发生了如下情况：

![](https://cdn.luogu.com.cn/upload/image_hosting/r7psew0h.png)

（图片仅为示例，红线表示取 $\min$ 后的 $f_{i-1}$，蓝线表示 $f_i$）

此时原先红线的**正斜率**点 $3$ 在蓝线中变成了**负斜率**点，不难发现这种情况发生在原先（红线）的最小值区间 $[1,3]$ 和另一个形如 $|y-k|$ 函数合并后变成了另一段 $[3,5]$，此时原先的正斜率点 $3$ 和新加入的负斜率点 $5$ 进行了交换。于是我们只需**交换两个堆顶**即可。

成功维护凸包后，如何计算答案？不难发现答案即为当前维护凸包的**最小值**，而最小值的变化仅会在**第二步**中产生，如上图中最小值区间对应线段从 $(1,0) \rightarrow (3,0)$ 变成了 $(3,2) \rightarrow (5,2)$，也就是交换堆顶 $p,q$ 时原先（红线中）单调区间 $[p,q]$ 变成了新的最小值区间，直观的理解为最小值区间**抬高**了 $|p-q|$。

所以答案也是方便计算的。总体时间复杂度 $\mathcal{O}(n \log n)$。

```cpp
%:include <bits/stdc++.h>
using namespace std;

using ll=long long;
const int N=2e5+5;
int n,h,a[N]; ll ans,tag;
priority_queue<ll> nega;
priority_queue<ll,vector<ll>,greater<ll>> posi;

int main() {
	scanf("%d%d",&n,&h);
	for(int i=1;i<=n;i++) {
		scanf("%d",&a[i]); // f[i][j]=min{f[i-1][k]}+|a[i]-j|
		tag+=h,nega.emplace(a[i]+tag),posi.emplace(a[i]-tag);
		ll p=nega.top()-tag,q=posi.top()+tag;
		if(p>q) {
			nega.pop(),posi.pop(),ans+=p-q;
			nega.emplace(q+tag),posi.emplace(p-tag);
		}
	}
	printf("%lld\n",ans);
	return 0;
}
```
