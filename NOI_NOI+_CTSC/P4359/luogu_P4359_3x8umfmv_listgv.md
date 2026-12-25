建议先去爆搜做一下[削弱版](https://www.luogu.com.cn/problem/P8316)。

我们发现实际的伪平滑数分布十分稀疏，因为 $a_k^k$ 一般远大于 $M$。

打个表，发现 $N=10^{18}$ 时有整整 $255901858$ 个伪平滑数，搜不动一点，于是我们充分发扬人类智慧，设一个阈值 $limit$，并只搜索阈值以上的伪平滑数。如果总数 $cnt<k$ 就缩小阈值，否则直接找到第 $k$ 大。

复杂度不会劣于 $O(k\log n)$（假设 $k$ 不是小的离谱），而且表现像是 $O(k)$。

:::info[你说你不会搜索？]
首先枚举最大的质因子以及质因子数量，然后单调不升的往后填质因子，通过预处理质数幂判断当前状态是否有高于阈值的后继，如果没有直接剪枝。
:::

:::info[你说你不会调阈值？]
初始阈值设为 $n$。下调阈值就是变为 $\min(limit-cnt,limit\times T)$，其中 $0<T<1$，不取的太离谱都能过。目前最优是 $T=0.1$（我不理解，为什么），不过为了防止被卡最好还是 $0.5$。
:::

:::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int pr[]={2,3,5,7,11,13,17,19,23,29,31,37,41,43,47,53,59,61,67,71,73,79,83,89,97,101,103,107,109,113,127};
int pw[105][31],n,k,ans[40000000],tot,limit;
int mul(int x,int y){return (__int128)x*y>n?n+1:x*y;}
void dfs(int now,int pos,int last){
	if(pos==0)ans[++tot]=now;
	else for(int i=last;i>=0&&mul(now,pw[pos][i])>limit;--i)dfs(now*pr[i],pos-1,i);
}
signed main(){
	cin>>n>>k;
	for(int i=0;i<=100;++i)for(int j=0;j<31;++j)pw[i][j]=i==0?1:mul(pw[i-1][j],pr[j]);
	limit=n;
	while(1){
		limit=min(limit-tot,(int)(limit*0.5)),tot=0;
		for(int i=1;i<=64;++i)for(int j=0;j<31&&pw[i][j]<=n;++j)if(pw[i][j]>limit)dfs(pr[j],i-1,j);
		if(tot>=k){
			nth_element(ans+1,ans+tot-k+1,ans+tot+1);
			cout<<ans[tot-k+1];
			break;
		}
	}
	return 0;
}
```
:::

速度[一骑绝尘](https://www.luogu.com.cn/record/308978063)，拳打左偏树脚踢小根堆，能在一秒内跑过 $k=10^7$。

另外，取 $limit=\cfrac{[N>10^{13}]N^{1.219}}{1.2\times10^6}$ 然后一点不调也能[通过](https://www.luogu.com.cn/record/308970200)。
