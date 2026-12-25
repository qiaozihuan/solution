板题。


#### 思路分析

由于仙人掌图，考虑建圆方树，将一个环变为一个方点，方点与环内丽根最近的点连边权为 $0$ 的边，记为 $u$，对于环上其他节点 $v$ 向方点连边，边权为 $u$ 到 $v$ 的距离。


则可枚举 $lca$，根据经典结论若 $lca$ 为圆点，则长度直接相加，否则设两儿子节点为 $x,y$，长度为 $d(x,u)+d(y,v)+d(x,y)$，由于时间，我们不能去枚举 $x,y$，但我们可以对环做一个前缀和，然后长度变为 $d(x,u)+d(y,v)+\min(P-(s_y-s_x),s_y-s_x)$，其中 $s_y>s_x$，其中 $P$ 为环长，而我们可以将环断为链，复制两遍，后面的那一部分的 $s$ 加上 $P$，则可单调队列求解。


时间复杂度为 $\mathcal{O}(n)$。


#### 完整代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define lli long long
#define db long double
#define ull unsigned long long
#define F(i,k,n) for (int i=k;i<=n;i++)
#define R(i,k,n) for (int i=k;i>=n;i--)
#define pu push_back
#define mpr make_pair
#define ins insert
#define lowb(x) (x&(-x))
#define ls(p) (p<<1)
#define rs(p) (p<<1|1)
#define mes(a,b) memset(a,b,sizeof a)
const int N=1e5+10;
const int M=110;
const int K=21;
const int inf=1e9;
struct edge{
	int to,w;
};
struct node{
	int id,w;
};
vector<int>e[N];
vector<edge>T[N];
int n,m,k,a,lst,num;
int fa[N];
int low[N],dfn[N],td;
int top,st[N],dep[N];
int len[N],sum[N];
int dp[N],ans;
deque<node>dq;
bool cmp(edge a,edge b){
	return sum[a.to]<sum[b.to];
}
void tarjan(int u,int p){
	td++;
	top++;
	st[top]=u;
	fa[u]=p;
	dep[u]=dep[p]+1;
	low[u]=dfn[u]=td;
	F(i,0,(int)e[u].size()-1){
		int v=e[u][i];
		if (v==p) continue;
		if (!dfn[v]){
			tarjan(v,u);
			fa[v]=u;
			if (low[v]>dfn[u]){
				T[v].pu({u,1});
				T[u].pu({v,1});
			}
			low[u]=min(low[u],low[v]);
		}
		else{
			low[u]=min(low[u],dfn[v]);
			if (v!=p && dep[u]>dep[v]){
				num++;
				T[num].pu({v,0});
				T[v].pu({num,0});
				int x=u;
				len[num]=dep[u]-dep[v]+1;
				while (x!=v){
					sum[x]=dep[x]-dep[v];
					T[num].pu({x,min(len[num]-(dep[x]-dep[v]),dep[x]-dep[v])});
					T[x].pu({num,min(len[num]-(dep[x]-dep[v]),dep[x]-dep[v])});
					x=fa[x];
				}
			}
		} 
	}
}
void dfs(int u,int p){
	if (u<=n){
		int d1=0,d2=0;
		F(i,0,(int)T[u].size()-1){
			int v=T[u][i].to,w=T[u][i].w;
			if (v==p) continue;
			dfs(v,u);
			if (dp[v]+w>=d1){
				d2=d1;
				d1=dp[v]+w;
			}
			else if (dp[v]+w>=d2) d2=dp[v]+w;
		}
		dp[u]=d1;
		ans=max(ans,d1+d2);
	}
	else{
		F(i,0,(int)T[u].size()-1){
			int v=T[u][i].to,w=T[u][i].w;
			if (v==p) continue;
			dfs(v,u);
			dp[u]=max(dp[u],dp[v]+w);
		}
		vector<pair<int,int> >son;
		F(i,0,(int)T[u].size()-1){
			int v=T[u][i].to;
			if (v==p) continue;
			son.pu({v,sum[v]});
		}
		F(i,0,(int)T[u].size()-1){
			int v=T[u][i].to;
			if (v==p) continue;
			son.pu({v,len[u]+sum[v]});
		}	
		int zhi=1;	
		while (dq.size()) dq.pop_back();
		F(i,0,(int)son.size()-1){
			int v=son[i].first,w=son[i].second,f=dp[v];
			while (dq.size() && dq.front().w<=w) dq.pop_front();
			while (zhi<=i) zhi++;
			while (zhi<=(int)son.size()-1 && 2*(son[zhi].second-w)<=len[u]){
				while (dq.size() && dp[dq.back().id]+dq.back().w<=dp[son[zhi].first]+son[zhi].second){
					dq.pop_back();
				}
				dq.push_back({son[zhi].first,son[zhi].second});
				zhi++;
			}
			if (dq.size()){
				ans=max(ans,f+dp[dq.front().id]+dq.front().w-w);
			}
		}
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>m;
	num=n;
	while (m--){
		cin>>k;
		cin>>lst;
		F(i,1,k-1){
			cin>>a;
			e[a].pu(lst);
			e[lst].pu(a);
			lst=a;
		}
	}
//	F(i,1,n){
//		cout<<i<<"  ";
//		F(j,0,(int)e[i].size()-1) cout<<e[i][j]<<' ';
//		cout<<'\n';
//	}
//	return 0;
	tarjan(1,0);
//	F(i,1,num){
//		cout<<i<<"  ";
//		F(j,0,(int)T[i].size()-1) cout<<T[i][j].to<<' '<<T[i][j].w<<"  ";
//		cout<<'\n';
//	}
	F(i,1,num){
		sort(T[i].begin(),T[i].end(),cmp);
	}
	dfs(1,0);
	cout<<ans;
	return 0;
}
```
