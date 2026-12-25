# Solution

简化题意：

> 设有 $N$ 个物品，第 $i$ 个物品的重量为 $a_i$。
>
> 对于整数 $w$，考虑非空子集 $S \subseteq \{1,2,\dots,N\}$。称 $S$ 是**唯一可装箱的**，当且仅当满足以下条件的分组方**恰好只有一种**：
>
> - **覆盖性**：$S$ 中的每个物品恰好属于一个容器；
> - **容量限制**：每个容器内物品的重量之和**不超过** $w$；
> - **不可合并性**：任意两个不同容器的重量之和**大于** $w$。
>
> 对于每个 $w=1,2,\dots,W$，求**唯一可装箱的**子集 $S$ 的个数，输出答案对 $998244353$ 取模。

考虑对于一个子集 $S$ 和 $w$，如何判定子集 $S$ 是**唯一可装箱的**。

设 $b_{1,\dots,|S|}$ 表示子集 $S$ 对应的物品从小到大排序后的结果。

会发现 $b_1$ 与所有 $b_i\le w-b_1$ 都需要放在一个箱子里。

- 若 $b_i$ 与 $b_1$ 分成两个箱子放，不满足**不可合并性**的条件
- 若无法将所有的 $b_i\le w-b_1$ 与 $b_1$ 放在同一个箱子里，那么必须要将它们分成两个箱子放，但可能会有多种分的方式，不满足**恰好只有一种分组方式**。

因此，子集 $S$ 是**唯一可装箱的**的充要条件是：

1. $b_{|S|}\le w$
2. 设所有质量 $b_i\le w-b_1$ 的和为 $tot$，那么 $tot+b_1\le w$。

可以按重量从大到小进行 DP，设 $f_{i,j}$ 表示 $i \sim n$ 的物品和为 $j$ 的方案数。

这是一个非常显然的背包 DP，可以直接求。

假设 $i$ 为最小重量的物品，对于一个 $w$，设 $num$ 为满足 $w-a_i<b_j\le w$ 的个数，显然这部分可以任意选，方案数为 $2^{num}$。那么以 $i$ 为最小值的方案数为 $2^{num} \times \sum\limits_{j=0}^{w-a_i} f_{i+1,j} $。

$\sum\limits_{j=0}^{w-a_i} f_{i+1,j}$ 可以利用前缀和优化。

求 $num$ 可以预处理 $R_x$ 表示 $a_i=x$ 的最大的 $i$，有 $num=\max(i+1,R_w)-\max(i+1,R_{w-a_i})$。

复杂度 $\mathcal{O}(NW)$。

# Code

```cpp line-numbers
#include<bits/stdc++.h>
#define IOS cin.tie(0),cout.tie(0),ios::sync_with_stdio(0)
#define ll long long
using namespace std;
const int N=5e3+20;
const ll mod=998244353;
namespace H_H{
	int n,w,a[N],f[N],g[N],qw[N],R[N];
	int main(){
		cin>>n>>w;
		qw[0]=1;
		for(int i=1;i<=n;i++) qw[i]=qw[i-1]*2%mod;		
		for(int i=1;i<=n;i++) cin>>a[i];
		sort(a+1,a+1+n);
		f[0]=1;
		int id=0;
		for(int i=0;i<=w;i++){
			while(id<=n && a[id]<=i) id++;
			R[i]=id;
		}
		for(int i=n;i;i--){
			int up1=i+1,up2=i+1,tp=0;
			for(int t=a[i];t<=w;t++){
				int j=max(i+1,R[t])-max(i+1,R[t-a[i]]);
				tp+=f[t-a[i]];
				if(tp>=mod) tp-=mod;
				g[t]+=1ll*tp*qw[j]%mod;
				if(g[t]>=mod) g[t]-=mod;
			}
			for(int t=w;t>=a[i];t--){
				f[t]+=f[t-a[i]];
				if(f[t]>=mod) f[t]-=mod;
			}
		}
		for(int i=1;i<=w;i++) cout<<g[i]<<" ";
		cout<<"\n";
		return 0;
	}
}
int main(){
	IOS;H_H::main();
	return 0;
}
```
