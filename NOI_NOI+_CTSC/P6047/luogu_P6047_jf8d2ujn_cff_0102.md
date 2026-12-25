斜率优化 dp。设 $dp_i$ 表示破坏掉前 $i$ 根弦需要的最小代价，那么正常的转移方程就应该是 $dp_i=\min\limits_{j=0}^{i-1}(dp_j+minu_{u_{j+1}}\times minv_{v_i})$，其中 $minu_x,minv_x$ 分别是在第 $x$ 个点之前的最小的 $a_i$ 和在第 $x$ 个点之后的最小的 $b_i$。

不过在这之前，当然要先给每根弦按 $u$ 排个序，还需要把没用的弦去掉。怎么算没用的弦呢？假设弦已经按 $u$ 为第一关键字，$v$ 为第二关键字排序，那么满足 $v_{i-1}\ge v_i$ 的弦 $i$ 就是没用的，因为在切割 $v_{i-1}$ 的时候就会切到 $v_i$，而且如果把 $v_i$ 保留，那么在 dp 时答案可能会出错，因为此时选择的切割路径下面的那个点可能会小于 $v_{i-1}$，而导致实际上切不到第 $i-1$ 根弦。

排完序，去掉无用弦之后就可以按正常的斜率优化 dp 来做了，具体的推导式可以在代码中看到。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=3e5+5;
/*
dp[i]:破坏掉前 i 根弦需要的最小代价
dp[i]=min[j=0,i-1](dp[j]+minu[u[j+1]]*minv[v[i]])
其中 minu[x] = min a_i,1<=i<x; minv[x] = min b_i,x<i<=n，可以 O(n) 预处理
dp[j]+minu[u[j+1]]*minv[v[i]]-dp[i]=0
dp[j]=minv[v[i]]*(-minu[u[j+1]])+dp[i]
y    =k          x              +b
最小值维护下凸壳 
*/
struct str{
	int u,v;
}uv[N];
bool cmp(str x,str y){
	if(x.u==y.u)return x.v<y.v;
	else return x.u<y.u;
}
int dp[N],u[N],v[N],minu[N],minv[N],a[N],b[N];
double k(int p1,int p2){
	double p1x=-minu[u[p1+1]];
	double p1y=dp[p1];
	double p2x=-minu[u[p2+1]];
	double p2y=dp[p2];
	return (p2y-p1y)/((p2x==p1x)?1e-9:p2x-p1x);
}
int n,m;
int q[N];
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++)cin>>a[i];
	for(int i=1;i<=n;i++)cin>>b[i];
	for(int i=1;i<=m;i++)cin>>uv[i].u>>uv[i].v;
	sort(uv+1,uv+1+m,cmp);
	int del=0;
	for(int i=1;i<=m;i++){
		if(uv[i].v<=v[i-del-1]){
			del++;
			continue;
		}
		u[i-del]=uv[i].u,v[i-del]=uv[i].v;
	}
	m-=del;
	minu[1]=minv[n]=(1ll<<62);
	for(int i=2;i<=n;i++)minu[i]=min(minu[i-1],a[i-1]);
	for(int i=n-1;i>=1;i--)minv[i]=min(minv[i+1],b[i+1]);
	int h=1,t=0;
	for(int i=1;i<=m;i++){
		while(h<t&&k(q[t-1],q[t])>=k(q[t],i-1))t--;
		q[++t]=i-1;
		while(h<t&&k(q[h],q[h+1])<=minv[v[i]])h++;
		int j=q[h];
		dp[i]=dp[j]+minu[u[j+1]]*minv[v[i]];
	}
	cout<<dp[m];
	return 0;
}
```
