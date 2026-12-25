~~题目理解难度大于做法难度。~~
# 思路：
看到一个是子树查和链查，还有单点改，想到用树剖。发现 $m$ 很小，如果只有子树查，就是一个树上背包，每次合并的时间复杂度为 $m^2$。容易想到把这个上线段树，每个区间记一个数组 $f$，$f_i$ 表示区间内，用的人数为 $i$ 的最大收益，合并两个区间直接 $m^2$ 暴力合并就行。现在再加上链上的答案，由于只能选一个，所以线段树上再开一个 $g$，$g_i$ 表示区间内，在一个点上放 $i$ 个的最大值。答案就是把子树的 $f$ 和链上的 $g$ 合并一下就行了。
# Code：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
namespace IO
{
	char buff[1<<21],*p1=buff,*p2=buff;
	char getch(){return p1==p2&&(p2=((p1=buff)+fread(buff,1,1<<21,stdin)),p1==p2)?EOF:*p1++;}
	template<typename T>void read(T &x){char ch=getch();int fl=1;x=0;while(ch>'9'||ch<'0'){if(ch=='-')fl=-1;ch=getch();}while(ch<='9'&&ch>='0'){x=x*10+ch-48;ch=getch();}x*=fl;}
	template<typename T>void read_s(T &x){char ch=getch();while(ch<'a'||ch>'z')ch=getch();while(ch>='a'&&ch<='z'){x+=ch;ch=getch();}}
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
int A,B,Q;
const int X=1<<16,Y=(1ll<<31)-1;
inline int getint()
{
	A=((A^B)+(B/X)+(B*X))&Y;
	B=((A^B)+(A/X)+(A*X))&Y;
	return (A^B)%Q;
}
struct node
{
	int nxt,to;
}e[114514];
int head[114514],cnt_edge;
void add_edge(int u,int v)
{
	e[++cnt_edge].to=v;
	e[cnt_edge].nxt=head[u];
	head[u]=cnt_edge;
}
int n,m,q;
namespace Nene
{
	struct segt
	{
		int f[55],mx[55];
		inline segt(){memset(f,0,sizeof f);memset(mx,0,sizeof mx);}
		inline segt operator+(const segt &a)const
		{
			segt res;
			for(int i=0;i<=m;i++)
				for(int j=0;i+j<=m;j++) res.f[i+j]=max(res.f[i+j],f[i]+a.f[j]);
			for(int i=0;i<=m;i++) res.mx[i]=max(mx[i],a.mx[i]);
			return res;
		}
	}t[20005<<2];
	int w[20005][55];
	#define ls (root<<1)
	#define rs (root<<1|1)
	#define mid (l+r>>1)
	void insert(int x,int root=1,int l=1,int r=n)
	{
		if(l==r)
		{
			for(int i=1;i<=m;i++) t[root].f[i]=t[root].mx[i]=w[l][i];
			return;
		}
		if(x<=mid) insert(x,ls,l,mid);
		else insert(x,rs,mid+1,r);
		t[root]=t[ls]+t[rs];
	}
	segt query(int x,int y,int root=1,int l=1,int r=n)
	{
		if(l>=x&&r<=y) return t[root];
		if(y<=mid) return query(x,y,ls,l,mid);
		if(x>mid) return query(x,y,rs,mid+1,r);
		return query(x,y,ls,l,mid)+query(x,y,rs,mid+1,r);
	}
}using namespace Nene;
int f[114514],siz[114514],son[114514],dep[114514],top[114514],dfn[114514],cnt;
void dfs1(int u)
{
	siz[u]=1;dep[u]=dep[f[u]]+1;
	for(int i=head[u];i;i=e[i].nxt)
	{
		int v=e[i].to;
		if(v==f[u]) continue;
		dfs1(v);
		siz[u]+=siz[v];
		if(siz[son[u]]<siz[v]) son[u]=v;
	}
}
void dfs2(int u,int t)
{
	top[u]=t;dfn[u]=++cnt;
	if(son[u]) dfs2(son[u],t);
	for(int i=head[u];i;i=e[i].nxt)
	{
		int v=e[i].to;
		if(v==f[u]||v==son[u]) continue;
		dfs2(v,v);
	}
}
inline segt query_path(int x,int y)
{
	segt res;
	while(top[x]!=top[y])
	{
		if(dep[top[x]]<dep[top[y]]) swap(x,y);
		res=res+query(dfn[top[x]],dfn[x]);
		x=f[top[x]];
	}
	if(dfn[x]>dfn[y]) swap(x,y);
	res=res+query(dfn[x],dfn[y]);
	return res;
}
signed main()
{
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	read(n,m,A,B,Q);
	for(int i=2;i<=n;i++) read(f[i]),add_edge(f[i],i);
	dfs1(1);dfs2(1,1);
	for(int i=1;i<=n;i++)
	{
		for(int j=1;j<=m;j++) w[dfn[i]][j]=getint();
		sort(w[dfn[i]]+1,w[dfn[i]]+m+1);
	}
	for(int i=1;i<=n;i++) insert(dfn[i]);
	read(q);
	while(q--)
	{
		int op,u,v;read(op,u);
		if(op==0)
		{
			for(int i=1;i<=m;i++) w[dfn[u]][i]=getint();
			sort(w[dfn[u]]+1,w[dfn[u]]+m+1);
			insert(dfn[u]);
		}
		else
		{
			read(v);
			segt ress=query(dfn[u],dfn[u]+siz[u]-1),resf;
			if(u!=v) resf=query_path(f[u],v);
			segt ans;
			for(int i=0;i<=m;i++)
				for(int j=0;j+i<=m;j++) ans.f[i+j]=max(ans.f[i+j],ress.f[i]+resf.mx[j]);
			write(ans.f[m]),putch('\n');
		}
	}
	flush();
	return 0;
}
```
