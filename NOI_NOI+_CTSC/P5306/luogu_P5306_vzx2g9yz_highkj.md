# 思路

首先考虑转化，我们将一条 $i\to j$ 的路径转化为 $i\to x$ 与 $x\to j$ 两条，那么我们对于两种情况分类讨论即可。

- 首先我们定义 $sum1_i,sum2_i$ 为从当前的必经点 $x$ 到 $i$ 的点权和以及边权和。

- 对于第一条路径，一个满足条件的 $i$ 是能满足 $sum1_i-sum2_i\geq 0$ 且对于从 $i\to x$ 的路径上的任意一点 $j$ 都要满足 $sum1_i-sum2_i\ge sum1_j-sum2_j$ 所以我们这里记录一个最大的 $sum1_j-sum2_j$ 即可。

- 对于第二条路径，我们因为要让一二两条路径进行匹配所以我们假设前一条路径剩的油为 $now$ 那么对于每一个点 $x$ 都需要满足 $sum1_{fa_x}-sum2_x+now\ge 0$ 就是对于到达 $x$ 时还剩的油要大于等于 $0$，然后移一下项可以得出 $now\leq sum1_{fa_x}-sum2_x$ 那么只需要记录路途上 $sum1_{fa_x}-sum2_x$ 的最小值即可。

- 然后对于这道题进行匹配的时候就是对于第一种情况存一个数组，第二种情况存一个数组，再对于当前的值与之前的进行匹配，又让之前的对于当前值进行匹配即可，所以根本不用容斥原理，这里匹配的时候只用在最大值中找有多少个大于等于最小值中的即可，直接双指针即可。

注意这里为了保证正确性要将在同一棵子树中的答案减去，就是容斥原理。

# 代码

```cpp
#include <bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/tree_policy.hpp>
#include <ext/rope>
using namespace __gnu_pbds;
using namespace std;
#define int long long
#define pb push_back
#define rep(i,x,y) for(register int i=x;i<=y;i++)
#define rep1(i,x,y) for(register int i=x;i>=y;--i)
#define in(x) scanf("%lld",&x)
#define fire signed
#define il inline
il void print(int x) {
	if(x<0) putchar('-'),x=-x;
	if(x>=10) print(x/10);
	putchar(x%10+'0');
}
int T=1;
int n;
const int N=1e5+10;
int p[N];
int Max[N],siz[N];
vector<pair<int,int>>v[N];
int vis[N],rt,sum;
void dfs(int x,int fa) {
	Max[x]=false;
	siz[x]=1;
	for(auto xx:v[x]) {
		int to=xx.first;
		if(to==fa||vis[to]) continue;
		dfs(to,x);
		siz[x]+=siz[to];
		Max[x]=max(Max[x],siz[to]);
	}
	Max[x]=max(Max[x],sum-siz[x]);
	if(Max[x]<Max[rt]) rt=x;
}
int a[N],idx,tot,b[N];
int sum1[N],sum2[N];
int res;
void dfs1(int x,int fa,int mx,int mi) {//在a中大于等于b的为答案 
	if(sum1[x]-sum2[x]>=mx) {
		a[++tot]=sum1[x]-sum2[x];
	}
	b[++idx]=mi;
	if(mi>=0) res++;
	for(auto xx:v[x]) {
		int to=xx.first;
		if(to==fa||vis[to]) continue;
		sum1[to]=sum1[x]+p[to];
		sum2[to]=sum2[x]+xx.second;
		dfs1(to,x,max(mx,sum1[x]-sum2[x]),min(mi,sum1[x]-sum2[to]));
	}
}
int q1[N],q2[N],cnt1,cnt2;
void get(int x,int fa) {
	vis[x]=1;
	sum1[x]=p[x];
	sum2[x]=false;
	cnt1=cnt2=false;
	for(auto xx:v[x]) {
		int to=xx.first;
		if(to==fa||vis[to]) continue;
		sum1[to]=sum1[x]+p[to];
		sum2[to]=xx.second;
		dfs1(to,x,sum1[x],sum1[x]-sum2[to]);
		sort(a+1,a+1+tot);
		sort(b+1,b+1+idx);
		int l=1;
		rep1(i,idx,1) {
			while(l<=tot&&a[l]+b[i]-p[x]<0) {
				l++;
			}
			res-=tot-l+1;
		}
		res+=tot;
		rep(i,1,tot) q1[++cnt1]=a[i];
		rep(i,1,idx) q2[++cnt2]=b[i];
		idx=tot=false;
	}
	sort(q1+1,q1+1+cnt1);
	sort(q2+1,q2+1+cnt2);
	int l=1;
	rep1(i,cnt2,1) {
		while(l<=cnt1&&q1[l]+q2[i]-p[x]<0) {
			l++;
		}
		res+=cnt1-l+1;
	}
	for(auto xx:v[x]) {
		int to=xx.first;
		if(to==fa||vis[to]) continue;
		rt=false;
		sum=siz[to];
		dfs(to,x);
		get(rt,x);
	}
}
void solve() {
	in(n);
	rep(i,1,n) in(p[i]);
	rep(i,1,n-1) {
		int x,y,z;
		in(x),in(y),in(z);
		v[x].push_back({y,z});
		v[y].push_back({x,z});
	}
	Max[0]=LONG_LONG_MAX;
	rt=false;
	sum=n;
	dfs(1,0);
	get(rt,0);
	cout<<res<<endl;
	return;
}
fire main() {
	while(T--) {
		solve();
	}
	return false;
}
```
