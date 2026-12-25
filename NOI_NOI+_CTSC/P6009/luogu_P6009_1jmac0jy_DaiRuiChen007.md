# P6009 题解



**题目大意**

> 给数组 $a_1\sim a_n$，值域 $[1,k]$，$q$ 次询问区间上升子序列数。
>
> 数据范围：$n\le 5\times 10^5,k\le 20,q\le 2\times 10^5$。

**思路分析**

考虑 CDQ 分治，对于当前区间 $[l,mid],[mid+1,r]$，分别计算：

- 每个 $[i,mid]$ 中以 $j$ 结尾的 LIS 个数 $L_{i,j}$ 。
- 每个 $[mid+1,i]$ 中以 $j$ 开头的 LIS 个数 $R_{i,j}$。

具体实现时枚举 $i$，动态维护开头为 $j$ 结尾为 $k$ 的 LIS 个数。

对于一个跨越 $mid$ 的询问直接枚举左侧结尾与右侧开头，拼接前后缀回答，特判左右为空的情况。

时间复杂度 $\mathcal O(nk^2\log n+qk^2)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
using namespace std;
const int MAXN=5e4+5,MAXQ=2e5+5,MOD=1e9+7;
struct Query { int l,r,id; };
int m,a[MAXN],f[25][25],L[MAXN][25],R[MAXN][25],ans[MAXQ];
inline void add(int &x,int y) { x=(x+y>=MOD)?x+y-MOD:x+y; }
inline void solve(int l,int r,const vector<Query>&Q) {
	if(Q.empty()) return ;
	if(l==r) { for(auto q:Q) ans[q.id]=2; return ; }
	int mid=(l+r)>>1;
	memset(f,0,sizeof(f));
	for(int i=mid;i>=l;--i) {
		for(int j=a[i];j<=m;++j) for(int k=j;k<=m;++k) add(f[a[i]][k],f[j][k]);
		memset(L[i],0,sizeof(L[i])),add(f[a[i]][a[i]],1);
		for(int j=1;j<=m;++j) for(int k=j;k<=m;++k) add(L[i][k],f[j][k]);
	}
	memset(f,0,sizeof(f));
	for(int i=mid+1;i<=r;++i) {
		for(int j=1;j<=a[i];++j) for(int k=a[i];k>=j;--k) add(f[j][a[i]],f[j][k]);
		memset(R[i],0,sizeof(R[i])),add(f[a[i]][a[i]],1);
		for(int j=1;j<=m;++j) for(int k=j;k<=m;++k) add(R[i][j],f[j][k]);
	}
	vector <Query> LQ,RQ;
	for(auto q:Q) {
		if(q.r<=mid) { LQ.push_back(q); continue; }
		if(mid<q.l)  { RQ.push_back(q); continue; }
		ans[q.id]=1;
		for(int j=1;j<=m;++j) add(ans[q.id],L[q.l][j]),add(ans[q.id],R[q.r][j]);
		for(int j=1;j<=m;++j) for(int k=j;k<=m;++k) add(ans[q.id],1ll*L[q.l][j]*R[q.r][k]%MOD);
	}
	solve(l,mid,LQ),solve(mid+1,r,RQ);
}
signed main() {
	int n,q;
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;++i) scanf("%d",&a[i]);
	scanf("%d",&q);
	vector <Query> Q;
	for(int i=1,l,r;i<=q;++i) scanf("%d%d",&l,&r),Q.push_back({l,r,i});
	solve(1,n,Q);
	for(int i=1;i<=q;++i) printf("%d\n",ans[i]);
	return 0;
}
```
