前几天才做到了类似的模拟赛题。。。

## 思路

先把表达式树建出来。

把询问离线下来从小往大扫。初始所有叶子值都是 $0$，逐渐地会变成 $1$，每个值只会被修改一次。

在表达式树上树剖线段树即可，类似动态 dp 的写法。

## code

```cpp
#include<stdio.h>
#include<algorithm>
#define N 1048576
#define M 200009
#define pr pair<int,int> 
#define lc ((i)<<1|1)
#define rc ((i)+1<<1)
using namespace std;
inline char nc()
{
	static char buf[99999],*l,*r;
	return l==r&&(r=(l=buf)+fread(buf,1,99999,stdin),l==r)?EOF:*l++;
}
inline void read(int&x)
{
	char c=nc();for(;c<'0'||'9'<c;c=nc());
	for(x=0;'0'<=c&&c<='9';x=(x<<3)+(x<<1)+(c^48),c=nc());
}
int n,m,mm,ans[M],e[N][2],st1[N],sz1,st2[N],sz2;char s[N];pr q[N+M];
int sz[N],dfn[N],now,top[N],f[N];
struct node
{
	int a[2];
	inline node operator+(const node&kkk)const
		{return(node){kkk.a[a[0]],kkk.a[a[1]]};}
}tre[N<<1];
inline void upd(int i,int l,int r,int p,node x)
{
	if(l==r){tre[i]=x;return;}
	int mid=l+r>>1;
	if(p<=mid)upd(lc,l,mid,p,x);
	else upd(rc,mid+1,r,p,x);
	tre[i]=tre[rc]+tre[lc];
}
inline node qry(int i,int l,int r,int ql,int qr)
{
	if(qr<l||r<ql)return(node){0,1};
	if(ql<=l&&r<=qr)return tre[i];
	int mid=l+r>>1;
	return qry(rc,mid+1,r,ql,qr)+qry(lc,l,mid,ql,qr);
}
inline void upd(int i)
{
	int x=qry(0,0,n-1,dfn[e[i][1]],n-1).a[0];
	if(s[i]=='&')upd(0,0,n-1,dfn[i],(node){0,x});
	if(s[i]=='^')upd(0,0,n-1,dfn[i],(node){x,x^1});
	if(s[i]=='|')upd(0,0,n-1,dfn[i],(node){x,1});
}
inline int dfs1(int i,int f)
{
	::f[i]=f;sz[i]=1;
	if('0'<=s[i]&&s[i]<='9')return 1;
	if(s[i]=='!')return sz[i]+=dfs1(e[i][0],i);
	sz[i]+=dfs1(e[i][0],i)+dfs1(e[i][1],i);
	if(sz[e[i][0]]<sz[e[i][1]])e[i][0]^=e[i][1]^=e[i][0]^=e[i][1];
	return sz[i];
}
inline void dfs2(int i,int t)
{
	dfn[i]=now++;top[i]=t;
	if('0'<=s[i]&&s[i]<='9')
	{
		int x;sscanf(s+i,"%d",&x);
		q[mm++]=(pr){x,~i};
		return;
	}
	if(s[i]=='!')
	{
		upd(0,0,n-1,dfn[i],(node){1,0});
		dfs2(e[i][0],t);
		return;
	}
	dfs2(e[i][0],t);dfs2(e[i][1],e[i][1]);upd(i);
}
main()
{
	read(n);read(m);mm=m;for(int i=0;i<n;s[i++]=nc());
	for(int i=0;i<m;++i)read(q[i].first),q[i].second=i;
	for(int i=n-1;i>=0;--i)switch(s[i])
	{
		case'[':st2[sz2++]=i+1;break;
		case'!':e[i][0]=st2[--sz2];st2[sz2++]=i;break;
		case')':st1[sz1++]=i;break;
		case'(':for(;s[st1[sz1-1]]^')';e[st1[sz1-1]][0]=st2[--sz2],
			e[st1[sz1-1]][1]=st2[--sz2],st2[sz2++]=st1[--sz1]);
			--sz1;break;
		case'&':st1[sz1++]=i;break;
		case'^':
			for(;s[st1[sz1-1]]=='&';e[st1[sz1-1]][0]=st2[--sz2],
				e[st1[sz1-1]][1]=st2[--sz2],st2[sz2++]=st1[--sz1]);
			st1[sz1++]=i;break;
		case'|':
			for(;s[st1[sz1-1]]=='&'||s[st1[sz1-1]]=='^';
				e[st1[sz1-1]][0]=st2[--sz2],
				e[st1[sz1-1]][1]=st2[--sz2],st2[sz2++]=st1[--sz1]);
			st1[sz1++]=i;break;
	}
	for(;sz1;e[st1[sz1-1]][0]=st2[--sz2],
		e[st1[sz1-1]][1]=st2[--sz2],st2[sz2++]=st1[--sz1]);
}
```
