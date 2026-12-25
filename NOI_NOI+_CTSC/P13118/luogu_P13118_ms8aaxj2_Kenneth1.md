# P13118 [GCJ 2019 #2] Contransmutation

一道细节很多的图论好题。

~~本蒟蒻调了 2 天~~（bushi）

[传送门](https://www.luogu.com.cn/problem/P13118)

## 题目大意

给定 $M$ 个点，每个向 $R_{i1}$，$R_{i2}$ 连一条有向边。每个点有一个点权 $G_i$，规定每个点可以消耗一的点权将其所连线段的点权均加一。如果 1 号点点权有限，则输出 1 号点的最大点权，否则输出 UNBOUNDED。答案需对 $10^9+7$ 取模。（可能有重边，自环）

## 题目分析

毫无疑问，点权无限的优先级高于有限的。

- **无限**

  由于强连通分量中的所有点都可以相互抵达，可以发现当且仅当一个强连通分量大小不为零，并且可以通过一系列转移使得其点权**不为零**时，所连的点都一定点权无限大。可以使用 **tarjan 缩点**。

  对于一个强连通分量，同样当其由非单环构成，并且可以通过一系列转移使得其点权**不为零**时，其点权一定无限大。

  再考虑一下**自环**的情况。若一个点有**一个自环**，很明显，它自己的点权是有限的，但它可以通过不断地转换，使其所连的所有点的点权均无限。若一个点有**两个自环**，显然，它自己的点权是无限的。这种情况虽然没有出度，但可能为 **1 号点**。

- **有限**

  缩完点的图一定是一个 DAG（有向无环图）。点权只能挨个转移，我们使用一个无后效性的拓扑排序就可以求出其点权最大值了。

## 一些提示

1. 取模后的结果可能为零，会影响到上述判断无限的过程，需另开一个 $bool$ 类型的数组记录取模后是否为零，防止误判，subask#2 会卡。
2. 每次转换都应计入总数，所以 tarjan 后重建图时无需去重边
3. 对于一个强联通分量，如果其是单环构成，那么它就只能在环上相互转换，也就是说，此强连通分量点权是有限的，只要其最大点权不为零其所连的强连通分量是点权无限的。当然，不排除由其他边无限的转移过来的情况。
4. 若一个强连通分量单点且无自环，无需标无限。

**细节见代码**

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=2e5+10;
const int mod=1e9+7;
int t,n,un[N],f[N],self[N],cn[N],du[N],val[N];
/*un：是否UNBOUNDED。 
  f:上文提到处理取模后等于 0 的特殊情况。 
  self：判断是否有单个自环，是否需要将其所连点标记为无限。 
  cn：原图每个点金属数量。 
  du：拓扑入度。 
  val：答案。 
*/ 
vector <int> ed[N];//原图。 
vector <int> edd[N];//缩点后的图。 
int low[N],dfn[N],siz[N],vis[N],num[N],cyc[N],tim=0,scc=0;//tarjan 所需变量。 
//num为缩点后的每个强连通分量上的金属量。 
stack <int> st;//tarjan 栈。 
void pre(){//初始化函数。 
	tim=scc=0;
	for(int i=1;i<=n;i++){
		ed[i].clear();
		edd[i].clear();
		un[i]=dfn[i]=siz[i]=low[i]=num[i]=self[i]=0;
		cn[i]=f[i]=cyc[i]=val[i]=vis[i]=du[i]=0;
	}
} 
void tarjan(int x){//tarjan 模板。 
	st.push(x);
	vis[x]=1;
	low[x]=dfn[x]=++tim;
	for(int i=0;i<(int)ed[x].size();i++){
		int y=ed[x][i];
		if(dfn[y]==0){
			tarjan(y);
			low[x]=min(low[x],low[y]);
		}else if(vis[y]==1) low[x]=min(dfn[y],low[x]);
	}
	if(low[x]==dfn[x]){
		scc++;
		int y;
		while(1){
			y=st.top();
			siz[scc]++;
			st.pop();
			num[scc]=num[scc]+cn[y];
			vis[y]=0;
			cyc[y]=scc;
			if(y==x) break;
		}
	}
}
void rebuild(){//重建图。 
	for(int i=1;i<=n;i++){
		for(int j=0;j<(int)ed[i].size();j++){
			if(cyc[i]!=cyc[ed[i][j]])//不在同一强连通分量中，连边 
				edd[cyc[i]].push_back(cyc[ed[i][j]]);
		}
		if(ed[i][0]==i||ed[i][1]==i){//存在自环。 
			if(ed[i][0]==i&&ed[i][1]==i) un[cyc[i]]=1;//两个自环，标无限。 
			else self[cyc[i]]=1;//一个自环，记录，拓扑时标记。 
		}
		if(cyc[i]==cyc[ed[i][0]]&&cyc[i]==cyc[ed[i][1]]) un[cyc[i]]=1;//该强连通分量由非单环构成。 
	}
}
void topu(){//拓扑模版。 
	queue<int> q;
	for(int i=1;i<=scc;i++){
		for(int j=0;j<(int)edd[i].size();j++){
			du[edd[i][j]]++;//记录每个点入度。 
		}
	}
	for(int i=1;i<=scc;i++){
		if(du[i]==0)//入度为 0 的点入队。 
			q.push(i); 
	}
	while(!q.empty()){
		int x=q.front();
		if(num[x]!=0||val[x]!=0) f[x]=1;//若最大点权不为 0，标记f。 
		val[x]=(val[x]+num[x])%mod;
		q.pop();
		for(int i=0;i<(int)edd[x].size();i++){
			int y=edd[x][i];
			du[y]--;
			if(du[y]==0) q.push(y);
			if(val[x]!=0||val[y]!=0||f[x]==1) f[y]=1;//若最大点权不为 0，标记 f ，注意 f 的传递。 
			val[y]=(val[y]+val[x])%mod;
			if(self[x]==1&&val[x]!=0) un[y]=1;//若 x 仅有一个自环，x 无需标记，其所连点点权均无限。 
			if((siz[x]!=1||un[x]==1)&&(val[x]!=0||f[x]==1)) un[y]=1;
			//非单点或无限的强连通分量通过边传递无限标记，并且其最大点权应大于 0。 
		}
	}
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);//读入优化。 
	cin>>t; 
	int tot=0;
	while(t--){
		tot++;//数据组数，用于输出 
		cin>>n;
		pre();//初始化 
		int x,y;
		for(int i=1;i<=n;i++){
			cin>>x>>y;
			ed[i].push_back(x);
			ed[i].push_back(y);//建图 
		}
		for(int i=1;i<=n;i++){
			cin>>cn[i];//输入 
		}
		for(int i=1;i<=n;i++){
			if(dfn[i]==0) tarjan(i);//缩点 
		}
		rebuild();//重建图 
		topu();//拓扑 
		if(un[cyc[1]]==1&&(val[cyc[1]]!=0||f[cyc[1]]==1))//最大点权非 0 ，即可达，且无限 
			cout<<"Case #"<<tot<<": UNBOUNDED"<<endl;
		else{
			cout<<"Case #"<<tot<<": "<<val[cyc[1]]%mod<<endl;//有限 
		}
	}
	return 0;
}
```
