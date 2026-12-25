## 前言

模拟赛遇到了这道题精神一百分但是没写出来，写篇题解纪念一下。

## 思路

考虑用动态开点线段树维护矩阵。$1$ 操作和 $3$ 操作都是板中板，$4$ 操作直接交换对应的儿子即可。

考虑如何做 $2$ 操作。发现原来的条件可以转化为：$\forall i\in[l+f+1,r],a_{x,i}-a_{x,i-1}\equiv a_{x,i-1}-a_{x,i-f-1}\pmod p$，并且 $a_{x,l+f}\equiv \displaystyle\sum_{i=l}^{l+f-1} a_{x,i}$。

第二个条件直接判，就不说了。

第一个条件使用哈希判断。众所周知哈希是具有可减性的（就是两个序列相减得到的哈希值与两个序列的哈希值之差相等）。用线段树维护一下即可。

时间复杂度 $O(n\log n)$，注意特判 $l+f=r$ 的情况。

## 代码

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

template<typename T> inline void read(T &x)
{
	x = 0;
	T f = 1;char ch = getchar();
	while(ch<'0'||ch>'9')
	{
		if(ch=='-')
		{
			f = -1,ch = getchar();
			break;
		}
		ch = getchar();
	}
	while(ch>='0'&&ch<='9')
		x = (x<<3)+(x<<1)+ch-48,ch = getchar();
	x*=f;
}
template<typename T = int> inline T read()
{
	T x;read(x);return x;
}
template<typename T> void write(T x)
{
    if(x<0) x = -x,putchar('-');
    if(x>9) write(x/10);
    putchar(x%10+48);
}
template<typename T> inline void writen(T x)
{
    write(x);
    putchar(10);
}
const int N = 5e5+5,base = 1145141;
int n,m,mod,a[N],q;
int pw[N],s[N];
struct node{
	int sum,hs,ls,rs,tag;
}t[N*10*4];
inline void pushup(int k,int len)
{
	t[k].sum = (t[t[k].ls].sum+t[t[k].rs].sum)%mod;
	t[k].hs = (t[t[k].ls].hs+pw[len]*t[t[k].rs].hs)%mod;
}
inline void add(int k,int l,int r,int v)
{
	int len = r-l+1;
	(t[k].sum+=len*v)%=mod;
	(t[k].hs+=s[len-1]*v)%=mod;
	(t[k].tag+=v)%=mod;
}
inline void down(int k,int l,int r,int mid)
{
	if(!t[k].tag) return;
	add(t[k].ls,l,mid,t[k].tag),add(t[k].rs,mid+1,r,t[k].tag);
	t[k].tag = 0;
}
int cnt,rt[11];
void build(int &k,int l,int r)
{
	k = ++cnt;
	if(l==r) return t[k].sum = t[k].hs = a[l],void();
	int mid = (l+r)/2;
	build(t[k].ls,l,mid),build(t[k].rs,mid+1,r);
	pushup(k,mid-l+1);
}
void change(int k,int l,int r,int x,int y,int v)
{
	if(l>y||r<x) return;
	if(l>=x&&r<=y) return add(k,l,r,v);
	int mid = (l+r)/2;
	down(k,l,r,mid);
	change(t[k].ls,l,mid,x,y,v),change(t[k].rs,mid+1,r,x,y,v);
	pushup(k,mid-l+1);
}
void swap(int &rt1,int &rt2,int l,int r,int x,int y)
{
	if(l>y||r<x) return;
	if(l>=x&&r<=y) return swap(rt1,rt2);
	int mid = (l+r)/2;
	down(rt1,l,r,mid),down(rt2,l,r,mid);
	swap(t[rt1].ls,t[rt2].ls,l,mid,x,y),swap(t[rt1].rs,t[rt2].rs,mid+1,r,x,y);
	pushup(rt1,mid-l+1),pushup(rt2,mid-l+1);
}
int asksum(int k,int l,int r,int x,int y)
{
	if(l>y||r<x) return 0;
	if(l>=x&&r<=y) return t[k].sum;
	int mid = (l+r)/2;
	down(k,l,r,mid);
	return (asksum(t[k].ls,l,mid,x,y)+asksum(t[k].rs,mid+1,r,x,y))%mod;
}
int askhs(int k,int l,int r,int x,int y)
{
	if(l>=x&&r<=y) return t[k].hs;
	int mid = (l+r)/2;
	down(k,l,r,mid);
	if(x<=mid&&mid<y) return (askhs(t[k].ls,l,mid,x,y)+pw[mid-max(l,x)+1]*askhs(t[k].rs,mid+1,r,x,y))%mod;
	if(x<=mid) return askhs(t[k].ls,l,mid,x,y);
	return askhs(t[k].rs,mid+1,r,x,y);
}
signed main()
{
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	read(n),read(m),read(q),read(mod);
	pw[0] = s[0] = 1;
	for(int i = 1;i<=n;i++)
		pw[i] = pw[i-1]*base%mod,s[i] = (s[i-1]+pw[i])%mod;
	for(int i = 1;i<=m;i++)
	{
		for(int j = 1;j<=n;j++)
			read(a[j]);
		build(rt[i],1,n);
	}
	while(q--)
	{
		int op,x,y,l,r,v;
		read(op),read(x);
		if(op==1) read(l),read(r),writen(asksum(rt[x],1,n,l,r));
		else if(op==2)
		{
			read(l),read(r),read(v);
            bool ans = (asksum(rt[x],1,n,l+v,l+v)==asksum(rt[x],1,n,l,l+v-1));
            if(ans&&l+v<r)
			{
                int s1 = askhs(rt[x],1,n,l+v+1,r),s2 = askhs(rt[x],1,n,l+v,r-1),s3 = askhs(rt[x],1,n,l,r-v-1);
                if((s1+mod-s2)%mod!=(s2+mod-s3)%mod) ans = 0;
            }
            if(ans) puts("where is self?");
            else puts("infinity loop!");
		}
		else if(op==3) read(l),read(r),read(v),change(rt[x],1,n,l,r,v);
		else read(y),read(l),read(r),swap(rt[x],rt[y],1,n,l,r);
	}
	return 0;
}
```
