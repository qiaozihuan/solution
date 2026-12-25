[题目传送门](https://www.luogu.com.cn/problem/P4477)

最近在学习莫队，于是就来刷一点题来练练手。

然后就瞪了[别人的题解](https://www.luogu.com.cn/article/a4iot2hz)瞪了很久都不是很懂为什么，所以就替这篇题解写一些 ~~解释~~ 自己的理解吧。

首先这种区间问题还是离线我们可以想到莫队，然后就是令 $A_i\gets Z-A_i$，就变成了 $B_i\le A_i$。

假设选择出来的集合为 $\{C_k\}$，现在我们试着配对。设 $f_i$ 表示集合 $\{C_k\}$ 中小于等于 $A_i$ 的数量，那么对于前 $i$ 个数来说，$\{C_k\}$ **至少**有 $i-f_i$ 个无法配对（注意这个东西不能为负数，虽然没有 Hack），所以我们应该对于所有的 $i$ 取一个 $\max$。所以我们只需要用一个线段树维护一下这个东西即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=152505,M=52505;
int inline read()
{
	int num=0,f=1;
	char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9'){num=(num<<3)+(num<<1)+(ch^48);ch=getchar();}
	return num*f;
}
int n,m,Z,q,res,L=1,R,siz;
int bel[M],a[N],pos[M],b[M],ans[M],t[N<<2],tag[N<<2];
struct data{int l,r,id;}d[M];
bool operator <(const data &A,const data &B){return bel[A.l]==bel[B.l]?(bel[A.l]&1?A.r<B.r:A.r>B.r):A.l<B.l;}
#define ls (k<<1)
#define rs (k<<1|1)
#define mid (l+r>>1)
void build(int k,int l,int r)
{
	if(l==r)return t[k]=l,void();
	build(ls,l,mid);build(rs,mid+1,r);
	t[k]=max(t[ls],t[rs]);
}
void LT(int k,int v){t[k]+=v;tag[k]+=v;}
void upd(int k,int l,int r,int ql,int qr,int v)
{
	if(ql>qr)return;
	if(ql<=l&&r<=qr)return LT(k,v);
	if(tag[k])LT(ls,tag[k]),LT(rs,tag[k]),tag[k]=0;
	if(ql<=mid)upd(ls,l,mid,ql,qr,v);
	if(qr>mid)upd(rs,mid+1,r,ql,qr,v);
	t[k]=max(t[ls],t[rs]);
}
void add(int x){upd(1,1,n,pos[x],n,-1);}
void del(int x){upd(1,1,n,pos[x],n,1);}
int main(){
	n=read();m=read();Z=read();
	for(int i=1;i<=n;i++)a[i]=Z-read();
	sort(a+1,a+1+n);build(1,1,n);
	for(int i=1;i<=m;i++)pos[i]=lower_bound(a+1,a+1+n,b[i]=read())-a;
	q=read();
	for(int i=1;i<=q;i++)d[i]=(data){read(),read(),i};
	siz=ceil(m/sqrt(q));
	for(int i=1;i<=m;i++)bel[i]=(i-1)/siz+1;
	sort(d+1,d+1+q);
	for(int i=1;i<=q;i++)
	{
		while(L>d[i].l)add(--L);
		while(R<d[i].r)add(++R);
		while(L<d[i].l)del(L++);
		while(R>d[i].r)del(R--);
		ans[d[i].id]=n-max(0,t[1]);
	}
	for(int i=1;i<=q;i++)printf("%d\n",ans[i]);
	return 0;
}
```
