## Solution
我们需要处理的限制有两个：一是“特别-普通”直达小径（以下简称 **S-N 边**）的数量恰为 $w$；二是权值尽可能小。

朴素的最小生成树即可满足第二个限制，然而如何使更多 S-N 边被添加到最小生成树中呢？\
我们可以统一调整所有 S-N 边的权值，这样做最小生成树就会增添或缩减 S-N 边的数量，具体取决于调整权值的正负。

考虑二分这个加在 S-N 边上的调整权值。二分复杂度是 $\mathcal O(V)$（$V$ 为原始最大权值），单次 check 使用 Kruskal，若已经按边权排好序，则其自身时间复杂度是 $\mathcal O(m\alpha(n))$ 的。关键在于每次都要重新排序会超时，需要优化。

由 [[CSP-S 2025] 道路修复](https://www.luogu.com.cn/problem/P14362)~~（时间线错乱？）~~&#8203;启发，可以把排序放到预处理。\
发现只有 S-N 边是在不断变化的，而且不管怎么变它们的相对顺序都是固定的。于是把所有 S-N 边拿出来单独排序，再把剩下的排好。每次 Kruskal 前，利用归并排序将这两部分合到一起，这样单次时间复杂度就被优化到 $\mathcal O(m)$ 了。

注意题目中没有说明图一定连通，所以要判连通性。

时间复杂度 $\mathcal O(m\log m+m\alpha(n)\log V))$。
## Code
:::success[[AC](https://www.luogu.com.cn/record/296708976) Code]{open}
```cpp
#include <cstdio>
#include <cstdlib>
#include <algorithm>
#define re register
typedef long long LL;
inline int read() {
	re int x=0; re char c; while((c=getchar())<'0');
	do x=(x<<1)+(x<<3)+(c^48); while((c=getchar())>'-');
	return x;
} 
const int N=2e5+5,M=5e5+5;
struct Edge {
	int u,v,w;
	bool operator < (const Edge& other) const {
		return w<other.w;
	}
}SN[M],e[M];
// SN 存 S-N 边，e 存其他的
int n,m,k,w,tot1,tot2,f[N];
bool key[N];
inline int find(int x) {
	int son=x;
	while(x!=f[x]) x=f[x];
	while(son!=x) {
		int tmp=f[son];
		f[son]=x,son=tmp;
	}
	return x;
}
inline LL check(int adjust) {
	int used=0,cnt=0; LL res=0;
	for(re int i=1;i<=n;++i) f[i]=i;
	for(re int i=0,j=0;used<n-1 && (i!=tot1 ||j!=tot2);) {
		bool takeSN;
		takeSN=j==tot2 || i!=tot1 && SN[i].w+adjust<=e[j].w;
		Edge E=takeSN?SN[i++]:e[j++];
		int fx=find(E.u),fy=find(E.v);
		if(fx!=fy) {
			f[fx]=fy,++used,res+=E.w;
			if(takeSN) ++cnt,res+=adjust;
			/***
			这里 res 要加上调整权值，
			因为最后算实际答案时只会减掉 w 个调整权值，
			如果这里不加可能会导致最后把大于 w 条 S-N 边的情况误当做合法权值，
			这里加上之后，后面未减掉 w 的多余 S-N 边加上调整权值之后必然和一条剩余的最小的其他边权值相等，可以被替换。
			***/
		}
	}
	if(used!=n-1) puts("-1"),exit(0);
	// 检查连通性
	return cnt<w?-1:res;
}
int main()
{
	scanf("%d%d%d%d",&n,&m,&k,&w);
	while(k--) key[read()]=true;
	for(re int i=0;i!=m;++i) {
		int a=read(),b=read();
		if(key[a]!=key[b]) SN[tot1++]={a,b,read()};
		else e[tot2++]={a,b,read()};
	}
	std::sort(SN,SN+tot1),std::sort(e,e+tot2);
	check(0); // 检查连通性
	int l=-100001,r=100001; LL ans=3e10;
	// l, r 至少要覆盖权值值域
	while(l<=r) {
		int mid=l+r>>1; LL v=check(mid);
		if(~v) l=mid+1,ans=v-w*1ll*mid;
		/***
		只有最后一个合法 check 才满足多余 S-N 边可以和剩余的最小的其他边替换，
		否则调整权值再大一点不合法了；再小一点可能出现剩余其他边中没有的权值，
		因此只记录分界点的答案。
		***/
		else r=mid-1;
	}
	if(ans==3e10) puts("-1");
	else printf("%lld",ans);
	return 0;
}
```
:::
