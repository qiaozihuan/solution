# 题目分析

我们有个显然的贪心，就是一定是连续的一段变成同一个值，且是最小的那个值。

所以我们考虑从后往前考虑。设 $f_i$ 表示后 $i$ 项满足条件的最小成本。

有转移 $f_i=\min\limits_{j=i+k-1}^{n}\{f_{j+1}+\text{sum}(i,j)-(j-i+1)\times a_i\}$。

这个 $O(n^2)$ 转移显然过不了。考虑优化。

首先先把 $\text{sum}(i,j)$ 用前缀和优化掉，记 $sum$ 表示前缀和数组。再将括号拆开，得到转移：

$f_i=\min\limits_{j=i+k-1}^{n}\{-j\times a_i +f_{j+1}+sum_j-sum_{i-1}-(-i+1)\times a_i\}$。

这个式子就比较显然了，我们直接上斜率优化的套路就行了，用李超线段树维护直线 $y=kx+b$ 的最小值，其中 $k=-j,b=f_{j+1}+sum_j-sum_{i-1}-(-i+1)\times a_i$。

# Code
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
//
const int maxn=5e5+10;
const ll INF=1e18;
int T;
int n,k;
ll s[maxn];
ll disc[maxn];
ll f[maxn],sum[maxn];
struct Segment{
	ll k,b;
}p[maxn];
ll get(int i,ll x){return !i?INF:p[i].k*x+p[i].b;}
struct node{
	int ls,rs;
	int id;
}tree[maxn*4];
int rt,nodecnt;
int build(int l,int r){
	int v=++nodecnt;
	tree[v].id=tree[v].ls=tree[v].rs=0;
	if(l==r)return v;
	int mid=(l+r)>>1;
	tree[v].ls=build(l,mid);
	tree[v].rs=build(mid+1,r);
	return v;
}
void update(int v,int l,int r,int id){
	if(!tree[v].id){
		tree[v].id=id;
		return ;
	}
	int mid=(l+r)>>1;
	if(get(id,disc[mid])<get(tree[v].id,disc[mid]))swap(tree[v].id,id);
	if(get(id,disc[l])<get(tree[v].id,disc[l]))update(tree[v].ls,l,mid,id);
	if(get(id,disc[r])<get(tree[v].id,disc[r]))update(tree[v].rs,mid+1,r,id);
}
ll ask(int v,int l,int r,int x){
	if(l==r)return get(tree[v].id,disc[x]);
	ll res=get(tree[v].id,disc[x]);
	int mid=(l+r)>>1;
	if(x<=mid)res=min(res,ask(tree[v].ls,l,mid,x));
	else res=min(res,ask(tree[v].rs,mid+1,r,x));
	return res;
}
signed main(){
	cin>>T;
	while(T--){
		cin>>n>>k;
		for(int i=1;i<=n;i++)cin>>s[i];
		for(int i=1;i<=n;i++){
			disc[i]=s[i];
			sum[i]=sum[i-1]+s[i];
		}
		for(int i=1;i<=n;i++)f[i]=INF;
		f[n+1]=0;
		rt=nodecnt=0;
		rt=build(1,n);
		for(int i=n;i>=1;i--){
			if(i+k-1<=n)update(rt,1,n,i+k-1);
			f[i]=ask(rt,1,n,i)-sum[i-1]-s[i]*(-i+1);
			p[i]={-i,sum[i]+f[i+1]};
		}
		cout<<f[1]<<'\n';
	}
	
	return 0;
}
```
