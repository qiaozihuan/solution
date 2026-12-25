CDQ 分治优化 dp。

首先是一个朴素 dp：我们设 $f_i$ 表示到 $i$ 的最大值和方案数组成的二元组，那么我们有如下转移：$f_i=\displaystyle\sum_{j=1}^{i}[\max_{j\le k\le i} c_k\le i-j+1\le \min_{j\le k\le i} d_k]f_{j-1}$。

这个是 $O(n^2)$ 的，且不好直接优化转移，考虑用 CDQ 分治来优化。

我们设 $solve(l,r)$ 表示解决了 $[l,r]$ 内的转移，考虑用 $[l,mid]$ 的 dp 值去转移到 $[mid+1,r]$。

发现最开始转移的区间 $\max$ 和 $\min$ 的条件可以通过 $mid$ 分成两个类似的条件，也就是我们要从 $j$ 转移到 $i$，就要满足：

$\displaystyle\max_{j\le k\le mid} c_k\le i-j+1\le \min_{j\le k\le mid} d_k$

和

$\displaystyle\max_{mid+1\le k\le i} c_k\le i-j+1\le \min_{mid+1\le k\le i} d_k$。

稍微对如上式子进行一下移项，就变成了：

$\displaystyle\max_{j\le k\le mid} c_k+j-1\le i\le \min_{j\le k\le mid} d_k+j-1$

和

$\displaystyle i+1-\min_{mid+1\le k\le i} d_k\le j\le i+1-\max_{mid+1\le k\le i} c_k$。

可以发现我们能分别处理这两个条件。具体地，我们对于所有的 $j\in [l,mid]$，将对应可行的 $i$ 的区间进行差分，然后扫描线，对于所有的 $i\in [mid+1,r]$，直接区间查询对应可行的 $j$ 的区间即可。这样我们就同时满足了这两个条件。

由于要区间询问，且这个二元组的加法运算不支持撤销，所以只能用线段树。

时间复杂度 $O(n\log^2n)$。


```cpp
#include<bits/stdc++.h>
using namespace std;
inline int read(){
	int x=0;bool f=0;char ch=getchar();
	while(ch<'0'||ch>'9')f^=(ch=='-'),ch=getchar();
	while('0'<=ch&&ch<='9')x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
	return f?-x:x;
}
const int Maxn=1e6+5,mod=1e9+7,inf=1e9;
int n;
struct node{
	int c,d;
}a[Maxn];
struct Node{
	int mx,cnt;
	inline Node operator+(const Node&b)const{
		if(b.mx==mx)return (Node){mx,(cnt+b.cnt)%mod};
		if(b.mx>mx)return b;return (Node){mx,cnt};
	}
}f[Maxn],t[Maxn<<2];
void build(int x,int l,int r){
	t[x]=(Node){-inf,0};if(l==r)return;
	int mid=l+r>>1;
	build(x<<1,l,mid);build(x<<1|1,mid+1,r);
}
void change(int x,int l,int r,int d,Node p){
	if(l==r)return void(t[x]=p);
	int mid=l+r>>1;
	if(mid>=d)change(x<<1,l,mid,d,p);
	else change(x<<1|1,mid+1,r,d,p);
	t[x]=t[x<<1]+t[x<<1|1];
}
Node query(int x,int l,int r,int L,int R){
	if(L<=l&&r<=R)return t[x];
	int mid=l+r>>1;
	if(mid>=L&&mid<R)return query(x<<1,l,mid,L,R)+query(x<<1|1,mid+1,r,L,R);
	if(mid>=L)return query(x<<1,l,mid,L,R);
	return query(x<<1|1,mid+1,r,L,R);
}
vector<int>g[Maxn];
int c[Maxn],d[Maxn];
void solve(int l,int r){
	if(l==r){
		if(a[l].c==1){Node tmp=f[l-1];tmp.mx++;f[l]=f[l]+tmp;}
		return;
	}
	int mid=l+r>>1;solve(l,mid);
	for(int i=l;i<=r+1;i++)g[i].clear();
	c[mid+1]=0;d[mid+1]=inf;
	for(int i=mid;i>=l;i--){
		c[i]=max(a[i].c,c[i+1]);d[i]=min(a[i].d,d[i+1]);
		int L=max(mid+1,c[i]+i-1),R=min(d[i]+i-1,r);
		if(L<=R){
			g[L].emplace_back(i);
			g[R+1].emplace_back(-i);
		}
	}
	for(int i=mid+1;i<=r+1;i++){
		for(int j:g[i]){
			if(j<0)change(1,0,n,-j,(Node){-inf,0});
			else change(1,0,n,j,f[j-1]);
		}if(i==r+1)break;
		c[i]=max(a[i].c,c[i-1]);d[i]=min(d[i-1],a[i].d);
		int L=max(l,i-d[i]+1),R=min(i-c[i]+1,mid);
		if(L<=R){Node tmp=query(1,0,n,L,R);tmp.mx++;f[i]=f[i]+tmp;}
	}solve(mid+1,r);
}
int main(){
	n=read();build(1,0,n);change(1,0,n,0,(Node){0,1});f[0]=(Node){0,1};
	for(int i=1;i<=n;i++)f[i]=(Node){-inf,0};
	for(int i=1;i<=n;i++)a[i]={read(),read()};
	solve(1,n);
	if(f[n].mx<=0)puts("NIE");
	else printf("%d %d\n",f[n].mx,f[n].cnt);
	return 0;
}


```
