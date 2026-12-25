# P5306 题解

## 前置知识

点分治

## 题目分析

我们考虑把将答案的计算分为两部分 $L_u \rightarrow root$ ，即从下到上和 $R_{root} \rightarrow v$ ，即从上到下。

首先考虑 $L_u \rightarrow rt$ ，由于我们是从根节点开始跑的，所以必须满足自下而上是符合条件的。从 $root$ 节点开始走他的子树，将距离 $dist$ 加上 $-w_i+a_j$ 的值，由于可能出现无法往上走的情况，我们就要与 0 做比较，如果合法就记录油的剩余量，否则不记录。

考虑 $R_{root} \rightarrow v$ ，由于是自上往下走，所以不需要考虑合法性，只需记录从上往下走的所剩余油量最小的那一段，如果满足最小的那一段，那么整条路经就一定是合法的。

最后在计算答案时，将两段路径按升序排列。当 $L_u \rightarrow root \ge R_{root} \rightarrow v$ 时，说明整条路径是合法的，然后减去 $L$ 路径以 $s$ 为起点的方案数。

## Code
```
#include<iostream>
#include<algorithm>
#include<cstring> 
using namespace std;
typedef long long LL;
const int N=1e5+10;
LL st[N];
LL h[N],e[N*2],ne[N*2],idx;
LL w[N*2],a[N*2];
LL n,m,s;
LL l[N],r[N],L[N],R[N],lt,rt;
LL rk[N],lk[N];
LL root;
LL q[N];
bool cmpl(int a,int b){
	return l[a]<l[b];
}
bool cmpr(int a,int b){
	return r[a]<r[b];
}
void add(int a,int b,LL c){
	e[idx]=b,ne[idx]=h[a],w[idx]=c,h[a]=idx++;
}
int get_sz(int u,int f){
	if(st[u])return 0;
	int sz=1;
	for(int i=h[u];~i;i=ne[i]){
		int j=e[i];
		if(j==f)continue;
		sz+=get_sz(j,u);
	}
	return sz;
}
int get_ws(int u,int f,int tot,int &ws){
	if(st[u])return 0;
	int sum=1,ms=0;
	for(int i=h[u];~i;i=ne[i]){
		int j=e[i];
		if(j==f)continue;
		int t=get_ws(j,u,tot,ws);
		sum+=t;
		ms=max(ms,t);
	}
	ms=max(ms,tot-sum);
	if(ms<=tot/2)ws=u;
	return sum;
}
void get_dist(int u,int f,LL dist,LL mx,LL flag){
	if(!flag){
		l[++lt]=dist;
		lk[lt]=s;
	}
	r[++rt]=-mx;
	rk[rt]=s;
	for(int i=h[u];~i;i=ne[i]){
		int j=e[i];
		if(j==f||st[j])continue;
		get_dist(j,u,dist-w[i]+a[j],min(mx,dist-a[root]-w[i]),min(0LL,flag-w[i]+a[j]));
	}
}
int calc(int u){
	if(st[u])return 0;
	get_ws(u,-1,get_sz(u,-1),u);
	int ans=0;
	st[root=u]=1;
	lt=rt=0;
	l[++lt]=a[u],lk[lt]=u;
	r[++rt]=0,rk[rt]=u;
	q[u]=0;
	for(int i=h[u];~i;i=ne[i]){
		int j=e[i];
		if(st[j])continue;
		s=j;
		q[s]=0;
		get_dist(j,u,a[u]+a[j]-w[i],-w[i],min(0LL,a[j]-w[i]));
	}
	for(int i=1;i<=lt;i++)L[i]=i;
	for(int i=1;i<=rt;i++)R[i]=i;
	sort(R+1,R+1+rt,cmpr);
	sort(L+1,L+1+lt,cmpl);
	int j=1;
	for(int i=1;i<=lt;i++){
		while(j<=rt&&l[L[i]]>=r[R[j]])q[rk[R[j]]]++,j++;
		ans+=(j-1)-q[lk[L[i]]];
	}
	for(int i=h[u];~i;i=ne[i]){
		int j=e[i];
		ans+=calc(j);
	}
	return ans;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	memset(h,-1,sizeof h);
	cin>>n;
	for(int i=1;i<=n;i++)cin>>a[i];
	for(int i=1;i<n;i++){
		int a,b;
		LL c;
		cin>>a>>b>>c;
		add(a,b,c);
		add(b,a,c);
	}
	cout<<calc(1);
    return 0;
}

```
