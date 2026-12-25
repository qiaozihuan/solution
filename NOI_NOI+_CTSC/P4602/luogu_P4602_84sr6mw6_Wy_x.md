[P4602 [CTSC2018] 混合果汁](https://www.luogu.com.cn/problem/P4602)

很好的一道题。

发现题目给出的限制很多。

我们仍考虑使用整体二分求解。

整体二分答案的美味度。假设当前答案值域 $[L,R]$。

美味度 $\in [mid+1,R]$ 的那些果汁加进一个 ds 里。

然后查可行性可以转化为这个 ds 里前 $k$ 小的值的和（最小花费），设为 $c$，与这个人最多可以花的钱，设为 $w$，做一个比较，如果 $w\ge c$，那么这个询问的答案 $\in [mid+1,R]$。反之 $\in [L,mid]$。这样我们就将操作答案分为两部分，可以递归求解。

这个 ds 显然可以是权值线段树，每个节点记录所管辖区间的果汁总个数和总价钱，查询时直接二分即可。

发现在当前 ds 中的果汁的美味度其实是 $[mid+1,R] \cup [R+1,+\infty]$，因为后者也可以带来贡献。

那么我们修正一下整体二分过程，遍历完当前 $[ql,qr]$ 的所有操作后，不执行线段树删除操作，直接递归求解答案值域在 $[L,mid]$ 的那些操作，结束后再撤销当前 $[ql,qr]$ 对线段树的所有操作，然后递归求解答案值域在 $[mid+1,R]$ 的那些操作。

注意无解时线段树边界情况。

时间复杂度 $O(n \log n \log V)$，可以极限通过本题。可以离散化果汁的美味度，时间复杂度可以降为 $O(n \log^2 n)$

```cpp
#include<bits/stdc++.h>
#define int long long

using namespace std;

const int Size=(1<<20)+1;
char buf[Size],*p1=buf,*p2=buf;
char buffer[Size];
int op1=-1;
const int op2=Size-1;
#define getchar()                                                              \
(tt == ss && (tt=(ss=In)+fread(In, 1, 1 << 20, stdin), ss == tt)     \
	? EOF                                                                 \
	: *ss++)
char In[1<<20],*ss=In,*tt=In;
inline int read()
{
	int x=0,c=getchar(),f=0;
	for(;c>'9'||c<'0';f=c=='-',c=getchar());
	for(;c>='0'&&c<='9';c=getchar())
		x=(x<<1)+(x<<3)+(c^48);
	return f?-x:x;
}
inline void write(int x)
{
	if(x<0) x=-x,putchar('-');
	if(x>9)  write(x/10);
	putchar(x%10+'0');
}

const int N=1e5+5;
int n,m;

struct Node{
	// op, a, b, c, id
	// 0, d, p, l, 0
	// 1, g, L, 0, id
	int op,a,b,c,id;
}a[N<<1],a1[N<<1],a2[N<<1];
int ans[N];
int tot;

const int MINN=-1,MAXN=1e18+1;
struct Tr{
	int cnt,sum,lp,rp;
}t[N*64];
int root;

void pushup(int p)
{
	t[p].cnt=t[t[p].lp].cnt+t[t[p].rp].cnt;
	t[p].sum=t[t[p].lp].sum+t[t[p].rp].sum;
}

void add(int l,int r,int x,int k,int &p)
{
	if(!p) p=++tot;
	if(l==r)
	{
		t[p].cnt+=k;
		t[p].sum+=k*x;
		return;
	}
	int mid=(l+r)>>1;
	if(x<=mid) add(l,mid,x,k,t[p].lp);
	else add(mid+1,r,x,k,t[p].rp);
	pushup(p);
}

int query_kth(int l,int r,int k,int p)
{
	if(l==r) return l==MAXN?MAXN+1:k*l;
	int ans=0,mid=(l+r)>>1;
	if(t[t[p].lp].cnt>=k) return query_kth(l,mid,k,t[p].lp);
	return t[t[p].lp].sum+query_kth(mid+1,r,k-t[t[p].lp].cnt,t[p].rp);
}

void solve(int ql,int qr,int L,int R)
{
	if(ql>qr||L>R) return;
	if(L==R)
	{
		for(int i=ql;i<=qr;i++) if(a[i].op) ans[a[i].id]=L;
		return;
	}
	int mid=(L+R)>>1,cnt1=0,cnt2=0;

	for(int i=ql;i<=qr;i++)
	{
		if(!a[i].op)
		{
			if(a[i].a>mid) a2[++cnt2]=a[i],add(MINN,MAXN,a[i].b,a[i].c,root);
			else a1[++cnt1]=a[i];
		}	
		else
		{
			int nw=query_kth(MINN,MAXN,a[i].b,root);
			if(nw>a[i].a) a1[++cnt1]=a[i];
			else a2[++cnt2]=a[i];
		}	
	}
	for(int i=1;i<=cnt1;i++) a[ql+i-1]=a1[i];
	for(int i=1;i<=cnt2;i++) a[ql+cnt1+i-1]=a2[i];
	solve(ql,ql+cnt1-1,L,mid);
	for(int i=ql;i<=qr;i++) if(!a[i].op&&a[i].a>mid) add(MINN,MAXN,a[i].b,-a[i].c,root);
	solve(ql+cnt1,qr,mid+1,R);
}

signed main()
{
	// #ifndef ONLINE_JUDGE
	// freopen("P4602.in","r",stdin);
	// freopen("P4602.out","w",stdout);
	// #endif
	//mt19937_64 myrand(time(0));
	
	n=read();
	m=read();
	for(int i=1;i<=n;i++)
	{
		int d=read(),p=read(),l=read();
		a[++tot]={0,d,p,l,0};
	}
	for(int i=1;i<=m;i++)
	{
		int g=read(),l=read();
		a[++tot]={1,g,l,0,i};
	}
	int nww=tot;
	tot=0;
	add(MINN,MAXN,MAXN,1,root);
	solve(1,nww,-1,1e18+1);
	
	for(int i=1;i<=m;i++) write(ans[i]),putchar('\n');
	return 0;
}
```
