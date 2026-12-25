# P6137 [IOI 2012] 理想城
## 解析
通过读题，我们会发现这两句话：对于**任意两个**空白的单元格，至少存在一连串**相邻的空白单元格**连接它们；对于**任意两个**非空的单元格，至少存在一连串**相邻的非空单元格**连接它们。

那么它想告诉我们什么呢？

如果我们把理想城上的每一个点分别表示为一张图上的每一个点，并将同一行连在一起的格子缩成一个点，上下相邻的点连边，那么你就会发现：这张图不仅是**无向的连通图**，而且正好还是**树**！

为什么呢？就是因为题目中的这两句话。

### 详细证明

该图连通很好证，因为**对于任意两个非空的单元格，至少存在一连串相邻的非空单元格连接它们**，所以它就是连同图。

该图是无向图则是因为我们构造此图时需将它建为无向图，这在后面一个操作有极大用处，到时便说。

假如这张图上有环，那么构造出这个环的原图（理想城上对应的方块）一定也是环状，即周围一圈黄格子，围着几个白格子，但题目说了，**对于任意两个空白的单元格，至少存在一连串相邻的空白单元格连接它们**，而此时那一圈黄格子内的白格子无法与圈外其他的白格子连接，所以此图**无环**。

综上三点，我们便可证明，这是树（**证明到此结束，后文是题目解析**）。

读题，我们可发现，题目让我们求：

$\begin{aligned}
S=\sum_{i=0}^{N-2}\sum_{j=i+1}^{N-1}d(v_i,v_j)
\end{aligned}$

假如我们直接枚举 $i$ 和 $j$ 暴力硬算，必然时间超限。这时，我们便可以采用**统计贡献**的方法。

什么是统计贡献呢？就是统计每个数对最终结果的影响。

这个题我们便可以对边（缩完点的图）统计贡献，即看此时两点之间所连的这条边被走过几次。

设缩完点后，点 $i$ 所在的子树上的每一个点在缩点前的点的个数的总和为 $Size_i$，那么我们便可得出：

$\begin{aligned}
S=\sum_{i=1}^{N}Size_i(N-Size_i)
\end{aligned}$

为什么呢？因为子树内的所有点与子树外的所有点两两都要走一遍这条边。子树内有 $Size_i$ 个节点，外有 $(N-Size_i)$ 个，乘上即可。

但此时调试一下会发现**答案错误**。

为什么呢？因为我们只统计了**竖向边**，**横向边**未统计，所以需要再将同一列连在一起的格子缩成一个点，左右相邻的点连边，缩成树后重新求 $Size_i$，求出横向边后将其答案与竖向边的相加即可。

注意缩点时判断有无重边，不判会超时。
## 代码
```cpp
#include<bits/stdc++.h>
#define int long long
#define pii pair<long long,long long>
using namespace std;
const int mod=1e9;
int n,scc[100005],size[100005],belong[100005];
int cnt=1,head[100005];
int ANS;
map< pii,bool>mp;
struct node2{
	int to,nxt;
}edge[200005];
struct node{
	int x,y,id;
}a[100005],b[100005];
void add(int u,int v){//建边
	edge[cnt].to=v;
	edge[cnt].nxt=head[u];
	head[u]=cnt++;
}
bool cmp(node aaa,node bbb){
	if(aaa.x==bbb.x) return aaa.y<bbb.y;
	return aaa.x<bbb.x;
}bool cmp2(node aaa,node bbb){
	if(aaa.y==bbb.y) return aaa.x<bbb.x;
	return aaa.y<bbb.y;
}bool cmp3(node aaa,node bbb){
	if(aaa.x==bbb.x) return aaa.y<bbb.y;
	return aaa.x>bbb.x;
}
int dfs(int u,int fa){
	size[u]=scc[u];
	for(int i=head[u];i;i=edge[i].nxt){
		int v=edge[i].to;
		if(v==fa) continue;
		size[u]+=dfs(v,u);
	}return size[u];
}void init(){//初始化
	cnt=1,mp.clear();
	memset(scc,0,sizeof(scc));
	memset(belong,0,sizeof(belong));
	memset(size,0,sizeof(size));
	for(int i=1;i<=n;i++){
		for(int j=head[i];j;j=edge[j].nxt) edge[j].to=0;
		head[i]=0;
	}
}
signed main(){
	scanf("%lld",&n);
	for(int i=1;i<=n;i++){
		scanf("%lld%lld",&a[i].x,&a[i].y);
		b[i].x=a[i].x,b[i].y=a[i].y,b[i].id=a[i].id=i;
	}
	sort(a+1,a+n+1,cmp);sort(b+1,b+n+1,cmp2);
	int cntt=0;
	for(int i=1;i<=n;i++){
		if(a[i].x==a[i-1].x&&a[i].y-a[i-1].y==1) scc[cntt]++;
		else scc[++cntt]=1;
		belong[a[i].id]=cntt;
	}
	for(int i=1;i<=n;i++){
		int xx=belong[b[i].id],yy=belong[b[i-1].id];
		pii z1=make_pair(xx,yy),z2=make_pair(yy,xx);
		if(b[i].y==b[i-1].y&&b[i].x-b[i-1].x==1&&!mp[z1]&&!mp[z2]){
			add(xx,yy),add(yy,xx);//建边，注意是双向
			mp[z1]=mp[z2]=1;//重边打标记
		}
	}
	dfs(belong[1],0);
	for(int i=1;i<=cnt;i++) ANS=(ANS+size[i]*(n-size[i])%mod+mod)%mod;
	cntt=0;
	init();
	sort(a+1,a+n+1,cmp2);sort(b+1,b+n+1,cmp3);
	for(int i=1;i<=n;i++){
		if(a[i].y==a[i-1].y&&a[i].x-a[i-1].x==1) scc[cntt]++;
		else scc[++cntt]=1;
		belong[a[i].id]=cntt;
	}
	for(int i=1;i<=n;i++){
		int xx=belong[b[i].id],yy=belong[b[i-1].id];
		pii z1=make_pair(xx,yy),z2=make_pair(yy,xx);
		if(b[i].x==b[i-1].x&&b[i].y-b[i-1].y==1&&!mp[z1]&&!mp[z2]){
			add(xx,yy),add(yy,xx);
			mp[z1]=mp[z2]=1;
		}
	}
	dfs(belong[1],0);
	for(int i=1;i<=cnt;i++) ANS=(ANS+size[i]*(n-size[i])%mod+mod)%mod;
	printf("%lld",ANS%mod);
	return 0;
}
```
