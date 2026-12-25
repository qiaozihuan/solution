代码十分简短的做法。

首先发现大区间拆成小区间，价值和是不降的。

根据经典结论，显然价值 $\in \{2,3\}$ 最优。

如果我们知道，$[H_i,i]$ 为右端点为 $i$ 的价值为 $2$ 的极小值域区间，$[G_i,i]$ 为右端点为 $i$ 的价值为 $3$ 的极小值域区间，就可以 dp 了。

转移式子：
$$
dp_i\gets \max(dp_{i-1},dp_{H_i-1}\times 2,dp_{G_i-1}\times 3)
$$
dp 数组只需维护 $2,3$ 的次幂，在 $\log$ 意义下比较大小，最后再计算出答案。

此时问题转为计算 $H_i,G_i$。

显然可以枚举每一个区间，排序后更新 $H,G$，复杂度 $O(nm\log n)$。

考虑如何将多个区间并在一起计算。容易发现，被包含的区间对答案无影响，可以直接去掉。

此时按左端点排序，左右端点都单调不降。

维护 $[l,r]$ 表示当前区间，用 set 维护区间所有数。

每一次 $[l,r]$ 移动到 $[ql,qr]$ 时，插入数的时候可以直接更新当前数左右 $2$ 个数的 $H,G$。

发现问题在于更新的值不一定能取到。因为更新的时候可能 $[l,r]$ 不是任意 $[ql,qr]$ 的子区间。

可以先增加 $l$ 删除一些数，再增加 $r$ 加入一些数。此时能够保证：任意时刻 $[l,r]$ 都为某个 $[ql,qr]$ 子区间。

但是这样移动的时候可能非法，例如 $[l,r]$ 为 $[1,2]$，$[ql,qr]$ 为 $[4,5]$，在移动 $l$ 的时候会出现区间 $[4,2]$ 的情况。

解决办法是在 $r<ql$ 时重置整个 set，同时设 $[l,r]$ 为 $[ql,ql-1]$。

为了规避特判，可以在 set 中插入两个 $0$，两个 $n+1$。

dp 复杂度 $O(n)$，计算 $H,G$ 复杂度 $O(n\log n)$，总复杂度 $O(n\log n)$。

## Code

```cpp
#include<bits/stdc++.h>
#define int long long
#define Pair pair<int,int>
using namespace std;
const int MAXN=3e5+5,mod=998244353;
const double log23=1.58496250072;
inline int ksm(int a,int b){int cnt=1;while(b){if(b&1)cnt=cnt*a%mod;a=a*a%mod;b>>=1;}return cnt;}
int n,m,a[MAXN],rid[MAXN];Pair v[MAXN],f[MAXN];
inline Pair mrg(Pair x,Pair y){
	double A=x.first+x.second*log23;
	double B=y.first+y.second*log23;
	return (A<B?y:x);
}
int H[MAXN],G[MAXN];
multiset<int>S,T;
inline void del(int x){
	S.erase(S.find(x));
}
inline void ins(int x){
	auto it=S.lower_bound(x);
	int r1=(*it);it++;int r2=(*it);it--;it--;
	int l1=(*it);it--;int l2=(*it);
	H[x]=max(H[x],l1);H[r1]=max(H[r1],x);
	G[x]=max(G[x],l2),G[r1]=max(G[r1],l1),G[r2]=max(G[r2],x);
	S.insert(x);
}
signed main(){
	cin.tie(0)->ios::sync_with_stdio(false);
	cin>>n>>m;
	for(int i=1;i<=n;i++)cin>>a[i],rid[a[i]]=i;
	for(int i=1;i<=m;i++)cin>>v[i].first>>v[i].second;
	sort(v+1,v+n+1);vector<Pair>nd;
	for(int i=1,mx=0;i<=n;i++)if(v[i].second>mx){
		mx=v[i].second;nd.push_back(v[i]);
	}
	S.insert(0),S.insert(0),S.insert(n+1),S.insert(n+1);T=S;
	int l=1,r=0;
	for(auto [ql,qr]:nd){
		if(r<ql)S=T,l=ql,r=ql-1;
		while(l<ql)del(a[l++]);
		while(r<qr)ins(a[++r]);
	}
	f[0]=Pair(0,0);
	for(int i=1;i<=n;i++){
		f[i]=f[i-1];
		if(H[i])f[i]=mrg(f[i],{f[H[i]-1].first+1,f[H[i]-1].second});
		if(G[i])f[i]=mrg(f[i],{f[G[i]-1].first,f[G[i]-1].second+1});
	}
	cout<<ksm(2,f[n].first)*ksm(3,f[n].second)%mod<<"\n";
}
```
