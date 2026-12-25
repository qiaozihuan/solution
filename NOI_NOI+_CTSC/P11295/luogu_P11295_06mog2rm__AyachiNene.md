树剖单 $\log$ 做法。
# 思路：
容易想到维护每一个池塘能产生贡献的时间段，再做一个扫描线就行了。考虑如何维护时间段，发现时间段显然是一个前缀，对于每一个蜻蜓，去做一个链减，在用数据结构维护链上剩下的 $b_i$ 最小值及其位置，每次把用完的位置的时间更新并把这个点删掉，用线段树加树剖，精细实现（每个重链单独开一个数据结构）做到 $m\log n$。然后直接去做一个扫描线，发现相同颜色的池塘深度浅的更容易产生贡献，直接开一个类似单调栈的东西，在 dfs 过程中，如果当前池塘删除时间比栈顶大，就把多出来的部分加入贡献，用一个树状数组做区间加单点查，回溯时撤销就行了。最后复杂度 $O(m\log n)$。
# Code：

```cpp
#include<bits/stdc++.h>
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
	int nxt,to;
}e[2000005<<1];
int head[2000005],cnt_edge;
inline void add_edge(int u,int v)
{
	e[++cnt_edge].to=v;
	e[cnt_edge].nxt=head[u];
	head[u]=cnt_edge;
}
int n,m;
struct Nene
{
	struct segt{int mn,p,tag;};
	basic_string<segt>t;
 	#define ls (root<<1)
	#define rs (root<<1|1)
	#define mid (l+r>>1)
	inline void init(int s){t.resize((s<<2)+5);}
	inline void update(int root)
	{
		t[root].mn=min(t[ls].mn,t[rs].mn)+t[root].tag;
		if(t[ls].mn<t[rs].mn) t[root].p=t[ls].p;
		else t[root].p=t[rs].p;
	}
	void change(int x,int v,int p,int root,int l,int r)
	{
		if(l==r) return t[root].p=p,t[root].mn=v,void();
		if(x<=mid) change(x,v,p,ls,l,mid);
		else change(x,v,p,rs,mid+1,r);
		update(root);
	}
	void add(int x,int y,int v,int root,int l,int r)
	{
		if(l>=x&&r<=y) return t[root].mn+=v,t[root].tag+=v,void();
		if(x<=mid) add(x,y,v,ls,l,mid);
		if(y>mid) add(x,y,v,rs,mid+1,r);
		update(root);
	}
}seg[200005];
int a[200005],b[200005],c[2000005];
basic_string<int>q[200005];
int f[200005],dep[200005],son[200005],siz[200005],dfn[200005],top[200005],sz[200005],cnt;
void dfs1(int u,int fa)
{
	f[u]=fa;dep[u]=dep[fa]+1;siz[u]=1;
	for(int i=head[u];i;i=e[i].nxt)
	{
		int v=e[i].to;
		if(v==fa) continue;
		dfs1(v,u);siz[u]+=siz[v];
		if(siz[v]>siz[son[u]]) son[u]=v;
	}
}
void dfs2(int u,int t)
{
	top[u]=t;dfn[u]=++cnt;
	if(son[u]) dfs2(son[u],t);
	else sz[top[u]]=dfn[u]-dfn[top[u]]+1,seg[top[u]].init(sz[top[u]]);
	for(int i=head[u];i;i=e[i].nxt)
	{
		int v=e[i].to;
		if(v==f[u]||v==son[u]) continue;
		dfs2(v,v);
	}
	dfn[u]-=dfn[top[u]]-1;
}
int w[200005];
inline void update_path(int x,int t)
{
	while(x)
	{
		seg[top[x]].add(dfn[top[x]],dfn[x],-1,1,1,sz[top[x]]);
		while(seg[top[x]].t[1].mn<=0)
		{
			int p=seg[top[x]].t[1].p;
			if(seg[top[x]].t[1].mn==0) w[p]=t;
			seg[top[x]].change(dfn[p],1e9,p,1,1,sz[top[x]]);
		}
		x=f[top[x]];
	}
}
namespace Elaina
{
	int t[2000005];
	inline int lowbit(int x){return x&-x;}
	inline void Add(int x,int v){for(;x<=m;x+=lowbit(x))t[x]+=v;}
	inline void add(int x,int y,int v){Add(x,v);Add(y+1,-v);}
	inline int query(int x){int res=0;for(;x;x-=lowbit(x))res+=t[x];return res;}
}
basic_string<int>stk[200005];
int ans[2000005];
void dfs3(int u)
{
	int l=0;
	if(stk[b[u]].back()<w[u]) l=stk[b[u]].back()+1,Elaina::add(l,w[u],1),stk[b[u]].push_back(w[u]);
	for(int i=0;i<q[u].size();i++) ans[q[u][i]]=Elaina::query(q[u][i]);
	for(int i=head[u];i;i=e[i].nxt)
	{
		int v=e[i].to;
		if(v==f[u]) continue;
		dfs3(v);
	}
	if(l) Elaina::add(l,w[u],-1),stk[b[u]].pop_back();
}
int main()
{
//	freopen("P11295_5.in","r",stdin);
//	freopen(".out","w",stdout);
	read(n,m);
	for(int i=1;i<=n;i++) read(a[i]);
	for(int i=1;i<=n;i++) read(b[i]),stk[i].push_back(0);
	for(int i=1;i<=m;i++) read(c[i]),q[c[i]].push_back(i);
	for(int i=1;i<n;i++)
	{
		int u,v;read(u,v);
		add_edge(u,v);add_edge(v,u);
	}
	dfs1(1,0);dfs2(1,1);
	for(int i=1;i<=n;i++) seg[top[i]].change(dfn[i],a[i],i,1,1,sz[top[i]]),w[i]=a[i]?m:0;
	for(int i=1;i<=m;i++) update_path(c[i],i);
	dfs3(1);
	for(int i=1;i<=m;i++) write(ans[i]),putch(' ');
	flush();
	return 0;
}
```
