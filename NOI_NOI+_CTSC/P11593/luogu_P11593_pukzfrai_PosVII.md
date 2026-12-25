## 前言

分享一个简单线性做法。

## 题解

考虑我们捡金币的下标序列 $a_1,a_2,...,a_k$，它合法当且仅当对于每一对下标 $a_{i-1},a_{i}$，它们之间存在一条包含端点的路径使得路径上的所有值不小于 $i-1$。

进一步地，我们可以把条件加强为对于每一对下标 $a_{i},a_{k}$，它们之间存在一条包含端点的路径使得路径上的所有值不小于 $i$。

关于 $a_k$ 还要走到边缘，我们考虑到如果存在 $a_k$ 到边缘的路径的话，那么我们可以将 $a_k$ 取在出边缘前的最后一个点，所以说我们只需要钦定 $a_k$ 就在边界上也可以包含所有答案。

根据上面的结论，不难想到建出 kruskal 重构树，那么对于一个在边界上的点 $x$，其它的点 $y$ 到它的路径最小值最大为与它在重构树上的 LCA 的值。我们只需要按上述的策略找出最大的 $k$ 即可。

注意到重构树的性质是从上到下的值越来越大，那么我们可以在遍历重构树的时候直接贪心地维护 $k$ 值就好了。

最后排序的时候直接用桶排序就好了，如果 $a_i$ 很大只需要对 $nm$ 取 min 就好了。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define endl '\n'
typedef long long LL;
const int MAXN=2e6+5,INF=1e6;
int fa[MAXN];
void init(int n) {for(int i=1;i<=n;++i) fa[i]=i;} 
int fin(int x) {return fa[x]==x?x:fa[x]=fin(fa[x]);}
bool vis[MAXN],use[MAXN];
int n,m,k,a[MAXN],ch[MAXN][2],siz[MAXN];
vector<int> idx[MAXN];
int ans;
void dfs(int u) {
	if(~ch[u][0]) {
		dfs(ch[u][0]),dfs(ch[u][1]);
		siz[u]=siz[ch[u][0]]+siz[ch[u][1]];
	}
	else siz[u]=1;
}
int now;
void add(int x,int y) {
	if(x>now) {
		if(now+y<=x) now+=y;
		else now=x;
	}
}
void bfs(int u) {
	int rec=now;
	if(use[u]) {
		add(a[u],1);
		ans=max(ans,now);
		now=rec;
		return;
	}
	if(~ch[u][0]) {
		add(a[u],siz[ch[u][1]]);
		bfs(ch[u][0]);
		now=rec;
		add(a[u],siz[ch[u][0]]);
		bfs(ch[u][1]);
		now=rec;
	}
}
signed main() {
	#ifndef ONLINE_JUDGE
	freopen("treasure.in","r",stdin);
	freopen("treasure.out","w",stdout);
	#endif
	ios::sync_with_stdio(0),cin.tie(0);
	cin>>n>>m;k=n*m,init(2*k);
	memset(ch,-1,sizeof(ch));
	for(int i=0;i<n*m;++i) cin>>a[i],idx[a[i]].emplace_back(i);
	for(int i=0;i<m;++i) use[i]=use[(n-1)*m+i]=1;
	for(int i=0;i<n;++i) use[i*m]=use[(i+1)*m-1]=1;
	for(int i=INF;i>=1;--i) {
		for(auto j:idx[i]) {
			vis[j]=1;
			if(j%m>0) {
				if(vis[j-1]&&fin(j-1)!=fin(j)) {
					int x=fin(j-1),y=fin(j);
					// cerr<<j-1<<' '<<j<<' '<<x<<' '<<y<<' '<<k<<endl;
					fa[x]=fa[y]=k,ch[k][0]=x,ch[k][1]=y,a[k++]=i;
				}
			} 
			if(j%m<m-1) {
				if(vis[j+1]&&fin(j+1)!=fin(j)) {
					int x=fin(j+1),y=fin(j);
					// cerr<<j+1<<' '<<j<<' '<<x<<' '<<y<<' '<<k<<endl;
					fa[x]=fa[y]=k,ch[k][0]=x,ch[k][1]=y,a[k++]=i;
				}
			} 
			if(j/m>0) {
				if(vis[j-m]&&fin(j-m)!=fin(j)) {
					int x=fin(j-m),y=fin(j);
					// cerr<<j-m<<' '<<j<<' '<<x<<' '<<y<<' '<<k<<endl;
					fa[x]=fa[y]=k,ch[k][0]=x,ch[k][1]=y,a[k++]=i;
				}
			}
			if(j/m<n-1) {
				if(vis[j+m]&&fin(j+m)!=fin(j)) {
					int x=fin(j+m),y=fin(j);
					// cerr<<j+m<<' '<<j<<' '<<x<<' '<<y<<' '<<k<<endl;
					fa[x]=fa[y]=k,ch[k][0]=x,ch[k][1]=y,a[k++]=i;
				}
			}
		}
	}
	--k,dfs(k),bfs(k);
	cout<<ans;
	return 0;
}
```
