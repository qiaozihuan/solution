> 给定两张 $n$ 个节点的简单无向图，点集 $V=\{1,2,\cdots,n\}$。
>
> 第一张图 $G_1=(V,E_1)$，初始不保证连通，第二张图 $G_2=(V,E_2)$，初始保证连通。
>
> 一次操作可以选择两个不同点 $(x,y)$，同时将两张图中的边 $(x,y)$ 的存在状态取反。
>
> 要求构造至多 $n$ 次操作，使得操作结束后第一张图 $G_1$ 连通，每次操作后第二张图 $G_2$ 仍然连通。
>
> 输出操作序列或判断无解。
>
> $1\le T\le 6\times 10^4,3\le n\le 3\times 10^5,0\le m_1,m_2\le 3\times 10^5$。

首先考虑我们在不破坏图 $G_2$ 的情况下可以做到的图，令 $H=(V,E')$，$E'=\{(u,v)|)(u,v)\in E_1\lor (u,v)\not\in E_2\}$。

那么在图 $H$ 中会形成一些连通块，不妨设有 $num$ 块，那么对于在不同连通块中的两个点之间的边 $e$ 一定有 $e\in E_2\land e\not\in E_1$，于是缩点之后在 $G_2$ 形成完全图。

如果 $num\ge 4$，那么选择一条链将所有连通块连接，一定是可行且不破坏连通性的。

如果 $num=3$ 且三个连通块都为单点，那么无解，否则把 $|V|>1$ 的连通块放在链头（因为放链中间可能其中一个节点到另两个连通块的边都被删了，此时无法连通，但放在链头可以保证只删一条，可以通过到达另一个连通块再回到大块跳到目标连通块）。

如果 $num=2$ 那么图为二分图，如果两个连通块都 $|V|\ge 2$ 那么一定可行，否则有孤立点，

此时孤立点 $x$ 连向另一个连通块 $C$ 一共 $n-1$ 条图 $G_2$ 中的边。

- 如果 $m_2>n-1$ 那么 $C$ 中一定有 $G_2$ 中的边，不妨设为 $(y,z)$，那么当从 $G_2$ 中删除 $(x,y)$，还可以从 $y\to z\to x$ 到达 $x$。

- 否则 $m_2=n-1$，此时 $G_2$ 是菊花图。
  - 若 $C$ 在 $G_1$ 中不是完全图，那一定能找到 $u,v\in C,(u,v)\not\in G_1$，因为 $m_2=n-1$，所以 $(u,v)\not=G_2$，那么同时加入 $(u,v)$ 再操作 $(x,u)$。
  - 否则选择一条图边 $u,v\in C$ 的 $(u,v)$ 操作，此时当 $|C|\ge 3$ 的时候一定合法，当 $|C|=2$ 时无解。

我们对 $H$ 求生成森林（每次连接未连接的点）并加入连接的链，可能还需要额外加一条边，显然总边数 $\le n$。

时间复杂度 $\mathcal{O}((n+m_1+m_2)\log (n+m_1+m_2))$。

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
#define PII pair<int,int>
using namespace std;
const int MAXN = 3e5 + 10;

int n,m1,m2,num=0;
vector<int>V[MAXN];
map<PII,bool>mp1,mp2;
vector<PII>ans;
set<int>st;
bool vis[MAXN];

void dfs(int u){
	st.erase(u);
	V[num].push_back(u);
	auto it=st.begin();
	while(it!=st.end()){
		int v=(*it);
		if(mp1[{u,v}]||!mp2[{u,v}]){
			if(!mp1[{u,v}]) ans.push_back({u,v});
			dfs(v);
		}
		it=st.upper_bound(v);
	}
}

int main(){
	freopen("universes.in","r",stdin);
	freopen("universes.out","w",stdout);
	int Num,Id;
	scanf("%d%d",&Num,&Id);
	while(Num--){
		scanf("%d%d%d",&n,&m1,&m2),num=0;
		mp1.clear(),mp2.clear(),st.clear(),ans.clear();
		FL(i,1,n) V[i].clear(),vis[i]=0,st.insert(i);
		FL(i,1,m1){
			int u,v;
			scanf("%d%d",&u,&v);
			mp1[{u,v}]=mp1[{v,u}]=1;
		}
		FL(i,1,m2){
			int u,v;
			scanf("%d%d",&u,&v);
			mp2[{u,v}]=mp2[{v,u}]=1;
		}
		while(!st.empty()) num++,dfs(*st.begin());
		for(auto i:ans){
			int u=i.first,v=i.second;
			m1++,m2++,mp1[{u,v}]=mp1[{v,u}]=mp2[{u,v}]=mp2[{v,u}]=1;
		}
		if(n==3&&(num==3||(num==2&&m2==2&&m1==1))){
			puts("No");
			continue;
		}
		puts("Yes");
		if(num==2&&((int)V[1].size()==1||(int)V[2].size()==1)){
			if((int)V[2].size()==1) swap(V[1],V[2]);
			int St=V[1][0];
			printf("%d\n",(int)ans.size()+1+(m2==n-1));
			for(auto i:ans) printf("%d %d\n",i.first,i.second);
			for(auto i:mp2){
				int u=i.first.first,v=i.first.second;
				if(v!=St) vis[u]=1;
			}
			for(auto i:ans)
				if(i.first!=St&&i.second!=St)
					vis[i.first]=vis[i.second]=1;
			if(m2==n-1){
				if(m1==1ll*(n-1)*(n-2)/2){
					printf("%d %d\n",V[2][0],V[2][1]);
					vis[V[2][0]]=vis[V[2][1]]=1;
				}
				else{
					bool fg=0;
					for(auto i:V[2]){
						for(int j:V[2]){
							if(i!=j&&!mp1[{i,j}]&&!mp2[{i,j}]){
								printf("%d %d\n",i,j),vis[i]=vis[j]=fg=1;
								break;
							}
						}
						if(fg) break;
					}
				}
			}
			for(auto i:V[2])
				if(vis[i]){
					printf("%d %d\n",St,i);
					break;
				}
		}
		else{
			printf("%d\n",(int)ans.size()+num-1);
			for(auto i:ans) printf("%d %d\n",i.first,i.second);
			int id=1;
			FL(i,2,num)
				if((int)V[i].size()>(int)V[id].size()) id=i;
			if(id!=1) swap(V[1],V[id]);
			FL(i,2,num)
				printf("%d %d\n",V[i-1][0],V[i][0]);
		}
	}
}
```
