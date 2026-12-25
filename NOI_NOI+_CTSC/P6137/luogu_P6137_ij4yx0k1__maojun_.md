一种不用建边的实现方式。

---

首先考虑两点之间的距离是什么，就是最短路径上经过的边数。

如果只考虑横边或竖边，因为白黄都四联通，所以同行/列缩点后连出来是一棵树。那么问题就变成两次树上路径长度和。

不妨考虑横边怎么做（竖边可以把图形按对角线翻转后当横边算）。

先按 $x$ 第一关键字，$y$ 第二关键字排序，然后随便钦定一个根。

设 $x_u$ 表示以 $u$ 节点的纵坐标，$[l_u,r_u]$ 表示 $u$ 节点的横坐标**范围**。（~~可能横纵坐标有点混乱，但其实反之亦然~~）

现在对于这一段极长的连续黄色节点，它的儿子是的纵坐标为 $x_u\pm1$，横坐标在 $[l_u,r_u]$ 的范围内。

那么再整一个 vector 记录每个纵坐标上的点，且横坐标递增。那么在 $[l_u,r_u]$ 范围的点就是 `lower_bound(l)` 到 `upper_bound(r)-1`。

然后得到 $siz_u$，最后答案就是 $\sum siz_u\times(n-siz_u)$。

顺嘴一提，$x_i,y_i$ 的极差不会超过 $n-1$，否则无法联通。所以给坐标减去最小值后就可以当范围是 $0\le x_i,y_i\le n-2$。

---

这种实现方式好像常数会小一点，开 O2 之后一发到次优，加一个快读就到最优解了。~~不过应该很快会被打下去。~~


```cpp
#include<algorithm>
#include<iostream>
#include<cstring>
#include<cstdio>
#include<cmath>
#include<vector>
#define pi pair<int,int>
#define fi first
#define se second
#define mp make_pair
#define pb emplace_back
#define lb(arr,val) lower_bound(arr.begin(),arr.end(),val)
#define ub(arr,val) upper_bound(arr.begin(),arr.end(),val)
#define mem(arr,val) memset(arr,val,sizeof arr)
using namespace std;

typedef long long ll;
inline void chkmin(int&x,int y){(x>y)&&(x=y);}
const int MAXN=1e5+5,MOD=1e9,INF=0x3f3f3f3f;
int n;pi a[MAXN];
vector<pi>G[MAXN];
typedef vector<pi>::iterator IT;

ll sum=0,siz[MAXN];bool vis[MAXN];
void dfs(int u){
	vis[u]=true;
	int x=a[u].fi,l=u,r=u;					// 极长连续的黄色段左右端点
	while(l-1>=1&&a[l-1].fi==a[l].fi&&a[l-1].se==a[l].se-1)vis[--l]=true;
	while(r+1<=n&&a[r+1].fi==a[r].fi&&a[r+1].se==a[r].se+1)vis[++r]=true;
	siz[u]=r-l+1;
	pi L=mp(a[l].se,0),R=mp(a[r].se,INF);	// 因为 first（横坐标）相同时允许取到，所以 L.se=0,R.se=inf
	if(!G[x-1].empty())for(IT st=lb(G[x-1],L),ed=ub(G[x-1],R);st!=ed;st++)
		{int v=st->se;if(!vis[v]){dfs(v);siz[u]+=siz[v];}}
	if(!G[x+1].empty())for(IT st=lb(G[x+1],L),ed=ub(G[x+1],R);st!=ed;st++)
		{int v=st->se;if(!vis[v]){dfs(v);siz[u]+=siz[v];}}	// 注意 st,ed 算出来是左闭右开的
	sum=(sum+siz[u]*(n-siz[u]))%MOD;		// 统计答案
}
int main(){
	scanf("%d",&n);
	int minx=INF,miny=INF;
	for(int i=1;i<=n;i++){scanf("%d%d",&a[i].fi,&a[i].se);chkmin(minx,a[i].fi);chkmin(miny,a[i].se);}
	for(int i=1;i<=n;i++){a[i].fi-=minx;a[i].se-=miny;}
	sort(a+1,a+n+1);
	for(int i=1;i<=n;i++)G[a[i].fi].pb(mp(a[i].se,i));
	dfs(1);
	for(int i=1;i<=n;i++){G[a[i].fi].clear();swap(a[i].fi,a[i].se);}	// 按坐上到右下的对角线翻转
	sort(a+1,a+n+1);mem(vis,false);
	for(int i=1;i<=n;i++)G[a[i].fi].pb(mp(a[i].se,i));
	dfs(1);
	printf("%lld\n",sum);
	return 0;
}
```
