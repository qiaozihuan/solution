首先可以发现，一个点收集多次法力，就相当于只在最后一次取走所有法力，所以我们可以规定每个点只收集一次。

于是我们可以假设经过的路径（按顺序）为 $a_1,a_2,\cdots,a_k$。显然每两个点之间都会走最短路，于是设 $d_{i,j}$ 表示 $i$ 点和 $j$ 点的最短路。设出路径后，考虑计算最优行走方案：显然每个点都会尽量晚经过，于是可以表达为：

$$\sum\limits_{i=1}^kf_{a_i}\times\left(s-\sum\limits_{j=i}^{k-1}d_{a_j,a_{j+1}}\right)$$

整理一下：

$$s\times\sum\limits_{i=1}^kf_{a_i}-\sum\limits_{i=1}^kf_{a_i}\sum\limits_{j=i}^{k-1}d_{a_j,a_{j+1}}$$

这是一个直线方程的形式（$\sum\limits_{i=1}^kf_{a_i}$ 为斜率，后面的为截距，$s$ 就是变量 $x$），我们可以预先存储所有直线，每次询问就是所有直线在 $x=s$ 处的最大值，李超树即可处理。但是直线条数太多，我们需要优化。

发现如果不管经过路径的顺序，那么 $\sum\limits_{i=1}^kf_{a_i}$ 就是个定值，而对于斜率为定值的直线，我们只需要保留一条就行了（截距最大的那条）。这样就把直线条数减少到了 $2^n$ 级别，可以接受。至于如何求出一个固定点集截距的最大值，状压 DP 即可（设 $g_{S,x}$ 表示经过点集 $S$，最后到达点 $x$，最小的截距）。

**AC code:**

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define ls(x) tr[x].l
#define rs(x) tr[x].r
int n,a[30],su[600001],rt[30],q,m;
int di[30][30],f[600001][25],cn;
struct A{int k,b;}p[600005];
struct B{int x;int y;};
struct T{int l,r;A s;}tr[600001];
int ca(A f,int d){
	return f.b+f.k*d;
}
void md(int &p,int l,int r,A x){
	if(!p){p=(++cn),tr[p].s=x;return;}
	if(l==r){
		if(ca(x,l)>ca(tr[p].s,l))
			swap(x,tr[p].s);
		return;
	}
	A &v=tr[p].s;
	int mi=l+r>>1;
	if(ca(x,mi)>ca(v,mi))swap(x,v);
	if(ca(x,l)>ca(v,l))md(ls(p),l,mi,x);
	if(ca(x,r)>ca(v,r))md(rs(p),mi+1,r,x);
}
int qr(int p,int l,int r,int x){
	if(!p)return 0;int mi=l+r>>1;
	int an=ca(tr[p].s,x);
	if(l==r)return an;
	if(x<=mi)an=max(an,qr(ls(p),l,mi,x));
	else an=max(an,qr(rs(p),mi+1,r,x));
	return an;
}
signed main(){
	ios::sync_with_stdio(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++)cin>>a[i];
	for(int i=1;i<=n;i++)
		for(int j=1;j<=n;j++)
			if(i!=j)di[i][j]=1e18;
	for(int i=1;i<=m;i++){
		int a,b,t;cin>>a>>b>>t;
		di[a][b]=t;
	}
	for(int k=1;k<=n;k++)
		for(int i=1;i<=n;i++)
			for(int j=1;j<=n;j++)
				di[i][j]=min(di[i][j],
					di[i][k]+di[k][j]);
	memset(f,0x3f,sizeof f),cin>>q;
	for(int s=1;s<(1<<n);s++)
		for(int i=1;i<=n;i++)
			if(s>>(i-1)&1)su[s]+=a[i];
	for(int s=1;s<(1<<n);s++){
		for(int i=1;i<=n;i++){
			if(!(s>>(i-1)&1))continue;
			int no=s^(1<<(i-1));
			if(!no){f[s][i]=0;continue;}
			for(int j=1;j<=n;j++){
				if(!(no>>(j-1)&1))continue;
				if(di[j][i]==1e18)continue;
				f[s][i]=min(f[s][i],
					f[no][j]+di[j][i]*su[no]);
			}
		}
	}
	for(int s=1;s<(1<<n);s++){
		for(int i=1;i<=n;i++){
			if(!(s>>(i-1)&1))continue;
			if(f[s][i]>=1e18)continue;
			md(rt[i],1,1e9,{su[s],-f[s][i]});
		}
	}
	while(q--){
		int s,e;cin>>s>>e;
		cout<<qr(rt[e],1,1e9,s)<<'\n';
	}
	return 0;
}
```
