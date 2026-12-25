slope trick 好题喵，但是因为我太菜了看不懂目前的三篇题解，所以写了一点自以为比较简单的理解方法，如有错误请指正喵。

强烈建议看看[我的另一篇题解](https://www.luogu.com.cn/article/e50v4d7g)，不管您是否对 slope trick 有了解。

先使用类似的思路，我们首先列出 dp 式子。令 $f_{i,j}$ 表示考虑到第 $i$ 个数、且将第 $i$ 个数变为 $j$ 的最小代价，转移式子为 $f_{i,j}=\min_{j-k\in[A,B]}f_{i-1,k}+|a_i-j|$。将 $f_i$ 抽象为函数，不难发现 $f_i$ 总是下凸的。从 $f_{i-1}$ 转移为 $f_i$ 的过程分为两步：与 $0_{[A,B]}$ 作卷积下确界，再与 $|a_i-j|$ 相加，其中第一步可以直观地理解为所有**正**斜率拐点增加 $A$，**负**斜率拐点增加 $B$。用上篇题解的维护方法，就把这道题做完了……吗？

我们考虑到 $f_{i,j}$ 中 $j$ 存在**限制**：$j \in [1+A\times(i-1),Q]$，也就是说我们只保留转移后 $f_i$ 图像的**一段**！为了解决这一问题，我们需要做出一些调整：根据原题意，可以知道变换后的序列一定满足 $b_i \geq 1+A\times(i-1)$，于是我们**提前**将不满足的 $a_i$ 变为 $1+A\times(i-1)$ 并将累加量计入答案中。考虑经过这一步对于我们凸函数的变换有什么贡献：假设 $f_{i-1}$ 存在最小值区间为 $[l,r]$ 其中 $l \geq 1+A\times(i-2)$，那么第一步后最小值区间转移到了 $[l+A,r+B]$，再与 $|a'_i-x|$ 作和后不难发现新的最小值区间**一定**在 $1+A\times(i-1)$ 左侧！于是我们成功绕过了 $j \geq 1+A\times(i-1)$ 的限制。

如何统计答案？考虑到最终计算最小值区间可能被**右移**出限制区间，此时最小值较难计算，我们可以记录下每次取到最小值的点根据 $\operatorname{TransformCost}$ 的定义求答案。令变换后的数列为 $b_i$，对于最小值区间在当前取值区间的 $f_i$，我们贪心地钦定 $b_i$ 为最小值区间的**左端点**（可以感性理解，为后面的取值留出更多空间）；而对于最小值区间不在取值区间内的情况，显然此时 $f_i$ 在取值区间上**单调递减**，在 $b_i=Q$ 处取到最小值。

最后将上述步骤得到的解调整为符合题意的形式，**优先满足 $i$ 较大的决策**，将较小的 $b_{i-1}$ 调整至 $[b_i-B,b_i-A]$ 的区间中，构造出取到最小值时的解。

用两个堆分别维护正负斜率拐点，时间复杂度为 $\mathcal{O}(n\log n)$。

```cpp
%:include <bits/stdc++.h>
using namespace std;

using ll=long long;
const int N=5e5+5;
int n,pa,pb,a[N],jud[N];
ll mx,negat,posit,ans,sum;
priority_queue<ll> nega;
priority_queue<ll,vector<ll>,greater<ll>> posi;

int main() {S
	scanf("%d%lld%d%d",&n,&mx,&pa,&pb);
	for(int i=1,k=1;i<=n;i++,k+=pa) {
		scanf("%d",&a[i]);
		if(a[i]<k) sum+=k-a[i],a[i]=k;
	}
	nega.emplace((ll)a[1]),posi.emplace((ll)a[1]),jud[1]=a[1];
	for(int i=2;i<=n;i++) {
		negat+=pa,posit+=pb;
		nega.emplace(a[i]-negat),posi.emplace(a[i]-posit);
		ll p=nega.top()+negat,q=posi.top()+posit;
		if(p>q) {
			nega.pop(),nega.emplace(q-negat);
			posi.pop(),posi.emplace(p-posit);
		}
		jud[i]=min(nega.top()+negat,mx);
	}
	for(int i=n;i>1;i--) {
		// 调整构造出符合题意的解
		// 在函数 f[i-1] 中，显然越靠近原先 jud[i-1] 的点取值越小
		if(jud[i-1]>jud[i]-pa) jud[i-1]=jud[i]-pa;
		if(jud[i-1]<jud[i]-pb) jud[i-1]=jud[i]-pb;
	}
	for(int i=1;i<=n;i++) ans+=fabs(a[i]-jud[i]);
	printf("%lld\n",ans+sum);
	return 0;
}
```

花絮：在我写这篇题解的时候，我的 P11598 题解还没有过 qaq。
