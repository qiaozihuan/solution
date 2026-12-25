这是一道好题，让我更深刻的学习了线段树二分（雾）。

首先考虑如何能确定一个位置的值，容易想到通过前缀和 $s_i-s_{i-1}$ 来确定 $b_i$ 的值，但这不一定最优，所以我们想办法用最优的代价来求前缀和。一个位置的前缀和，除了直接询问 $(1,i)$，还可以询问 $(1,x) (i,x)$ 或 $(1,x) (x,i)$，于是想到通过建边来刻画。具体的一次询问可以描述为 $l-1$ 向 $r$ 连一条边权为区间 $\gcd$ 的边，最终要求的即为 $0 \sim n$ 的最小生成树。

直接做是不好做的，分析一下性质，我们注意到对于一个点，他连接的点与他越远，区间 $\gcd$ 单调不升，所以一个点 $u$ 只会与 $0$ 或 $n$ 连边，而且 $0$ 和 $n$ 间必有一条边。

考虑加入修改怎么做，基于前后缀 $\gcd$ 随前后缀的变长不升的性质，一定存在一个位置 $p$ 使得从 $0$ 到 $p-1$ 的点都连接 $n$，$p$ 到 $n$ 的点都连接 $0$，考虑用线段树二分出这个位置，时间复杂度为 $O(\log n \log V)$。而对于一段区间，求前后缀 $\gcd$ 的和有一个经典结论，$\gcd$ 只会改变 $O(\log V)$ 次，直接线段树二分的话是 $O(\log n \log V)$ 的。

线段树上传贡献的复杂度均摊是 $O(\log V)$ 的，假设取 $\gcd$ 的数为 $x$，而 $\gcd$ 进行一次递归，$x$ 至少少一半，而当 $x=1$，$\gcd$ 是 $O(1)$ 的，所以一次线段树二分，总共的 $\gcd$ 递归次数是 $O(\log V)$ 的，时间复杂度即 $O(\log V (\log n + \log V))$。

具体实现时，将计算贡献与二分一起进行。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define maxn 100005
#define ll long long
#define frp freopen
#define fio(in,out) frp(in,"r",stdin),frp(out,"w",stdout)
inline void bug(){cout<<endl;}
template<typename TS,typename ... T>
inline void bug(TS p,T ... x){cout<<p<<" ";bug(x...);}
template<class T=int>
inline T read()
{
	T res=0,f=1;char c;
	for(;(c=getchar())<'0' || c>'9';c=='-'?f=-f:0);
	while(c>='0' && c<='9')res=(res<<3)+(res<<1)+(c^48),c=getchar();
	return res*f;
}
int n,q,a[maxn],tr[maxn<<2];
void build(int l,int r,int o){
	if(l==r){tr[o]=a[l];return;}
	int mid=l+r>>1;
	build(l,mid,o<<1),build(mid+1,r,o<<1|1);
	tr[o]=__gcd(tr[o<<1],tr[o<<1|1]);
}
void modify(int l,int r,int o,int i,int x){
	if(l==r){tr[o]=x;return;}
	int mid=l+r>>1;
	if(i<=mid)modify(l,mid,o<<1,i,x);
	else modify(mid+1,r,o<<1|1,i,x);
	tr[o]=__gcd(tr[o<<1],tr[o<<1|1]);
}
//找到分界点 [... |p ...]
int find(int l,int r,int o,int a,int b){
	if(l==r)return l;
	int mid=l+r>>1,x=__gcd(a,tr[o<<1]),y=__gcd(b,tr[o<<1|1]);
	if(x<=y)return find(l,mid,o<<1,a,y);
	return find(mid+1,r,o<<1|1,x,b); 
}
//左半边贡献 
ll cal1(int l,int r,int o,int i,int v){
	if(l==r)return __gcd(v,tr[o]);
	int mid=l+r>>1,a=__gcd(v,tr[o<<1|1]),b=__gcd(a,tr[o<<1]);ll ret=0;
	if(i<=mid)return cal1(l,mid,o<<1,i,a);
	if(a==b)ret+=1ll*(mid-l+1)*a;
	else ret+=cal1(l,mid,o<<1,i,a);
	return ret+cal1(mid+1,r,o<<1|1,i,v);
}
ll cal2(int l,int r,int o,int i,int v){
	if(l==r)return __gcd(v,tr[o]);
	int mid=l+r>>1,a=__gcd(v,tr[o<<1]),b=__gcd(a,tr[o<<1|1]);ll ret=0;
	if(mid<i)return cal2(mid+1,r,o<<1|1,i,a);
	if(a==b)ret+=1ll*(r-mid)*a;
	else ret+=cal2(mid+1,r,o<<1|1,i,a);
	return ret+cal2(l,mid,o<<1,i,v);
}
ll solve(){
	int p=find(1,n,1,0,0);
	printf("%lld\n",cal1(1,n,1,p,0)+cal2(1,n,1,p,0)-tr[1]);
}
int main()
{
	int i,x;
//	fio("P12579_14.in","ans.out");
	n=read(),q=read();
	for(i=1;i<=n;++i)a[i]=read();
	build(1,n,1);
	solve();
	while(q--){
		i=read(),x=read(),modify(1,n,1,i,x);
		solve();
	}
	return 0;
}
```
