首先可以把满足 $e_{u,v}=1$ 的 $u$ 和 $v$ 缩成一个点，后面的讨论会忽视这种情况。

考虑 $e_{u,v}=2$ 的 $u$ 和 $v$，连接 $u$ 和 $v$ 得到一张无向图。

考虑原树上的仅包含两种颜色的极大连通分量点集 $S$：对于任意 $u,v\in S,u\neq v$ 都在新图上有边 $(u,v)$。换句话说，新无向图上点集 $S$ 的生成子图是一个无向完全图。

两个极大双色连通分量的交最多含有一个点，所以新无向图的每一个点双都是完全图，都对应着原树上的一个极大双色连通分量，在每一个点双里找一个关键点让其他点向其连边即可。这样就完成了原树的构造。

染色的话考虑对着树 dfs，每次新加一个点时 check 已经 dfs 到的点有哪一个和该点颜色相同。这部分可以看代码中的 `Solve` 和 `Dfs`。

```cpp
#include"bits/stdc++.h"
using namespace std;
const int maxn = 3010;
int TestId,n,e[maxn][maxn];
int f[maxn];
int ff(int x){
	return f[x]==x?x:f[x]=ff(f[x]);
}
void Merge(int u,int v){
	if((u=ff(u))!=(v=ff(v)))
		f[u]=v;
}
vector<int>E[maxn];
vector<int>Tr[maxn];
int Df[maxn],Lw[maxn],Ts,St[maxn],Tp;
int Sc;
void Tarjan(int p,int Fa){
	Df[p]=Lw[p]=++Ts,St[++Tp]=p;
	for(auto To:E[p]){
		if(!Df[To]){
			Tarjan(To,p);
			Lw[p]=min(Lw[p],Lw[To]);
			if(Lw[To]>=Df[p]){
				int y=-1;
				do{
					y=St[Tp--];
					Tr[p].push_back(y);
					Tr[y].push_back(p);
				}while(y!=To);
			}
		}else if(To^Fa){
			Lw[p]=min(Lw[p],Df[To]);
		}
	}
	
}
int Vs[maxn],Cl[maxn],Idx;
int Dfs(int p,int Fa,int rt,int Pp){
	int A=-1;
	for(auto To:Tr[p]){
		if(To==Fa||!Vs[To])continue;
		int K=Dfs(To,p,rt,Pp);
		if(K==-1)continue;
		if(A==-1)A=K;
		else assert(A==K);
	}
	if(p!=rt&&p!=Pp&&e[p][rt]-e[Fa][rt]!=e[p][Pp]-e[Fa][Pp]){
		if(A==-1)A=Cl[p];
		else assert(A==Cl[p]);
	}
	return A;
}
vector<pair<int,int> >Vc;
void Solve(int p,int Fa){
	Vs[p]=1;
	if(Fa==0){
		Cl[p]=++Idx;
	}else if(e[p][Fa]==1){
		Cl[p]=Cl[Fa];
	}else{
		int K=Dfs(p,0,p,Fa);
		if(K==-1)Cl[p]=++Idx;
		else Cl[p]=K;	
	}
	for(auto To:Tr[p]){
		if(To==Fa)continue;
		Vc.push_back({To,p});
		Solve(To,p);
	}
}
int main(){
	freopen("color.in","r",stdin);
	freopen("color.out","w",stdout);
	ios::sync_with_stdio(0),cin.tie(nullptr);
	cin>>TestId>>n;
	for(int i=1;i<=n;i++)f[i]=i;
	for(int i=1;i<=n;i++)
		for(int j=1;j<=n;j++){
			cin>>e[i][j];
			if(e[i][j]==1)Merge(i,j);
		}
	for(int i=1;i<=n;i++)
		if(ff(i)!=i){
			Tr[ff(i)].push_back(i);
			Tr[i].push_back(ff(i));
		}
	for(int i=1;i<=n;i++)
		if(ff(i)==i)
			for(int j=i+1;j<=n;j++)
				if(ff(j)==j&&e[i][j]==2){
					E[i].push_back(j);
					E[j].push_back(i);
				}
	for(int i=1;i<=n;i++)
		if(ff(i)==i&&!Df[i])
			Tarjan(i,0);
	Solve(1,0);
	for(int i=1;i<=n;i++)
		cout<<Cl[i]<<' ';
	cout<<endl;
	for(auto It:Vc)
		cout<<It.first<<' '<<It.second<<endl;
}
```
