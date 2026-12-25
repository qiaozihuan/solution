[Problem Link](https://www.luogu.com.cn/problem/P12461)

**题目大意**

> 给定 $n$ 个点 $m$ 条边的无向图，$q$ 次操作给定区间 $[l,r]$，把每个点的邻域点权 $+x$ 或者查询点权和。
>
> 数据范围：$n,m,q\le 2\times 10^5$。

**思路分析**

考虑序列分块，讨论整块散块之间的贡献。

整块对区间的贡献是平凡的，直接逐块处理该块对每个点的贡献，以及其前缀和。

同理散块对整块的贡献也很简单，散块之间的贡献暴力，但复杂度是块内的 $\sum \deg$ 级别。

由于 $\sum \deg=2m$，因此按 $\deg_u+1$ 跑带权分块即可。

注意一个度数 $>\sqrt m$ 的点要独立分块，并且如果询问左端点是一个块的左端点，那么不能把这个块当散块处理。

时间复杂度 $\mathcal O((n+m+q)\sqrt m)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
#define ull unsigned long long
using namespace std;
const int MAXN=2e5+5;
int n,m,q,d[MAXN],e[MAXN*2];
vector <int> G[MAXN];
int lp[MAXN],rp[MAXN],bl[MAXN],op[MAXN],ql[MAXN],qr[MAXN];
int lb[MAXN],rb[MAXN];
ull z[MAXN],f[MAXN],g[MAXN];
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m>>q;
	for(int i=1,u,v;i<=m;++i) cin>>u>>v,G[u].push_back(v),G[v].push_back(u);
	for(int i=1;i<=n;++i) {
		d[i+1]=d[i];
		for(int x:G[i]) e[d[i+1]++]=x;
	}
	int B=sqrt(n+2*m)*2;
	for(int i=1,j,s,k=0;i<=n;) {
		for(j=i+1,s=G[i].size()+1;j<=n&&s<B;++j) s+=G[j].size()+1;
		lp[++k]=i,rp[k]=max(i,j-2),fill(bl+lp[k],bl+rp[k]+1,k),i=rp[k]+1;
	}
	bl[n+1]=bl[n]+1,lp[bl[n+1]]=n+1;
	for(int i=1;i<=q;++i) {
		cin>>op[i]>>ql[i]>>qr[i];
		if(op[i]==1) cin>>z[i];
		lb[i]=bl[ql[i]-1]+1,rb[i]=bl[qr[i]+1]-1;
		if(lb[i]-rb[i]>1) {
			for(int j=d[ql[i]];j<d[qr[i]+1];++j) {
				op[i]==1?f[e[j]]+=z[i]:z[i]+=f[e[j]];
			}
		} else {
			for(int j=d[ql[i]];j<d[lp[lb[i]]];++j) {
				op[i]==1?f[e[j]]+=z[i]:z[i]+=f[e[j]];
			}
			for(int j=d[rp[rb[i]]+1];j<d[qr[i]+1];++j) {
				op[i]==1?f[e[j]]+=z[i]:z[i]+=f[e[j]];
			}
		}
	}
	for(int o=1;o<=bl[n];++o) {
		memset(f,0,sizeof(f)),memset(g,0,sizeof(g));
		for(int i=d[lp[o]];i<d[rp[o]+1];++i) ++g[e[i]];
		for(int i=1;i<=n;++i) for(int j=d[i];j<d[i+1];++j) f[i]+=g[e[j]];
		for(int i=1;i<=n;++i) f[i]+=f[i-1];
		ull tg=0,su=0;
		for(int i=1;i<=q;++i) {
			if(op[i]==1) {
				if(lb[i]<=o&&o<=rb[i]) tg+=z[i];
				if(lb[i]-rb[i]>1) su+=(f[qr[i]]-f[ql[i]-1])*z[i];
				else su+=(f[qr[i]]-f[rp[rb[i]]]+f[lp[lb[i]]-1]-f[ql[i]-1])*z[i];
			} else {
				z[i]+=(f[qr[i]]-f[ql[i]-1])*tg;
				if(lb[i]<=o&&o<=rb[i]) z[i]+=su;
			}
		}
	}
	for(int i=1;i<=q;++i) if(op[i]==2) cout<<z[i]<<"\n";
	return 0;
}
```
