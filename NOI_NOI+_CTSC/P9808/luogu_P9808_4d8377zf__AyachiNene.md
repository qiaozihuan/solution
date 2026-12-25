点分树模板题。
# 思路：
考虑建出点分树，每次操作相当于算一个点到所有已加入点的距离，再把这个点加入。

先定义一下记号，设 $sum_{0,u}$ 表示点分树上的一个点的子树中已加入点到它的距离和，$sum_{1,u}$ 表示到它点分树上的父亲的距离和。设 $cnt_{0,u}$ 表示子树中的点数，类似地，定义 $cnt_{1,u}$，$dis_{i,j}$ 为原树上 $(i,j)$ 的距离和。

考虑加入操作，把这个点在点分树上的所有祖先的子树信息全部加上这个点的贡献。

再考虑查询操作，假设查询点为 $u$，$S$ 为 $u$ 在点分树上的祖先集合。枚举一个祖先作为分治中心，那么显然有

$\sum_{x\in S}(sum_{0,x}+cnt_{0,x}\times dis_{u,x})$。

容易发现会算重，原因是一个点在 $x$ 方向的子树并不会经过这个点，所以要容斥一下。设 $y$ 为枚举的 $x$ 的在 $u$ 方向上的儿子，那么答案减去

$\sum_{x\in S}(sum_{1,y}+cnt_{1,y}\times dis_{x,u})$。

时间复杂度 $O(m\log^2 n)$，瓶颈在于求 Lca 计算 $dis$。~~不过树剖求 Lca 可以看作小常数。~~ 目前最有解第二。
# Code:

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
namespace IO
{
	char buff[1<<21],*p1=buff,*p2=buff;
	char getch(){return p1==p2&&(p2=((p1=buff)+fread(buff,1,1<<21,stdin)),p1==p2)?EOF:*p1++;}
	template<typename T>void read(T &x){char ch=getch();int fl=1;x=0;while(ch>'9'||ch<'0'){if(ch=='-')fl=-1;ch=getch();}while(ch<='9'&&ch>='0'){x=x*10+ch-48;ch=getch();}x*=fl;}
	template<typename T>void read_s(T &x){x="";char ch=getch();while(ch<'a'||ch>'z')ch=getch();while(ch>='a'&&ch<='z'){x+=ch;ch=getch();}}
	template<typename T,typename ...Args>void read(T &x,Args& ...args){read(x);read(args...);}
	char obuf[1<<21],*p3=obuf;
	void putch(char ch) {if(p3-obuf<(1<<21))*p3++=ch;else fwrite(obuf,p3-obuf,1,stdout),p3=obuf,*p3++=ch;}
	char ch[100];
	template<typename T>void write(T x) {if(!x)return putch('0');if(x<0)putch('-'),x*=-1;int top=0;while(x)ch[++top]=x%10+48,x/=10;while(top)putch(ch[top]),top--;}
	template<typename T,typename ...Args>void write(T x,Args ...args) {write(x);write(args...);}
	void put(string s){for(int i=0;i<s.size();i++)putch(s[i]);}
	void flush(){fwrite(obuf,p3-obuf,1,stdout);}
}
using namespace IO;
struct node
{
	int nxt,to,val;
}e[300005];
int head[150005],cnt_edge;
void add_edge(int u,int v,int w)
{
	e[++cnt_edge].to=v;
	e[cnt_edge].val=w;
	e[cnt_edge].nxt=head[u];
	head[u]=cnt_edge;
}
int n,m;
int f[150005],siz[150005],dep[150005],son[150005],dis[150005],top[150005];
void dfs1(int u,int fa)
{
	f[u]=fa;siz[u]=1;dep[u]=dep[fa]+1;
	for(int i=head[u];i;i=e[i].nxt)
	{
		int v=e[i].to;
		if(v==fa) continue;
		dis[v]=dis[u]+e[i].val;dfs1(v,u);siz[u]+=siz[v];
		if(siz[son[u]]<siz[v]) son[u]=v;
	}
}
void dfs2(int u,int t)
{
	top[u]=t;
	if(son[u]) dfs2(son[u],t);
	for(int i=head[u];i;i=e[i].nxt)
	{
		int v=e[i].to;
		if(v==f[u]||v==son[u]) continue;
		dfs2(v,v);
	}
}
inline int lca(int x,int y)
{
	for(;top[x]!=top[y];x=f[top[x]]) if(dep[top[x]]<dep[top[y]]) swap(x,y);
	return dep[x]<dep[y]?x:y;
}
inline int calc(int x,int y){return dis[x]+dis[y]-2*dis[lca(x,y)];}
int vis[150005],mx[150005],cent,df[150005];
int sum[2][100005],cnt[2][100005];
void findcent(int u,int fa,int tot)
{
	siz[u]=1;mx[u]=0;
	for(int i=head[u];i;i=e[i].nxt)
	{
		int v=e[i].to;
		if(v==fa||vis[v]) continue;
		findcent(v,u,tot);siz[u]+=siz[v];mx[u]=max(mx[u],siz[v]);
	}
	mx[u]=max(mx[u],tot-siz[u]);
	if(mx[cent]>mx[u]) cent=u;
}
void divcent(int u,int tot)
{
	vis[u]=1;
	for(int i=head[u];i;i=e[i].nxt)
	{
		int v=e[i].to;
		if(vis[v]) continue;
		cent=0;findcent(v,u,siz[v]);
		df[cent]=u;divcent(cent,siz[v]);
	}
}
inline void change(int u)
{
	for(int x=u;x;x=df[x])
	{
		sum[0][x]+=calc(u,x);++cnt[0][x];
		if(df[x]) sum[1][x]+=calc(u,df[x]),++cnt[1][x];
	}
}
inline int query(int u)
{
	int res=0;
	for(int x=u,pre=0;x;pre=x,x=df[x])
	{
		res+=sum[0][x]+cnt[0][x]*calc(x,u);
		if(pre) res-=sum[1][pre]+cnt[1][pre]*calc(x,u);
	}
	return res;
}
signed main()
{
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	read(n,m);
	for(int i=1;i<n;i++)
	{
		int u,v,w;read(u,v,w);
		add_edge(u,v,w);add_edge(v,u,w);
	}
	dfs1(1,0);dfs2(1,1);
	mx[0]=1e9;cent=0;findcent(1,0,n);divcent(cent,n);
	int ans=0;
	change(1);
	while(m--)
	{
		int x;read(x);
		ans+=query(x);change(x);
		write(ans*2),putch('\n');
	}
	flush();
	return 0;
}
```
