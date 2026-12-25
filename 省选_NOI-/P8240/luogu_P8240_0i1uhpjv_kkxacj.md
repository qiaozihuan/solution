#### 思路

首先跑一个最短路，$dis_i$ 表示第 $i$ 个点最少偷多少铀会不合法，题目转化为求所有 $S$ 到 $T$ 的所有路径中最小值最大是多少，路径最小值为经过的点中 $dis$ 最小的是多少。

然后我们考虑把边权赋为连接的两边 $dis$ 的最小值，可以证明除了 $S=T$ 的情况，其他情况可以把求点权最小最大改为求边权最小最大，这是因为，如果我经过了一条边，**一定经过了这条边相邻的两条边**，至此，题目完全转化为货车运输。

我的做法是跑一个最大生成树，然后倍增求路径最小值就好了，注意特判两个点是否相等，是否在同一个联通快内，不过数据好像没有这种情况。

**code**


```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
#define getchar() (p1 == p2 && (p2 = (p1 = buf1) + fread(buf1, 1, 1 << 21, stdin), p1 == p2) ? EOF : *p1++)
char buf1[1 << 23], *p1 = buf1, *p2 = buf1, ubuf[1 << 23], *u = ubuf;
namespace IO
{
	template<typename T>
	void read(T &_x){_x=0;int _f=1;char ch=getchar();while(!isdigit(ch)) _f=(ch=='-'?-1:_f),ch=getchar();while(isdigit(ch)) _x=_x*10+(ch^48),ch=getchar();_x*=_f;}
	template<typename T,typename... Args>
	void read(T &_x,Args&...others){Read(_x);Read(others...);}
	const int BUF=20000000;char buf[BUF],to,stk[32];int plen;
	#define pc(x) buf[plen++]=x
	#define flush(); fwrite(buf,1,plen,stdout),plen=0;
	template<typename T>inline void print(T x){if(!x){pc(48);return;}if(x<0) x=-x,pc('-');for(;x;x/=10) stk[++to]=48+x%10;while(to) pc(stk[to--]);}
}
using namespace IO;
const int N = 2e5+10; 
int n,m,c[N],k,q,head[N],v[N],st[N][20],fa[N][20],lg[N],f[N],dis[N],dep[N],cnt,sum,x,y,z,o;
priority_queue<pair<int,int> >p;
struct w1
{
	int x,y,z;
}a[N]; 
inline bool cmp(w1 x,w1 y){return x.z > y.z;}
struct w
{
	int to,nxt,z;
}b[N<<1];
inline int find(int x)
{
	if(f[x] == x) return x;
	return f[x] = find(f[x]);
}
inline void add(int x,int y,int z)
{
	b[++cnt].nxt = head[x];
	b[cnt].to = y,b[cnt].z = z;
	head[x] = cnt;
}
inline void bfs()
{
	while(!p.empty())
	{
		x = p.top().second,p.pop(); v[x] = 0;
		for(int i = head[x];i;i = b[i].nxt)
			if(dis[x]+b[i].z < dis[b[i].to])
			{
				dis[b[i].to] = dis[x]+b[i].z;
				if(!v[b[i].to]) v[b[i].to] = 1,p.push(make_pair(-dis[b[i].to],b[i].to));
			}
	}
}
void dfs(int x,int y)
{
	v[x] = 1,dep[x] = dep[y]+1,fa[x][0] = y;
	for(int i = 1;i <= lg[dep[x]];i++) fa[x][i] = fa[fa[x][i-1]][i-1],st[x][i] = min(st[x][i-1],st[fa[x][i-1]][i-1]);
	for(int i = head[x];i;i = b[i].nxt)
		if(b[i].to != y)
			st[b[i].to][0] = b[i].z,dfs(b[i].to,x);
}
inline int Lca(int x,int y) 
{
	sum = 1e18;
	if(dep[x] < dep[y]) swap(x,y);
	while(dep[x] != dep[y]) sum = min(sum,st[x][lg[dep[x]-dep[y]]]),x = fa[x][lg[dep[x]-dep[y]]];
	if(x == y) return sum;
	for(int i = lg[dep[x]];i >= 0;i--)
		if(fa[x][i] != fa[y][i])
		{
			sum = min(sum,st[x][i]),x = fa[x][i];
			sum = min(sum,st[y][i]),y = fa[y][i];
		}
	sum = min(sum,st[x][0]); sum = min(sum,st[y][0]);
	return sum;
}
signed main()
{
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	read(n),read(m);
	for(int i = 1;i <= m;i++) read(x),read(y),read(z),add(x,y,z),add(y,x,z),a[i].x = x,a[i].y = y;
	for(int i = 1;i <= n;i++) dis[i] = 1e17;
	read(k); for(int i = 1;i <= k;i++) read(x),dis[x] = 0,p.push(make_pair(0,x));
	bfs(); cnt = 0;
	for(int i = 1;i <= n;i++) head[i] = 0,f[i] = i;
	for(int i = 2;i <= n;i++) lg[i] = lg[i/2]+1;
	for(int i = 1;i <= m;i++) a[i].z = min(dis[a[i].x],dis[a[i].y]);
	sort(a+1,a+1+m,cmp);
	for(int i = 1;i <= m;i++)
	{
		if(o == n-1) break;
		if(find(a[i].x) != find(a[i].y))
		{
			f[find(a[i].x)] = find(a[i].y),o++;
			add(a[i].x,a[i].y,a[i].z);
			add(a[i].y,a[i].x,a[i].z);
		}
	}
	for(int i = 0;i <= n;i++)
		for(int j = 0;j <= 18;j++)
			st[i][j] = 1e18;
	dfs(1,0);
	read(q);
	while(q--)
	{
		read(x),read(y);
		if(find(x) != find(y)) print(0),pc('\n');
		else if(x == y) print(max(0ll,dis[x]-1)),pc('\n');
		else print(max(0ll,Lca(x,y)-1)),pc('\n');
	}
	flush();
	return 0;
}
/*
先跑一遍最短路，然后得到每个点最多能偷的东西
每次就是求一条路径，使得其最小值最大，这不就货车运输吗 
我们将两条边的边权设为min(dis_x,dis_y)，将点权下放到边上，这是因为如果走过这条边，则连接的两个点都一定走了，这样只需判掉S=T的，剩下的都是求边权最小值最大。 
建一个最大生成树就好了，倍增单log 
当然还有树链剖分线段树/并查集/整体二分等多种做法，快来试试吧 
*/
```
