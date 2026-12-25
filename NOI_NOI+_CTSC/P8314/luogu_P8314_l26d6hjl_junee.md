# P8314 题解

## 前置知识

二分。

## 题目分析

首先看到题目，想到二分是容易的，考虑如何检验二分的答案。

这里检验的比较牛。

首先，我们很容易想到对于一个未被选择的点，离它最近的祖先上的被选择的点肯定越远越好，如果离他最近的被选择的点已经被确定，那么子树外的操作对他没有影响。

我们可以进行一个类似 dp 的东西，每次对于一个点 $u$，我们记录子树中离它最远的未被选择的点的最大距离记为 $g_u$，子树中被选择的点距离它最小的距离 $f_u$，子树中被选择点的数量 $sum_u$。

然后每次先求出 $f_u$，再利用 $f_u$ 的信息更新 $g_u$，然后检查是否 $g_u+x$ 是否大于限制然后看是否选择它，如果 $u=1$，即 $u$ 为根节点，且不存在 $g_u$，则 $u$ 必须选择。

最后再跑一次 check，然后如果选的点数不够就随机补一点。

## Code

```
#include<iostream>
#include<iomanip>
#include<cstring>
#include<algorithm>
#include<cmath>
#include<random>
#include<chrono>
using namespace std;
mt19937_64 rnd(chrono::steady_clock::now().time_since_epoch().count());
typedef long long LL;
const int N=2e5+10;
const LL inf=1e18;
int h[N],e[N*2],ne[N*2],idx;
int n,k,st[N];
LL f[N],g[N],sum[N],w[N*2];
void add(int a,int b,LL c){
	e[idx]=b,ne[idx]=h[a],w[idx]=c,h[a]=idx++;
} 
void init(){
	for(int i=1;i<=n;i++)
		f[i]=g[i]=sum[i]=st[i]=0;
}
void dfs(int u,int fa,LL lim,LL x){
	f[u]=inf,g[u]=-inf;
	for(int i=h[u];~i;i=ne[i]){
		int j=e[i];
		if(j==fa)continue;
		dfs(j,u,lim,w[i]);
		f[u]=min(f[u],f[j]+w[i]);
		sum[u]+=sum[j];
	}
	if(f[u]>lim)g[u]=0;
	for(int i=h[u];~i;i=ne[i]){
		int j=e[i];
		if(j==fa)continue;
		if(f[u]+g[j]+w[i]>lim)g[u]=max(g[u],g[j]+w[i]);
	}
	if((g[u]+x>lim)||(u==1&&g[u]>=0)){
		st[u]=1;
		sum[u]++;
		f[u]=0;
		g[u]=-inf;
	}
}
bool check(LL mid){
	init();
	dfs(1,0,mid,0);
	return sum[1]>k;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	memset(h,-1,sizeof h);
	cin>>n>>k;
	for(int i=1;i<n;i++){
		int a,b, c;
		cin>>a>>b>>c;
		add(a,b,c);
		add(b,a,c);
	}
	LL l=0,r=inf;
	while(l<r){
		LL mid=(l+r)>>1;
		if(check(mid))l=mid+1;
		else r=mid;
	}
	cout<<l<<'\n';
	check(l);
	for(int i=1;i<=n;i++)
		if(st[i])cout<<i<<' ',k--;
	for(int i=1;i<=n;i++){
		if(!k)break;
		if(!st[i])cout<<i<<' ',k--;
	}
	return 0;
}
```
