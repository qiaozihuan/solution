不妨认为给出的序列 $a$ 是随机的。以下只考虑 $\max$，因为 $\min$ 可以类似求出。设 $n=10^5$。

考虑设 $f_{i,j}=\begin{cases}\max\limits_{k=i}^j a_i&i\le j\\0&i>j\end{cases}$。根据经典结论，对于每个 $j$，期望 $f_{i,j}$ 的连续段个数是 $O(\log j)$ 的，且可以通过单调栈求出。

将询问离线下来，维护一个序列 $x$，每次对于一个 $j$ 令 $x_i\to x_i+f_{i,j}$，这样我们维护 $x$ 的区间和就可以回答询问（计算 $r_1$ 时的区间和减去 $l_1-1$ 时的区间和）了。

我们有 $O(n\log n)$ 次区间加与 $q$ 次区间求和，可以使用分块维护，时间复杂度 $O(n\log n+q\sqrt n)$。

```cpp
#include <bits/stdc++.h>
#define rep(i,n) for(int i=0,del##i##verme=int(n);i<del##i##verme;++i)
#define rep1(i,n) for(int i=1,parano##i##a=int(n);i<=parano##i##a;++i)
#define pb push_back
typedef long long ll;
typedef unsigned long long ull;
using namespace std;
const int N=100000;
const int B=318;
struct segtree{
	ull s[N/B+15];
	ull t[N/B+15];
	ull f[N+15];
	int bl[N+15];
	int bg[N/B+15],ed[N/B+15];
	int c;
	void init()
	{
		bl[0]=0;
		rep1(i,N)
		{
			bl[i]=(i-1)/B+1;
			if(bl[i-1]!=bl[i]) bg[bl[i]]=i;
			ed[bl[i]]=i;
			f[i]=0;
		}
		c=bl[N];
		rep1(i,c) s[i]=t[i]=0;
	}
	void add(int r,ull v)
	{
		s[bl[r]-1]+=v;
		f[r]+=v;t[bl[r]]+=ull(r-bg[bl[r]]+1)*v;
	}
	ull query(int r)
	{
		ull result=0;ll cur=0;
		for(int i=c;i>bl[r];--i)
		{
			cur+=s[i];
			result+=cur*ull(ed[i]-bg[i]+1)+t[i];
		}
		cur+=s[bl[r]];
		for(int i=ed[bl[r]];i>=r;--i)
		{
			result+=(cur+=f[i]);
		}
		return result;
	}
	void add(int l,int r,ull v)
	{
		add(r,v);
		if(l>1)add(l-1,-v);
	}
	ull query(int l,int r)
	{
		if(r==N) return query(l);
		return query(l)-query(r+1);
	}
};
segtree seg;
ll a[N+15];
ll c1=1,c2=1;
int t;
int x[40005],y[40005],z[40005],w[40005];
ll mx[40005],mn[40005];
vector<int> P[N+15],Q[N+15];
int p[N+15],c;
int total;
int main()
{
	ios_base::sync_with_stdio(false);
	cin.tie(0);
	cin>>t;
	rep(i,t)
	{
		cin>>x[i]>>y[i]>>z[i]>>w[i];
		Q[w[i]].pb(i);P[z[i]].pb(i);
	}
	a[0]=1145141919810;
	rep1(i,N)
	{
		c1=c1*1023%1000000000;c2=c2*1025%1000000000;
		a[i]=c1^c2; 
	}
	seg.init();p[c=0]=0;
	rep1(i,N)
	{
		for(int q:P[i]) mx[q]-=seg.query(x[q],y[q]);
		while(a[i]>=a[p[c]]) --c;
		p[++c]=i;
		rep1(j,c) seg.add(p[j-1]+1,p[j],ull(a[p[j]]));
		for(int q:Q[i]) mx[q]+=seg.query(x[q],y[q]);
	}
	a[0]=-1145141919810;p[c=0]=0;seg.init();
	rep1(i,N)
	{
		for(int q:P[i]) mn[q]-=seg.query(x[q],y[q]);
		while(a[i]<=a[p[c]]) --c;
		p[++c]=i;
		rep1(j,c) seg.add(p[j-1]+1,p[j],ull(a[p[j]]));
		for(int q:Q[i]) mn[q]+=seg.query(x[q],y[q]);
	}
	rep(i,t)
	{
		cout<<mx[i]-mn[i]<<'\n';
	}
	return 0;
}
```
