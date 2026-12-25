#### 前言

此题本人交了四页，感觉自己很抽象，写篇题解加深影响。

#### 思路

显然，这 $m$ 个限制可以转化为 $m$ 条边，构成的若干联通快都必须选相同的颜色，统计每个联通快相同颜色就行了。

对于 $m$ 次询问，容易发现，若这条边**不是桥**，即删去这条边联通快个数没有增加，那么答案和没删是一样的，所以我们可以先 **`tarjan` 缩点**。

缩完点后，设每个点变为了 $col_i$，对于一次询问，若 $col_x$ 与 $col_y$ 不一样，我们钦定 $col_y$ 为 $col_x$ 父亲，则这个联通块贡献变为了 **$col_x$ 子树含自己最大颜色出现次数和子树外不含自己最大颜色出现次数**，很经典的 `dsu on tree` 对于求子树内的，显然就是[这道题](https://www.luogu.com.cn/problem/CF600E)了，对于求子树外的，我们先把所有以轻儿子为子树的贡献加入，然后去递归重儿子，最后暴力枚举轻儿子删掉子树贡献然后递归即可。

**code**

```cpp
#include<bits/stdc++.h>
using namespace std;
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
const int N = 1e5+10;
int t,n,m,a[N],head[N],son[N],v2[N],fa[N],bj[N],id,siz[N],v[N],v1[N],o1,cnt,col[N],dfn[N],low[N],st[N],tot,o,ans;
int mx_son[N],mx_fa[N],sum;//子树内(含)和子树外(不含)最大颜色相同个数 
vector<int>V[N];//注意这里缩点后每个点会包含多个点权，可以用vector存储 
struct w1
{
	int x,y;
}c[N];
struct w
{
	int to,nxt;
}b[N<<1];
inline void add(int x,int y)
{
	b[++cnt].nxt = head[x];
	b[cnt].to = y;
	head[x] = cnt;
}
void tarjan(int x,int y)//缩点 
{
	st[++tot] = x,cnt++,low[x] = dfn[x] = cnt; int Sum = 0;
	for(int i = head[x];i;i = b[i].nxt)
	{
		if(b[i].to == y) Sum++;
		if(!dfn[b[i].to]) tarjan(b[i].to,x),low[x] = min(low[x],low[b[i].to]);
		else if(b[i].to != y) low[x] = min(low[x],dfn[b[i].to]);
	}
	if(low[x] == dfn[x] && Sum <= 1)
	{
		o++;
		while(st[tot+1] != x) V[o].push_back(a[st[tot]]),col[st[tot]] = o,tot--; 
	} 
}
void dfs(int x,int y)//初始化，求重儿子，fa 
{ 
	bj[x] = id; siz[x] = V[x].size(); fa[x] = y,son[x] = 0;
	for(int i = head[x];i;i = b[i].nxt)
		if(b[i].to != y)
		{
			dfs(b[i].to,x),siz[x] += siz[b[i].to];
			if(siz[b[i].to] > siz[son[x]]) son[x] = b[i].to;
		}
}
inline void Add(int x)//加操作 
{
	for(int i = 0;i < V[x].size();i++) 
	{
		v1[v[V[x][i]]]--,v[V[x][i]]++,v1[v[V[x][i]]]++;
		if(v[V[x][i]] > sum) sum = v[V[x][i]]; 
	}
}
inline void Del(int x)//减操作 
{
	for(int i = 0;i < V[x].size();i++) 
	{
		v1[v[V[x][i]]]--;
		if(!v1[sum]) sum--;
		v[V[x][i]]--,v1[v[V[x][i]]]++;
	}
}
void dfs_add(int x,int y)//加
{
	Add(x);
	for(int i = head[x];i;i = b[i].nxt)
		if(b[i].to != y)
			dfs_add(b[i].to,x);
} 
void dfs_del(int x,int y)//减 
{
	Del(x); 
	for(int i = head[x];i;i = b[i].nxt)
		if(b[i].to != y)
			dfs_del(b[i].to,x);
} 
void dfs_empty(int x,int y)//清空 
{
	for(int i = 0;i < V[x].size();i++) v[V[x][i]] = 0;
	for(int i = head[x];i;i = b[i].nxt)
		if(b[i].to != y)
			dfs_empty(b[i].to,x);
} 
void Dfs1(int x,int y)//计算子树外贡献 
{
	mx_fa[x] = sum; Add(x);
	for(int i = head[x];i;i = b[i].nxt)
		if(b[i].to != y && b[i].to != son[x])
			dfs_add(b[i].to,x);
	if(son[x]) Dfs1(son[x],x);//先跑重儿子 
	for(int i = head[x];i;i = b[i].nxt)
		if(b[i].to != y && b[i].to != son[x])
		{
			dfs_del(b[i].to,x);
			Dfs1(b[i].to,x);
		}
}
void Dfs(int x,int y)//计算子树贡献 
{
	for(int i = head[x];i;i = b[i].nxt)
		if(b[i].to != y && b[i].to != son[x])//先跑轻儿子
			Dfs(b[i].to,x),dfs_del(b[i].to,x),sum = 0; 
	if(son[x]) Dfs(son[x],x);
	for(int i = head[x];i;i = b[i].nxt)
		if(b[i].to != y && b[i].to != son[x])
			dfs_add(b[i].to,x);
	Add(x); mx_son[x] = sum;
}
signed main()
{
	read(t);
	while(t--)
	{
		read(n),read(m); ans = cnt = tot = o = 0;
		for(int i = 1;i <= n+10;i++) V[i].clear(),st[i] = v[i] = v1[i] = bj[i] = fa[i] = col[i] = son[i] = head[i] = low[i] = dfn[i] = 0;
		for(int i = 1;i <= n;i++) read(a[i]);
		for(int i = 1;i <= m;i++) 
		{
			read(c[i].x),read(c[i].y);
			if(c[i].x != c[i].y) add(c[i].x,c[i].y),add(c[i].y,c[i].x);
		}
		cnt = 0; for(int i = 1;i <= n;i++) if(!dfn[i]) tarjan(i,0);
		for(int i = 1;i <= n;i++) mx_son[i] = mx_fa[i] = head[i] = 0; cnt = 0;
		for(int i = 1;i <= m;i++)
			if(col[c[i].x] != col[c[i].y]) 
				add(col[c[i].x],col[c[i].y]),add(col[c[i].y],col[c[i].x]); 
		for(int i = 1;i <= o;i++)
			if(!mx_son[i])
			{
				id = i,sum = 0,dfs(i,0),Dfs(i,0);
				dfs_empty(i,0);  for(int j = 1;j <= siz[i];j++) v1[j] = 0;//清空 
				sum = 0; Dfs1(i,0),ans += mx_son[i]; 
				dfs_empty(i,0); for(int j = 1;j <= siz[i];j++) v1[j] = 0;//清空 
			}
		for(int i = 1;i < m;i++)
			if(col[c[i].x] == col[c[i].y]) print(ans),pc(' ');//分讨情况 
			else if(fa[col[c[i].x]] == col[c[i].y]) print(ans-mx_son[bj[col[c[i].x]]]+mx_son[col[c[i].x]]+mx_fa[col[c[i].x]]),pc(' ');
			else print(ans-mx_son[bj[col[c[i].y]]]+mx_son[col[c[i].y]]+mx_fa[col[c[i].y]]),pc(' ');
		for(int i = m;i <= m;i++) //行末不能有空格 
			if(col[c[i].x] == col[c[i].y]) print(ans);
			else if(fa[col[c[i].x]] == col[c[i].y]) print(ans-mx_son[bj[col[c[i].x]]]+mx_son[col[c[i].x]]+mx_fa[col[c[i].x]]);
			else print(ans-mx_son[bj[col[c[i].y]]]+mx_son[col[c[i].y]]+mx_fa[col[c[i].y]]);
		pc('\n');
	}
	flush();
	return 0;
}
/*

m条边可以构成一个图
tarjan缩点，因为若该边在环上，删去后未改变图的连通性
缩完后变成若干颗树，dsu on tree 统计最大子树颜色数和最大子树外颜色数即可 
*/
```
