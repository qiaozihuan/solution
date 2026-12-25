简单题。
# 思路：
首先题目本质上就是问改变黑点点集的 lca 要删几个点。然后就很简单了，设所有黑点的 lca 为 $p$，显然是把 $p$ 所有儿子的子树中的黑点删得只存在于一个子树中。要让这个值尽量小，等价于保留一个黑点数最多的子树。现在问题转化为维护点集的 lca 和每个点儿子中黑点数最多的子树。对于第一个问题直接拿堆维护 dfn 最大最小点即可。第二个问题很典，可以用树链剖分维护轻链或者直接 lct。我写的树链剖分维护轻链，因为复杂度是一样的。具体的，每个点开个堆，拿树状数组维护子树和，每次更新一个点就一直跳链，每次改链顶的父亲的堆即可。时间复杂度 $O(n\log^2n)$。
# Code：

```cpp
#include<bits/stdc++.h>
using namespace std;
namespace IO
{
	char buff[1<<21],*p1=buff,*p2=buff;
	char getch(){return p1==p2&&(p2=((p1=buff)+fread(buff,1,1<<21,stdin)),p1==p2)?EOF:*p1++;}
	template<typename T>void read(T &x){char ch=getch();int fl=1;x=0;while(ch>'9'||ch<'0'){if(ch=='-')fl=-1;ch=getch();}while(ch<='9'&&ch>='0'){x=x*10+ch-48;ch=getch();}x*=fl;}
	template<typename T>void read_s(T &x){x="";char ch=getch();while(!(ch>='a'&&ch<='z')&&!(ch>='A'&&ch<='Z'))ch=getch();while((ch>='a'&&ch<='z')||(ch>='A'&&ch<='Z')){x+=ch;ch=getch();}}
	template<typename T,typename ...Args>void read(T &x,Args& ...args){read(x);read(args...);}
	char obuf[1<<21],*p3=obuf;
	void putch(char ch) {if(p3-obuf<(1<<21))*p3++=ch;else fwrite(obuf,p3-obuf,1,stdout),p3=obuf,*p3++=ch;}
	char ch[100];
	template<typename T>void write(T x) {if(!x)return putch('0');if(x<0)putch('-'),x*=-1;int top=0;while(x)ch[++top]=x%10+48,x/=10;while(top)putch(ch[top]),top--;}
	template<typename T,typename ...Args>void write(T x,Args ...args) {write(x);putch(' ');write(args...);}
	void put(string s){for(int i=0;i<s.size();i++)putch(s[i]);}
	void flush(){fwrite(obuf,p3-obuf,1,stdout);}
}
using namespace IO;
struct node
{
	int nxt,to;
}e[200005<<1];
int head[200005],cnt_edge;
inline void add_edge(int u,int v)
{
	e[++cnt_edge].to=v;
	e[cnt_edge].nxt=head[u];
	head[u]=cnt_edge;
}
int n,m;
namespace Saki
{
	int t[200005];
	inline int lowbit(int x){return x&-x;}
	inline void add(int x,int v){for(;x<=n;x+=lowbit(x))t[x]+=v;}
	inline int Query(int x){int res=0;for(;x;x-=lowbit(x))res+=t[x];return res;}
	inline int query(int x,int y){return Query(y)-Query(x-1);}
}using namespace Saki;
struct Soyo
{
	priority_queue<int>q,p;
	inline void insert(int x){q.push(x);}
	inline void del(int x){p.push(x);}
	inline int query()
	{
		while(p.size()&&p.top()==q.top()) q.pop(),p.pop();
		return q.top();
	}
}heap[200005];
int f[200005],dep[200005],siz[200005],son[200005],dfn[200005],top[200005],cnt,id[200005];
void dfs1(int u,int fa)
{
	f[u]=fa;siz[u]=1;dep[u]=dep[fa]+1;
	for(int i=head[u];i;i=e[i].nxt)
	{
		int v=e[i].to;
		if(v==fa) continue;
		dfs1(v,u);siz[u]+=siz[v];
		if(siz[son[u]]<siz[v]) son[u]=v; 
	}
}
void dfs2(int u,int t)
{
	heap[u].insert(0);
	top[u]=t;dfn[u]=++cnt;id[cnt]=u;
	if(son[u]) dfs2(son[u],t);
	for(int i=head[u];i;i=e[i].nxt)
	{
		int v=e[i].to;
		if(v==f[u]||v==son[u]) continue;
		heap[u].insert(0);
		dfs2(v,v);
	}
}
int a[200005];
inline void update(int p,int op)
{
	while(f[top[p]])
	{
		if(op) heap[f[top[p]]].insert(query(dfn[top[p]],dfn[top[p]]+siz[top[p]]-1));
		else heap[f[top[p]]].del(query(dfn[top[p]],dfn[top[p]]+siz[top[p]]-1));
		p=f[top[p]];
	}
}
set<int>s;
inline int lca(int x,int y)
{
	while(top[x]!=top[y])
	{
		if(dep[top[x]]<dep[top[y]]) swap(x,y);
		x=f[top[x]];
	}
	return dep[x]<dep[y]?x:y;
}
int main()
{
//	freopen("1.in","r",stdin);
//	freopen("1.out","w",stdout);
	read(n,m);
	for(int i=1;i<n;i++)
	{
		int u,v;read(u,v);
		add_edge(u,v);add_edge(v,u);
	}
	dfs1(1,0);dfs2(1,1);
	while(m--)
	{
		string op;int x,w;
		read_s(op);read(x);
		if(op=="Real") w=1;else w=0;
		if(a[x]!=w)
		{
			if(a[x]) s.erase(dfn[x]);
			else s.insert(dfn[x]);
			update(x,0);add(dfn[x],w-a[x]);update(x,1);
			a[x]=w;
		}
		if(!s.size()){write(0),putch('\n');continue;}
		int p=lca(id[*s.begin()],id[*(--s.end())]);
		int mx=heap[p].query();
		if(son[p]) mx=max(mx,query(dfn[son[p]],dfn[son[p]]+siz[son[p]]-1));
		write(query(dfn[p],dfn[p]+siz[p]-1)-mx),putch('\n');
	}
	flush();
	return 0;
}
```
