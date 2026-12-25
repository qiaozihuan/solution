### P11757 [COTS 2014]  城市建设 / GRAD 题解
前言：本文将采用提问-回答的形式引导出正解，不喜勿喷QAQ。
#### 正文
::::info[题目要求什么操作？]
- 给定坐标，新建城市并向给定的原城市连边，边权为欧几里得距离，保证给定的两节点间有边。
- 查询给定两节点间的最短路。
::::
::::info[每加一个节点，图的几何形态有什么变化？]
会多出一个边的三角形，其中一条边为原有的边，两条为新增的边。
::::
::::info[在城市变化时，边有何变化规律？]
在新增节点时，新增的边可以看作由老边产生，而且这种产生关系是一对一的，也就是说，这些关系的形象化表示为一棵树。进一步地，是一棵二叉树（虽然没什么用就是了）。

为了防止混淆，我们称原图的边为图边，边树上的边为树边。
::::
::::info[边树上的节点和树边需要维护什么信息？]
节点需要维护：图边的编号、图边两端的端点。

树边需要维护：四个实数表示任意两个树顶点之间的最短路，每个实数对应于这两个顶点所代表的道路的两个端点城市之间的距离。
::::
::::info[最后一步，怎么求解？]
我们预处理每个树顶点到其第 $2^i$ 个祖先的最短路。这样，在查询两个树顶点之间的最短路时，只需要找到它们的 LCA——我们可以确定最短路一定经过它。在 LCA 处将这两段路径合并，即可求出答案。此处运用了树上倍增的思想。
::::
::::info[复杂度如何？]
单次查询 $O(\log n)$，总复杂度 $O(n\log n)$，可以通过本题。
::::
::::success[*ACcode*]
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e5+10;
const int inf=0x3f3f3f3f3f3f3f3f;
int n,m;
int x[N],y[N];
int nid[N<<1][2];
int eid[N][2];
double dis(int id1,int id2) {
	return sqrt(1ll*(x[id1]-x[id2])*(x[id1]-x[id2])+1ll*(y[id1]-y[id2])*(y[id1]-y[id2]));
}
map<pair<int,int>,int> mp;
int dep[N<<1];
double mat[20][N<<1][2][2];
int fa[20][N<<1];
int cnt;
void mul(double a[2][2],double b[2][2],double c[2][2]) {
	for(int i=0; i<=1; i++) for(int j=0; j<=1; j++) a[i][j]=inf;
	for(int i=0; i<=1; i++) for(int k=0; k<=1; k++) for(int j=0; j<=1; j++) a[i][j]=min(a[i][j],b[i][k]+c[k][j]);
}
void upd(int id,int ffa,int id1,int id2) {
	fa[0][id]=ffa;
	mp[ {id1,id2}]=id;
	nid[id][0]=id1,nid[id][1]=id2;
	dep[id]=dep[ffa]+1;
	for(int i=0; i<=1; i++) for(int j=0; j<=1; j++) mat[0][id][i][j]=dis(nid[id][i],nid[ffa][j]);
	for(int j=1; j<20; j++) {
		fa[j][id]=fa[j-1][fa[j-1][id]];
		if(fa[j-1][id]) mul(mat[j][id],mat[j-1][id],mat[j-1][fa[j-1][id]]);
	}
}
double getdis(int x,int y,int s,int t) {
	if(!x||!y) return inf;
	if(dep[x]<dep[y]) swap(x,y),swap(s,t);
	double mx[2][2],my[2][2],mt[2][2];
	mx[0][0]=mx[1][1]=my[0][0]=my[1][1]=0;
	mx[0][1]=mx[1][0]=dis(nid[x][0],nid[x][1]);
	my[0][1]=my[1][0]=dis(nid[y][0],nid[y][1]);
	for(int j=19; j>=0; j--) {
		if(dep[fa[j][x]]>=dep[y]) {
			memcpy(mt,mx,sizeof(mx));
			mul(mx,mt,mat[j][x]);
			x=fa[j][x];
		}
	}
	if(x==y) return mx[s][t];
	for(int j=19; j>=0; j--) {
		if(fa[j][x]!=fa[j][y]) {
			memcpy(mt,mx,sizeof(mx));
			mul(mx,mt,mat[j][x]);
			memcpy(mt,my,sizeof(my));
			mul(my,mt,mat[j][y]);
			x=fa[j][x],y=fa[j][y];
		}
	}
	double res=inf;
	for(int i=0; i<=1; i++) for(int j=0; j<=1; j++) if(nid[x][i]==nid[y][j]) res=min(res,mx[s][i]+my[t][j]);
	memcpy(mt,mx,sizeof(mx));
	mul(mx,mt,mat[0][x]);
	memcpy(mt,my,sizeof(my));
	mul(my,mt,mat[0][y]);
	res=min(min(res,mx[s][0]+my[t][0]),mx[s][1]+my[t][1]);
	return res;
}
signed main() {
	cin.tie(0);cout.tie(0);
	ios::sync_with_stdio(0);
	n=2;
	cin>>x[1]>>y[1]>>x[2]>>y[2];
	cin>>m;
	nid[1][0]=1,nid[1][1]=2;
	eid[1][0]=eid[1][1]=eid[2][0]=eid[2][1]=1;
	for(int j=0; j<20; j++) for(int i=1; i<=m; i++) for(int t=0; t<=1; t++) for(int p=0; p<=1; p++) mat[j][i][t][p]=inf;
	mp[ {1,2}]=1;
	dep[1]=1;
	cnt=1;
	while(m--) {
		char op;
		cin>>op;
		if(op=='d') {
			n++;
			int id1,id2;
			cin>>x[n]>>y[n]>>id1>>id2;
			upd(++cnt,mp[ {min(id1,id2),max(id1,id2)}],id1,n);
			upd(++cnt,mp[ {min(id1,id2),max(id1,id2)}],id2,n);
			eid[n][0]=cnt-1,eid[n][1]=cnt;
		} else {
			int u,v;
			cin>>u>>v;
			double res=inf;
			for(int i=0; i<=1; i++) for(int j=0; j<=1; j++) res=min(res,getdis(eid[u][i],eid[v][j],nid[eid[u][i]][1]==u,nid[eid[v][j]][1]==v));
			cout<<fixed<<setprecision(6)<<res<<endl;
		}
	}
	return 0;
}
//不要抄袭！不要抄袭！不要抄袭！
//你的方向上有千万名用户，如果你不抄袭，就不会被封号！
//否则，你的uid将被开盒，你的用户名将会变棕，你的账号将被封禁！！！
```
::::
