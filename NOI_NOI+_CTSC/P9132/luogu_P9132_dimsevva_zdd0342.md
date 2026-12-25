## Watching Cowflix P

代码简单做法。

首先考虑固定 $K$ 时的做法。

设计 dp，$f_{u,0},f_{u,1}$ 分别表示以 $u$ 为根，是否选 $u$ 的最小代价。

把每一个连通块 $K$ 的代价在连通块最上端计算。

有转移：
$$
f_{u,0}=\sum_{v}\min(f_{v,0},f_{v,1})\\
f_{u,1}=(K+1)+\sum_{v}\min(f_{v,0},f_{v,1}-K)
$$
同时要求如果 $u$ 是关键点，则 $f_{u,0}=+\infty$。

第二个转移：因为之前的 $K$ 在 $v$ 处计算，所以如果 $u,v$ 是连通块的话，就要去掉 $v$ 的 $K$，转到 $u$ 上。

发现联通块个数肯定是 $\frac{n}{K}$ 级别，因为关键点距离 $\le k$ 都可以缩起来，并且个数肯定越来越小。

如果 $K\ge \sqrt{n}$，则 $K$ 和 $K+1$ 的答案不超过 $\sqrt{n}$，并且越来越小。

因为如果订阅保持不变，则答案最多增加连通块个数。

所以在 $K\ge \sqrt{n}$ 时可以二分答案差的边界。$K<\sqrt{n}$ 时暴力计算。

此时复杂度 $O(n\sqrt{n}+n\sqrt{n}\log n)$，但是远远跑不满。

如果把 dfs 改成 dfs 倒序转移，可以通过。

```cpp
#include<bits/stdc++.h>
#define Pair pair<int,int>
using namespace std;
const int MAXN=2e5+5,inf=1e9;
int n,guan[MAXN],head[MAXN],tot;
struct node{int nxt,to;}e[MAXN<<1];
inline void add(int u,int v){e[++tot]=node{head[u],v};head[u]=tot;}
int fa[MAXN],dfn[MAXN],dfncnt,rid[MAXN];
void dfs(int u,int fa1){
	fa[u]=fa1,dfn[u]=++dfncnt;rid[dfncnt]=u;
	for(int i=head[u];i;i=e[i].nxt){
		int v=e[i].to;if(v==fa1)continue;
		dfs(v,u);
	}
}
int ans[MAXN],f[2][MAXN];
inline int F(int k){
	if(ans[k])return ans[k];
	for(int i=1;i<=n;i++)f[0][i]=f[1][i]=0;
	for(int p=n,i=rid[p];p>=1;i=rid[--p]){
		f[1][i]+=(1+k);
		if(guan[i])f[0][i]=inf;
		if(fa[i]){
			f[0][fa[i]]+=min(f[0][i],f[1][i]);
			f[1][fa[i]]+=min(f[0][i],f[1][i]-k);
		}
	}
	return ans[k]=min(f[0][1],f[1][1]);
}
signed main(){
    cin.tie(0);
    cout.tie(0);
    ios::sync_with_stdio(false);
	cin>>n;
	for(int i=1;i<=n;i++){
		char x;cin>>x;
		guan[i]=(x-'0');
	}
	for(int i=1,u,v;i<n;i++){
		cin>>u>>v;add(u,v),add(v,u);
	}
	dfs(1,0);
	int sq=sqrt(n);
	for(int i=1;i<sq;i++)F(i);
	int d=F(sq)-F(sq-1);
	while(sq<=n){
		int l=sq+1,r=n,res=sq;
		while(l<=r){
			int mid=l+r>>1;
			if(F(mid)-F(mid-1)==d)res=mid,l=mid+1;
			else r=mid-1;
		}
		for(int i=sq;i<=res;i++)ans[i]=ans[i-1]+d;
		sq=res+1;d=F(sq)-F(sq-1);
	}
	for(int i=1;i<=n;i++)cout<<ans[i]<<"\n";
}
```
