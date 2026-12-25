# 题目分析

由于 $(x\oplus k)+(y\oplus k)\ge (x\oplus y)$，所以我们修改操作把这个人改成相邻两个其中之一一定是不劣的，所以我们可以直接看作把这个人删除了。

我们考虑在头尾补一个 0，我们能很容易列出来一个方程，$f_{i}=\min\limits_{j=0}^{i-1}(f_{j}+(a_{i}\oplus a_{j})-C)$，答案就是 $f_{n+1}+(n+1)C$。

我们显然能够把枚举下标变成枚举值域，考虑优化这个式子，由于位运算都是独立的，所以我们直接考虑二进制平衡规划。

我们设辅助数组为 $g_{h,l}$，$a_i$ 的高 9 位为 $H_i$，低 9 位为 $L_i$。那么更新操作我们直接 $f_{i}+(l\oplus  L_i)\to g_{H_{i},l}$。查询操作直接查询 $\min\limits_{h}(g_{h,L_{i}}+2^9(h\oplus H_i))$ 即可。

时间复杂度 $O(n\sqrt V)$。

# Code

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
//
const int maxn=2e5+10;
const int maxb=(1<<9);
const ll INF=1e18;
int T,n,C;ll ans;
int a[maxn];
ll f[maxn];
ll g[maxb][maxb];
inline void update(int x,ll k){
	int H=x>>9,L=x&((1<<9)-1);
	for(int i=0;i<(1<<9);i++)g[H][i]=min(g[H][i],(i^L)+k);
}
inline ll ask(int x){
	int H=x>>9,L=x&((1<<9)-1);
	ll ans=INF;
	for(int i=0;i<(1<<9);i++)ans=min(ans,g[i][L]+((i^H)<<9)-C);
	return ans;
}
int main(){
	cin>>T;
	while(T--){
		cin>>n>>C;
		for(int i=1;i<=n;i++)cin>>a[i];
		a[0]=a[n+1]=0;
		for(int i=0;i<=n+1;i++)f[i]=INF;
		memset(g,0x3f,sizeof(g));
		f[0]=1ll*(n+1)*C;
		update(0,f[0]);
		for(int i=1;i<=n+1;i++)f[i]=ask(a[i]),update(a[i],f[i]);
		cout<<f[n+1]<<'\n';
	}
	
	return 0;
}
```
