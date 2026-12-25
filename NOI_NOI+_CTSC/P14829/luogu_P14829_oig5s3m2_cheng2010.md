一下 1 类点为 $a_{l\sim r}$，2 类点为 $u$。

考虑 $q=1$ 这么办。

将 1 类点和 2 类点一起建立虚树，那么答案就是 2 类点到虚树上的根的链上的点的 $\max$（如果子树内有 2 类点的话要算上自己）

多次询问也是不难的，考虑线段树分治，对 $a$ 建立线段树，把 2 类点插入到对应区间中。

那么对于线段树上一个区间，我们将区间内的 1 类点和这个区间内插入的 2 类点建立虚树，然后遍历一点，维护当前点到虚树根的链上的可以被做为候选点的点的最大值。

具体而言，假设令 $G(x)$ 为以 $x$ 为根的子树内的 1 类点数量，现在从 $x$ 到 $v$，如果 $G(x)-G(v)>0$ 就说明 $x$ 可以贡献到 $v$ 子树内的 2 类点，然后如果 $x$ 是 2 类点，并且 $G(x)>0$，则 $x$ 可以贡献自身。

注意要 $O(1)$ 的 LCA。

直接做是 $O(n \log^2n)$ 的，瓶颈在于排序。

考虑优化，用建立虚树的单调栈做法，只用一次排序，然后这个排序是对候选点的排序，直接归并上去就好了，于是就变成了 $O(n \log n)$，目前 qoj 的次次优解，lg 上慢点 3.37s，应该还好。

:::info[卡常小建议]
快读肯定是标配，然后存询问和图用链式前向星，dfs 转 bfs。LCA 用优化的 dfn 序求 LCA，可以参考一下板子题最优解的代码。
:::

:::success[仅供参考]
```cpp
#include<bits/stdc++.h>
#define LL p<<1
#define RR p<<1|1
using namespace std;
const int N=1e6+7;
namespace Fast_IO
{
	const int BUF=1<<20;
	char rbuf[BUF],*p1=rbuf,*p2=rbuf;
	char wbuf[BUF],*p3=wbuf;
	inline char _getchar(){return (p1==p2)&&(p2=(p1=rbuf)+fread(rbuf,1,BUF,stdin),p1==p2)?EOF:*p1++;}
	inline void _putchar(char ch){*p3++=ch;if(p3-wbuf==BUF)fwrite(wbuf,1,BUF,stdout),p3=wbuf;}
	template<typename T>
	inline void read(T &x){x=0;static char ch;T fu=1;do{ch=_getchar();if(ch=='-')fu=-fu;}while(!isdigit(ch));do{x=(x<<1)+(x<<3)+(ch^48);ch=_getchar();}while(isdigit(ch));x*=fu;}
	inline void read(string &str){static char ch;str.clear();do ch=_getchar();while(ch=='\n'||ch==' '||ch=='\r'||ch=='\t');do str.push_back(ch),ch=_getchar();while(ch!='\n'&&ch!=' '&&ch!='\r'&&ch!='\t'&&ch!=EOF);}
	inline void read(char *chr){static char ch;do ch=_getchar();while(ch=='\n'||ch==' '||ch=='\r'||ch=='\t');do *chr++=ch,ch=_getchar();while(ch!='\n'&&ch!=' '&&ch!='\r'&&ch!='\t'&&ch!=EOF);*chr='\0';}
	template<typename T,typename... Args>inline void read(T &x,Args &...args){read(x),read(args...);}
	template<typename T>inline void write(T x){if(x<0)_putchar('-'),x=-x;static char stack[1<<9],*tmp;tmp=stack;do*tmp++=(x%10)^48;while(x/=10);while(tmp!=stack)_putchar(*--tmp);}
	inline void write(const char ch){_putchar(ch);}inline void write(const char *ch){while((*ch)!=0)_putchar(*ch++);}inline void write(const string str){for(char ch:str)_putchar(ch);}
	template<typename T,typename... Args>inline void write(T x,Args... args){write(x),write(args...);}inline void flush(){fwrite(wbuf,1,p3-wbuf,stdout),p3=wbuf;}struct TMP{~TMP(){flush();}}tmp;
}
using namespace Fast_IO;
struct EDGE
{
	int frm,to;
}edge[N],qs[N*20];
int cq,hq[N*20];
int a[N];
inline void addq(int x,int y)
{
	qs[++cq].to=y;
	qs[cq].frm=hq[x];
	hq[x]=cq;
}
int cnt,head[N];
inline void add(int x,int y)
{
	edge[++cnt].to=y;
	edge[cnt].frm=head[x];
	head[x]=cnt;
}
const int B=64;
struct
{
	int n0,a[N],s[N],t[N],b[N/B],f[14][N/B];
	inline int Q(int l,int r)
	{
		if(l==r)return b[l];
		int k=__lg(l^r);
		return min(f[k][l],f[k][r]);
	}
	inline int query(int l,int r)
	{
		int x=l>>6,y=r>>6;
		if(x==y)
		{
			int res=1e9;
			for(int i=l;i<=r;i++)res=min(res,a[i]);
			return res;
		}
		if(y-x==1)return min(t[l],s[r]);
		return min({t[l],s[r],Q(x+1,y-1)});
	}
	inline void build(int n)
	{
		for(int l=0;l<n;l+=B)
		{
			int r=min(l+B,n)-1;
			s[l]=a[l],t[r]=a[r];
			for(int i=l+1;i<=r;i++)s[i]=min(s[i-1],a[i]);
			for(int i=r-1;i>=l&&~i;i--)t[i]=min(t[i+1],a[i]);
		}
		n0=n>>6;
		for(int i=0;i<n0;i++)f[0][i]=b[i]=t[i*B];
		for(int i=1,j=2;j<n0;i++,j<<=1)
		{
			for(int l=0;l<n0;l+=j<<1)
			{
				int m=min(l+j,n0),r=min(l+(j<<1),n0);
				f[i][m]=b[m],f[i][m-1]=b[m-1];
				for(int k=m;k<r-1;k++)f[i][k+1]=min(f[i][k],b[k+1]);
				for(int k=m-1;k>l;k--)f[i][k-1]=min(f[i][k],b[k-1]);
			}
		}
	}
}rmq;
int n,m,q;
int qx[N];
int dfn[N];
int dep[N];
int siz[N];
int rk[N];
int ip;
inline void dfs(int x,int fa)
{
	rmq.a[ip]=dfn[fa];
	dfn[x]=++ip;
	rk[ip]=x;
	siz[x]=1;
	dep[x]=dep[fa]+1; 
	for(int i=head[x];i;i=edge[i].frm)
	{
		int v=edge[i].to;
		if(v==fa) continue;
		dfs(v,x);
		siz[x]+=siz[v];
	}
}
inline int LCA(int x,int y)
{
	if(x==y)return x;
	if((x=dfn[x])>(y=dfn[y])) swap(x,y);
	return rk[rmq.query(x,y-1)];
}
inline void update(int p,int l,int r,int L,int R,int x)
{
	if(L<=l&&r<=R)
	{
//		cout<<l<<' '<<r<<' '<<p<<' '<<x<<endl;
		addq(p,x);
		return;
	}
	int mid=(l+r)>>1;
	if(mid>=L) update(LL,l,mid,L,R,x);
	if(mid<R) update(RR,mid+1,r,L,R,x); 
}
bool vis[N];
int st[N],top,len,hs[N];
int ans[N],res[N];
bool bz[N];
int tr[N];
inline void get(int x)
{
	for(int i=head[x];i;i=edge[i].frm)
	{
		int v=edge[i].to;
		get(v);
		hs[x]+=hs[v];
	}
}
int st1[N],st2[N],l1,l2;
pair<int,int> Q[N];
int sl,sr;
inline void query(int rt)
{
	sl=sr=1;
	Q[1]={rt,0};
	while(sl<=sr)
	{
		int x=Q[sl].first,Max=Q[sl].second;sl++;
		if(bz[x])
		{
			res[x]=max(res[x],Max);
			if(hs[x])res[x]=max(res[x],x);
		}
		st1[++l1]=x;
		for(int i=head[x];i;i=edge[i].frm)
		{
			int v=edge[i].to;
			if(hs[x]-hs[v])Q[++sr]={v,max(Max,x)};
			else Q[++sr]={v,Max};
		}
	}
}
inline void solve(int p,int l,int r)
{
	int mid=(l+r)>>1;
	if(l!=r)solve(LL,l,mid),solve(RR,mid+1,r);
	if(r-l+1<=10)
	{
		sort(a+l,a+r+1,[](int x,int y)
		{
			return dfn[x]<dfn[y];
		});
		for(int i=hq[p];i;i=qs[i].frm)
		{
			int id=qs[i].to;
			int x=qx[id];
			int&rs=ans[id];
			for(int j=l;j<=r;j++)rs=max(rs,LCA(a[j],x));
		}
		return;
	}
	l2=0;
	int i1=l,i2=mid+1;
	while(i1<=mid&&i2<=r)
	{
		if(dfn[a[i1]]<=dfn[a[i2]])
			st2[++l2]=a[i1],i1++;
		else st2[++l2]=a[i2],i2++;
	}
	while(i1<=mid)st2[++l2]=a[i1],i1++;
	while(i2<=r)st2[++l2]=a[i2],i2++;
	for(int i=l;i<=r;i++) a[i]=st2[i-l+1];
	if(hq[p])
	{
		top=cnt=len=0;
		for(int i=l;i<=r;i++)hs[a[i]]=1;
		l1=0;
		for(int i=hq[p];i;i=qs[i].frm)
		{
			int id=qs[i].to;
			int x=qx[id];
			st1[++l1]=x;
			bz[x]=1;
		}
		i1=1,i2=1;
		while(i1<=l1&&i2<=l2)
		{
			if(dfn[st1[i1]]<=dfn[st2[i2]])
				tr[++len]=st1[i1],i1++;
			else tr[++len]=st2[i2],i2++;
		}
		while(i1<=l1) tr[++len]=st1[i1],i1++;
		while(i2<=l2) tr[++len]=st2[i2],i2++;
		int lln=len;len=0;
		for(int i=1;i<=lln;i++)
			if(tr[i]!=tr[i-1])
				tr[++len]=tr[i];
		st[++top]=1;
		for(int i=1;i<=len;i++)
		{
			int x=tr[i];
			if(x==1)continue;
			int lc=LCA(x,st[top]);
			if(lc!=st[top])
			{
				while(dfn[lc]<dfn[st[top-1]])
				{
					add(st[top-1],st[top]),top--;
				}
				if(dfn[lc]>dfn[st[top-1]])
				{
					add(lc,st[top]);
					st[top]=lc;
				}
				else
				{
					add(lc,st[top]);top--;
				}
			}
			st[++top]=x;
		}
		int rt=st[1];
		l1=0;
		for(int i=1;i<top;i++)add(st[i],st[i+1]);
		get(rt),query(rt);
		for(int i=hq[p];i;i=qs[i].frm)
		{
			int id=qs[i].to;
			int x=qx[id];
			ans[id]=max(ans[id],res[x]);
		}
		for(int i=1;i<=l1;i++){int x=st1[i];res[x]=hs[x]=bz[x]=head[x]=0;};
	}
}
int pd[N];
int l[N],r[N],id[N];
int main()
{
	read(n,m,q);
	for(int i=1,x,y;i<n;i++)
	{
		read(x,y);
		add(x,y),add(y,x);
	}
	dfs(1,0);
	rmq.build(n); 
	for(int i=1;i<=m;i++)
		read(a[i]);
	for(int i=1;i<=q;i++)
		read(l[i],r[i],qx[i]),id[i]=i;
	sort(id+1,id+1+q,[](int x,int y){return dfn[qx[x]]>dfn[qx[y]];});
	for(int i=1;i<=q;i++)
		update(1,1,m,l[id[i]],r[id[i]],id[i]);
	for(int i=1;i<=n;i++)head[i]=0;
	solve(1,1,m);
	for(int i=1;i<=q;i++)
		write(ans[i],'\n');
}
```
:::
