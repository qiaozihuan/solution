### 简要题意

矩阵中有若干激光器，可调整为纵向或横向发射激光束。求一种设置方案，使所有空地都被激光覆盖，且没有激光器被攻击。

### 分析

每个空地都至少有一束激光通过，其实相当于每个空地应被一个或两个激光器照射，不可能出现三个和四个的情况。考虑某个空地若被不少于三个激光器照射，则必然有两个激光器在同一方向上，由光路可逆知它们会互相攻击。

又注意到每个激光器只有两种状态，约束条件如上分析可转化为两个变量之间的关系，考虑 2-SAT。

对于激光器，一个激光器如果在一个方向能照射到其他激光器，那么它必须设为另一个方向。

讨论空地的情况：

1. 没有激光器能照射到它，无解；
2. 只有一个激光器能照射到它，必须将激光器设为这个状态。
3. 有两个激光器能照射到它，记为 $A$、$B$。若 $A$、$B$ 在一个方向上，无解。否则是“或”的关系，有至少一个照射即可。
4. 有三个激光器能照射到它，记为 $A$、$B$、$C$。不妨设 $A$、$B$ 在同一方向上。那么 $A$、$B$ 必须设为不能照射到它，$C$ 必须设为可照射到。
5. 有四个激光器能照射到它，无解。

细节见代码。

### Code

```cpp
#include<bits/stdc++.h>
#define pii pair<int,int>
using namespace std;

const int N=60,M=800;
int TT,T,n,m;
char mp[N][N];
vector<int>edge[M];
// 一条由 x 到 y 的边表示由 x 可推出 y。

struct P{
	int x,y,v;
	// x、y 坐标和朝向
	P(int x=0,int y=0,int v=0):x(x),y(y),v(v){}
	bool empty(){return x==0;}
};

map<pii ,int> g;
pii pt[M];
int tot=0;
// 激光器总数

int dx[4]={-1,1,0,0};
int dy[4]={0,0,-1,1};
int da[4]={2,3,0,1};
int db[4]={3,2,1,0};
/*
方向数组
d[0]: up
d[1]: down
d[2]: left
d[3]: right
*/

// 2-SAT 板子
int cnt=0,dfn[M],low[M],scc[M],num=0;
int st[M],ins[M],top=0;
void tarjan(int u){
	low[u]=dfn[u]=++cnt;
	st[++top]=u;ins[u]=1;
	for(int v:edge[u]){
		if(!dfn[v]){
			tarjan(v);
			low[u]=min(low[u],low[v]);
		}
		else if(ins[v])
			low[u]=min(low[u],dfn[v]);
	}
	if(low[u]==dfn[u]){
		int v; ++num;
		do{
			v=st[top--];
			scc[v]=num;
			ins[v]=0;
		}while(u!=v);
	}
}

// 空地在横、纵方向上受哪些激光器照射。
P cover[N][N][2];

// 判断从 (x,y) 点以方向 v 出发有无激光器。
bool sdfs(int x,int y,int v){
	if(x>n||y>m||x<1||y<1||mp[x][y]=='#') return 0;
	if(mp[x][y]=='|' or mp[x][y]=='-') return 1;
	if(mp[x][y]=='.') return sdfs(x+dx[v],y+dy[v],v);
	if(mp[x][y]=='\\') return sdfs(x+dx[da[v]],y+dy[da[v]],da[v]);
	if(mp[x][y]=='/') return sdfs(x+dx[db[v]],y+dy[db[v]],db[v]);
}

// 从 (x,y) 点以方向 v 出发，将路上经过的所有空地打上标记。
void dfs(int x,int y,int v,P a){
	if(x>n||y>m||x<1||y<1||mp[x][y]=='#'||mp[x][y]=='|'||mp[x][y]=='-') return;
	if((v>>1)^1) cover[x][y][1]=a;
	else cover[x][y][0]=a;
	if(mp[x][y]=='.') return dfs(x+dx[v],y+dy[v],v,a);
	if(mp[x][y]=='\\') return dfs(x+dx[da[v]],y+dy[da[v]],da[v],a);
	if(mp[x][y]=='/') return dfs(x+dx[db[v]],y+dy[db[v]],db[v],a);
}

void sset(pii a,int v){edge[g[a]+(v^1)*tot].push_back(g[a]+v*tot);}
void sset(int a,int v){edge[a+(v^1)*tot].push_back(a+v*tot);}
// 将 a 的状态设置为 v。
pii pos(P a){return make_pair(a.x,a.y);}

signed main(){
	scanf("%d",&TT);
	for(T=1;T<=TT;T++){
		g.clear();
		memset(dfn,0,sizeof dfn);
		memset(low,0,sizeof low);
		memset(scc,0,sizeof scc);
		memset(st,0,sizeof st);
		memset(ins,0,sizeof ins);
		tot=num=top=cnt=0;
		
		scanf("%d%d",&n,&m);
		for(int i=1;i<=n;i++)
			scanf("%s",mp[i]+1);
		
		cout<<"Case #"<<T<<": ";
		for(int i=1;i<=n;i++)
			for(int j=1;j<=m;j++){
				cover[i][j][0]=cover[i][j][1]={0,0,0};
				if(mp[i][j]=='|' || mp[i][j]=='-'){
					g[{i,j}]=++tot;
					pt[tot]={i,j};
				}
			}
		for(int i=1;i<=tot*2;i++) edge[i].clear();
		// 读入和初始化。
		
		bool k=1;
		for(int i=1;i<=tot && k;i++){
			pii p=pt[i];
			int x=p.first, y=p.second;
			int k1=!(sdfs(x+dx[0],y+dy[0],0)||sdfs(x+dx[1],y+dy[1],1));
			int k2=!(sdfs(x+dx[2],y+dy[2],2)||sdfs(x+dx[3],y+dy[3],3));
			if(k1){
				//在竖直方向上不会照射到其他激光器。
				dfs(x+dx[0],y+dy[0],0,{x,y,1});
				dfs(x+dx[1],y+dy[1],1,{x,y,1});
			}
			if(k2){
				//在水平方向上不会照射到其他激光器。
				dfs(x+dx[2],y+dy[2],2,{x,y,0});
				dfs(x+dx[3],y+dy[3],3,{x,y,0});
			}
			if(k1 && !k2) sset(i,1);
			// 在水平方向上会照射到其他激光器，只能设置为竖直。
			if(!k1 && k2) sset(i,0);
			// 同理。
			if(!k1 && !k2) k=0;
			// 无论如何都会照射到其他激光器。
		}
		if(!k){
			cout<<"IMPOSSIBLE\n";
			continue;
		}
		
		for(int i=1;i<=n && k;i++){
			for(int j=1;j<=m && k;j++){
				if(mp[i][j]!='.') continue;
				// 遍历每一个空地。
				P p0=cover[i][j][0], p1=cover[i][j][1];
				if(p0.empty() && p1.empty()){k=0;break;} // 如果不可能被照射。
				else if(!p0.empty() && p1.empty())
					sset(pos(p0),p0.v); // 只能由一个方向照射。
				else if(p0.empty() && !p1.empty())
					sset(pos(p1),p1.v);
				else{
					edge[g[pos(p0)]+tot*(p0.v^1)].push_back(g[pos(p1)]+tot*p1.v);
					edge[g[pos(p1)]+tot*(p1.v^1)].push_back(g[pos(p0)]+tot*p0.v);
					// 两个方向上都能被照射，取或的关系。
				}
			}
		}
		if(!k){
			cout<<"IMPOSSIBLE\n";
			continue;
		}
		
		for(int i=1;i<=tot*2;i++)
			if(!dfn[i]) tarjan(i);
		k=1;
		for(int i=1;i<=tot && k;i++)
			if(scc[i]==scc[i+tot])
				k=0;
		if(!k){
			cout<<"IMPOSSIBLE\n";
			continue;
		}
		// 愉快的输出！
		cout<<"POSSIBLE\n";
		for(int i=1;i<=n;i++){
			for(int j=1;j<=m;j++)
				if(mp[i][j]=='|'||mp[i][j]=='-')
					cout<<((scc[g[{i,j}]]<scc[g[{i,j}]+tot])?'-':'|');
				else
					cout<<mp[i][j];
			cout<<"\n";
		}
	}
	return 0;
}
```
