## 前言
重剖题单里的，刚好我的[总结文章](https://www.luogu.com.cn/blog/Hok/cute-tree-decomposition)里把这题当做了练习题，就写篇题解吧。

对了，吐槽一句，这个题目的名称他是敏感词，这点我真的没绷住。

Update：更新了一个加强版题目的做法。
## 题意分析
首先是简要题意：

> - 每个点都有一个权值。

> - 对于每个点，把他的子树中的所有点的权值从小到大排序，记答案为权值大小乘以排名。

> - 询问每个点的答案的和。

如果没有看的很懂的话，可以看题目解释这张图：

![](https://cdn.luogu.com.cn/upload/pic/7980.png)

然后我们来考虑下怎么做。

首先考虑暴力，给每颗子树都弄个堆暴力计算，这样的复杂度是 $O(n^2\log n)$，直接原地升天。

接着考虑如何优化。

首先，从数据范围上分析，$n\le 5\times 10^5$ 这种数据，大概是 $O(n\log n)$ 或者小常 $O(n\log^2 n)$。

所以由此我们得到对于正解而言每个点应该只需要计算一次即可。

那么会想到什么？

拆分。

因为每个点都被反复计算了很多次，所以我们可以把这么多次拆出来，化为一次考虑，那就可以成功降低复杂度。

接着考虑如何拆分。

我们考虑一个抽象概念：对于点 $i$，有一个有着 $si_i$ 容量的序列（这里 $si_i$ 的意思是 $i$ 的子树大小），然后排在第 $j$ 位上的排名是 $si_i-j+1$，那么我们把一个权值为 $w$ 的点填进第 $j$ 位的时候，对答案产生的贡献即为 $(si_i-j+1)\times w$。

而对于点 $u$ 而言，就要把他填入 $1\rightarrow u$ 的路径上的每个点的序列中。

那么我们要最大化答案，显然有一种贪心的想法，就是优先把权值最大的点填进去，这样的话乘数最大，最优。

（这里如果不是太理解的话可以手模下样例，样例是按照 $3,2,5,4,1$ 的顺序计算。）

然后呢，每个点都开一个这样的序列空间显然会炸。

这个时候发现了什么呢？

我们每次填的时候，需要的只是目前这个位置的排名值而已，而且我们移动这个序列也是连续的。

也就是，我们对于点 $i$ 的序列，就可以把他排名值初始设定为 $si_i$，填一个空，排名值就 $-1$。

相当于使用一个变量完成了点 $i$ 的排名值的维护。

那么我们可以考虑把这个排名值直接作为这个点的一种权值。

因为我们操作点 $u$ 的时候，要把他填入 $1\rightarrow u$ 的路径上的每个点的序列中。

结合下上面对于答案的贡献的计算式，我们可以把上面式子中的 $w$ 提取出来。

接着申明一些定义：

- $a_i$ 代表 $i$ 这个点目前的排名值。

- $w_u$ 代表 $u$ 这个点的权值。

- $\sum_{a_i}^1$ 代表的是 $u$ 到 $1$ 的路径上所有点的排名值之和。

那么对答案的贡献式即为 $\sum_{a_i}^1\times w_u$。

贡献式成功推出来了，那只要快速算 $\sum_{a_i}^1$ 即可。

因为这是个树上连续路径的排名值和，所以考虑重链剖分+线段树维护。

然后因为序列上的点的位置已经被填了，所以要把路径上所有点的排名值 $-1$，也用重链剖分维护即可。

那最后归纳一下操作即为：

> - 先把点 $i$ 的值赋为 $si_i$。

> - 然后根据题目给出的权值大小，从大到小执行操作。

> - 对于点 $u$，用线段树求出 $1\rightarrow u$ 的路径上的点值和。

> - 然后把求出来的这个值乘上点 $u$ 的权值，累加到 $ans$ 中。

> - 然后把 $1\rightarrow u$ 的路径上的点值都 $-1$。

> - 最后输出 $ans$ 即可。

## 代码
```cpp
#include<bits/stdc++.h>
#define ls (p<<1)
#define rs (p<<1|1)
#define mid ((l+r)>>1)
#define len (t[p].r-t[p].l+1)
#define fi first
#define se second
#define mp(x,y) make_pair(x,y)
#define int long long
using namespace std;
const int N=500010,mod=1e9+7,INF=0x3f3f3f3f3f3f3f3f;
struct edge
{int v,nxt;}e[N<<1];
struct tree
{int l,r,s,lz;}t[N<<2];
int n,tot,cnt,ans;
int head[N],dfn[N],top[N],id[N],w[N];
int fa[N],son[N],si[N],dep[N];
priority_queue<pair<int,int> >q;
static char buf[1000000],*paa=buf,*pd=buf;
#define getchar() paa==pd&&(pd=(paa=buf)+fread(buf,1,1000000,stdin),paa==pd)?EOF:*paa++
inline int read(void){
    int u(0),t(1);char fc(getchar());
    while(!isdigit(fc)){if(fc=='-') t=-1;fc=getchar();}
    while(isdigit(fc)) u=(u<<1)+(u<<3)+(fc^48),fc=getchar();
    return u*t;
}
inline void print(int u)
{
	if(u<0) putchar('-'),u=-u;
	if(u>9) print(u/10);
	putchar(u%10+'0');
}
inline void add(int u,int v){e[++tot].v=v,e[tot].nxt=head[u];head[u]=tot;}
inline void dfs1(int u,int ff)
{
	fa[u]=ff,dep[u]=dep[ff]+1,si[u]=1;
	for(int i=head[u];i;i=e[i].nxt)
	{
		int v=e[i].v;
		if(v==ff) continue;
		dfs1(v,u);si[u]+=si[v];
		if(si[v]>si[son[u]]) son[u]=v;
	}
}
inline void dfs2(int u,int topf)
{
	top[u]=topf,dfn[u]=++cnt;id[cnt]=si[u];
	if(son[u]) dfs2(son[u],topf);
	for(int i=head[u];i;i=e[i].nxt)
	{
		int v=e[i].v;
		if(v==fa[u]||v==son[u]) continue;
		dfs2(v,v);
	}
}
inline void pushson(int p,int k){t[p].lz+=k;t[p].s=(t[p].s+len*k);}
inline void pushdown(int p){pushson(ls,t[p].lz),pushson(rs,t[p].lz);t[p].lz=0;}
inline void build(int p,int l,int r)
{
	t[p].l=l,t[p].r=r,t[p].s=0,t[p].lz=0;
	if(l==r){t[p].s=id[l];return;}
	build(ls,l,mid),build(rs,mid+1,r);
	t[p].s=t[ls].s+t[rs].s;
}
inline void modify(int p,int l,int r,int s,int e,int k)
{
	if(l>=s&&r<=e){pushson(p,k);return;}
	pushdown(p);
	if(mid>=s) modify(ls,l,mid,s,e,k);
	if(mid<e) modify(rs,mid+1,r,s,e,k);
	t[p].s=t[ls].s+t[rs].s;
}
inline int query(int p,int l,int r,int s,int e)
{
	if(l>=s&&r<=e) return t[p].s;
	pushdown(p);int res=0;
	if(mid>=s) res=query(ls,l,mid,s,e);
	if(mid<e) res=(res+query(rs,mid+1,r,s,e))%mod;
	return res;
}
inline int query(int x,int y)
{
	int res=0;
	while(top[x]!=top[y])
	{
		if(dep[top[x]]<dep[top[y]]) x^=y,y^=x,x^=y;
		res=(res+query(1,1,n,dfn[top[x]],dfn[x]))%mod;x=fa[top[x]];
	}
	if(dep[x]>dep[y]) x^=y,y^=x,x^=y;
	return (res+query(1,1,n,dfn[x],dfn[y]))%mod;
}
inline void modify(int x,int y,int k)
{
	while(top[x]!=top[y])
	{
		if(dep[top[x]]<dep[top[y]]) x^=y,y^=x,x^=y;
		modify(1,1,n,dfn[top[x]],dfn[x],k);
		x=fa[top[x]];
	}
	if(dep[x]>dep[y]) x^=y,y^=x,x^=y;
	modify(1,1,n,dfn[x],dfn[y],k);
}
signed main()
{
	n=read();
	for(int i=1,u,v;i<n;i++) u=read(),v=read(),add(u,v),add(v,u);
	for(int i=1;i<=n;i++) w[i]=read(),q.push(mp(w[i],i));
	dfs1(1,0),dfs2(1,1),build(1,1,n);
	while(!q.empty())
	{
		int x=q.top().fi,y=q.top().se;q.pop();
		ans=(query(1,y)%mod*x%mod+ans)%mod;
		modify(1,y,-1);
	}print(ans);
	return 0;
}
```
## 更新（24.2.2）
原本我以为，我写完这个冷门树剖题的题解就不会再与这题相见了。

结果就在今天上午的模拟赛里的 G 题就和这题基本没有区别。

只是从求最大价值变为了最小价值，并且询问每个点对总答案的贡献。

很快啊，我就开始想树剖做法了。

然后发现树剖他是通过离线合并了统计答案的过程来做的，所以无法完成每个点的询问。

这下就给我气到了，出了个原题可用树剖的题还把我最喜欢的树剖做法卡了。

于是脑子就被我扔掉了，我们考虑使用启发式合并平衡树来解决这个问题。

怎么启发式呢，考虑用重链剖分来启发式合并，因为重儿子有着子树大小至少为一半的特性。

所以我们的复杂度是有保证的，为 $O(n\log^2n)$。

这下就做完了，实现稍微有点难度，可以见代码。

这里给出的代码是我赛场的时候写的，赛场那题是多测，先读点权再读边的。

这里的傻逼作者没写 FHQ 的原因是因为不会，学过 Splay 的原因是因为学了 LCT。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=500010,mod=0x3f3f3f3f3f3f3f3f,INF=0x3f3f3f3f3f3f3f3f;
struct edge{int nxt,v;}e[N<<1];
struct node{int ch[2],si,cnt,ff,s,w;}t[N];
int n,m,tot,rt,s,Ans,cnt;
int head[N],ans[N],a[N],son[N],si[N];
vector<int> v;
static char buf[1000000],*paa=buf,*pd=buf;
#define getchar() paa==pd&&(pd=(paa=buf)+fread(buf,1,1000000,stdin),paa==pd)?EOF:*paa++
inline int read(void){
    int u(0),t(1);char fc(getchar());
    while(!isdigit(fc)){if(fc=='-') t=-1;fc=getchar();}
    while(isdigit(fc)) u=(u<<1)+(u<<3)+(fc^48),fc=getchar();
    return u*t;
}
inline void print(int u)
{
	if(u<0) putchar('-'),u=-u;
	if(u>9) print(u/10);
	putchar(u%10+'0');
}
void add(int u,int v){e[++cnt].v=v;e[cnt].nxt=head[u];head[u]=cnt;}
void update(int x)
{
	t[x].si=t[t[x].ch[0]].si+t[t[x].ch[1]].si+t[x].cnt;
	t[x].s=(t[x].w*t[x].cnt+t[t[x].ch[0]].s+t[t[x].ch[1]].s)%mod;
}
void rotate(int x)
{
	int y=t[x].ff,z=t[y].ff,k=t[y].ch[1]==x;
	t[z].ch[t[z].ch[1]==y]=x;t[x].ff=z;
	t[y].ch[k]=t[x].ch[k^1];
	t[t[x].ch[k^1]].ff=y;
	t[x].ch[k^1]=y;t[y].ff=x;
	update(y),update(x);  
}
void Splay(int x,int f)
{
	while(t[x].ff!=f)
	{
		int y=t[x].ff,z=t[y].ff;
		if(z!=f)(t[y].ch[1]==x)^(t[z].ch[1]==y)?rotate(x):rotate(y);
		rotate(x);
	}
	if(f==0) rt=x;
}
void insert(int x)
{
	int u=rt,ff=0;
	while(u&&t[u].w!=x) ff=u,u=t[u].ch[x>t[u].w];
	if(u) t[u].cnt++;
	else
	{
		u=++tot;
		if(ff) t[ff].ch[x>t[ff].w]=u;
		t[u].ch[1]=t[u].ch[0]=0;
		t[u].si=t[u].cnt=1;
		t[u].s=t[u].w=x,t[u].ff=ff;
	}
	Splay(u,0);
}
void dfs1(int x,int f)
{
	si[x]=1;
	for(int i=head[x];i;i=e[i].nxt)
	{
		int v=e[i].v;
		if(v==f) continue;
		dfs1(v,x);si[x]+=si[v];
		if(si[v]>si[son[x]]) son[x]=v;
	}
}
void ad(int x,int f)
{
	v.push_back(a[x]);
	for(int i=head[x];i;i=e[i].nxt)
	{
		int v=e[i].v;
		if(v==f||v==s) continue;
		ad(v,x);
	}
}
void dfs2(int x,int f,int opt)
{
	for(int i=head[x];i;i=e[i].nxt)
	{
		int v=e[i].v;
		if(v==f||v==son[x]) continue;
		dfs2(v,x,0);
	}
	if(son[x]) dfs2(son[x],x,1),s=son[x];
	v.clear();ans[x]=(ans[x]+ans[son[x]])%mod;ad(x,f);
	for(int i=0;i<(int)v.size();i++) insert(v[i]),ans[x]+=(((t[t[rt].ch[0]].si+t[rt].cnt)*t[rt].w%mod)+t[t[rt].ch[1]].s)%mod;
	if(!opt) 
	{
		v.clear(),rt=tot=0;
		t[0].ch[1]=t[0].ch[0]=0;
		t[0].si=t[0].cnt=0;
		t[0].s=t[0].w=0,t[0].ff=0;
	}
}
signed main()
{
	int T=read();
	while(T--)
	{
		n=read();memset(head,0,sizeof head);memset(ans,0,sizeof ans);memset(son,0,sizeof son);cnt=0;v.clear(),rt=tot=0;
		for(int i=1;i<=n;i++) a[i]=-read();
		for(int i=1,x,y;i<n;i++) x=read(),y=read(),add(x,y),add(y,x);
		dfs1(1,0);dfs2(1,0,1);
		for(int i=1;i<=n;i++) print(-ans[i]),putchar(' ');puts("");
	}
	return 0;
}
```
## 后记
虽然赛场上我是给这题写出来了，但是因为做法巨复杂，所以喜提最抽象解。

听讲课的时候我才发现，原来 G 题他有个题目条件保证为二叉树，所以可以直接上树状数组，而且正常还可以用线段树合并。

还有个傻逼赛场上写的时候没有清空重儿子数组一直 TLE 0，卡了半小时，我不说是谁啊。
