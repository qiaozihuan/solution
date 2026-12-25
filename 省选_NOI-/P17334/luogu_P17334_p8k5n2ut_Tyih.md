# Solution

对于序列 $a_1,a_2,\dots,a_n$，题目相当于是求一个 $1\sim n$ 的排列 $p_1,p_1,\dots,p_n$，$p_i$ 向 $p_{i+1}$ 连边形成的环的最小代价，其中 $u$ 向 $v$ 连边的代价是序列上的区间内 $[\min(u,v),\max(u,v)]$ 的数的和。

思考如何刻画这一个条件：

统计每一个 $i \mid i+1$ 中间这个空格被边跨过的次数，设为 $C_i$。首先 $C_i$ 一定是偶数，因为形成的是一个环，跨过这里一定是会回去的，可以设 $C_i=2k_i$。

一定有 $C_i-C_{i-1}\in \{-2,0,2\}$，对应 $i$ 的作为端点的情况，因此 $|k_i-k_{i-1}|\le 1$。

设 $b_i$ 表示 $i$ 被经过的次数。

考虑两种形式的边：

1. 以 $i$ 为端点的边，无论往左或往右，总共会造成 $2$ 的贡献。
2. 跨过 $i$ 的边会使 $C_i,C_{i-1}$ 都被统计到，会多算一倍贡献。

因此 $i$ 被经过的次数 $b_i=\frac{C_i+C_{i-1}-2}{2}+2=k_i+k_{i-1}+1$。

总和为

$$
\sum_{i=1}^n b_i\times a_i\\
=\sum_{i=1}^n (k_i+k_{i-1}+1)\times a_i\\
=\sum_{i=1}^n a_i +\sum_{i=1}^{n-1} k_i\times (a_i+a_{i+1})
$$

接下来考虑 $k_i$ 需要满足的关系。

首先 $k_0=k_n=0$。以及对于 $\forall i\in [1,n-1],k_i\ge 1$。

因为是一个环，所以 $C_i\ge 2$，即 $k_i\ge 1$。

那为什么这样一定可以保证为 $1$ 个环？

相当于我们当前维护了 $k_{i-1}$ 条链，再分别考虑 $k_i-k_{i-1}=-1,0,1$ 的情况：

- $k_i-k_{i-1}=-1$：相当于合并前面的两个不同链。由于保证了 $k_i\ge 1$，因此 $k_{i-1}\ge 2$，一定存在两条链可以合并。
- $k_i-k_{i-1}=0$：相当于将 $i$ 合并前面的其中一条链中。
- $k_i-k_{i-1}=1$：相当于新开两条以 $i$ 为一端的链。

由于 $k_{n}=0$，因此保证了最后只会有一条链所形成的一个环，即相当于对于所有符合条件的 $k_i$ 都存在至少一种满足题目的方案使其成立。

考虑 dp，设 $f_{i,j}$ 表示 $k_i=j$ 的权值最小值，设 $v_i=a_i+a_{i+1}$，有转移：

$$
f_{i,j}=\min(f_{i-1,j-1},f_{i-1,j},f_{i-1,j+1})+j\times v_i
$$

复杂度 $\mathcal{O}(n^2)$。

```
#include<bits/stdc++.h>
#define IOS cin.tie(0),cout.tie(0),ios::sync_with_stdio(0)
#define ll long long
#define db double
#define pb push_back
#define eb emplace_back
#define MS(x,y) memset(x,y,sizeof(x))
#define MC(x,y) memcpy(x,y,sizeof(x))
#define PLL pair<ll,ll>
#define PII pair<int,int>
#define lb(x) ((x)&(-x))
using namespace std;
const int N=1e3+20,M=1e5+20;
const ll INF=1e18,mod=998244353;
namespace H_H{
	int n;
	ll a[N],c[N],f[N][N];
	void solve(){
		cin>>n;
		for(int i=1;i<=n;i++) cin>>a[i];
		if(n==1){
			cout<<a[1]<<"\n";
			return ;
		}
		if(n==2){
			cout<<2ll*(a[1]+a[2])<<"\n";
			return ;
		}
		ll sum=0;
		for(int i=1;i<n;i++) c[i]=a[i]+a[i+1];
		for(int i=1;i<=n;i++) sum+=a[i];
		for(int i=0;i<=n+1;i++) f[0][i]=INF;
		f[0][0]=0;
		for(int i=1;i<n;i++){
			f[i][0]=f[i][n+1]=INF;
			for(int j=1;j<=n;j++){
				f[i][j]=min({f[i-1][j-1],f[i-1][j],f[i-1][j+1]})+1ll*j*c[i];
			}
		}
		cout<<f[n-1][1]+sum<<"\n";
	}
	int main(){
		int T=1;cin>>T;
		while(T--) solve();
		return 0;
	}
}
int main(){
	IOS;H_H::main();
	return 0;
}
```

---

非常显然 $f_i$ 对应的函数是一个凸包，可以用 Slope Trick 来优化。

维护 $f_i$ 的差分形式 $g_j=f_{i,j}-f_{i,j-1}$。

可以将转移分为两步：

- $f_{i,j}\leftarrow \min(f_{i-1,j-1},f_{i-1,j},f_{i-1,j+1})$
- $f_{i,j}\leftarrow f_{i,j}+j\times c_i$

对于第二部分，相当于是对于每一个差分序列都加上 $c_i$，打一个 tag 就好了。

对于第一部分，由于 $g_i$ 是递增的，可以用小根堆维护 $g_i$，接下来需要处理每一次转移所带来的变化：

设 $g_i$ 最小值为 $d$。

1. 如果 $d\ge 0$，那么显然 $f_{i-1,j}$ 是单增的，相当于转移 $f_{i,j}=f_{i-1,j-1}$，放到差分数组上就是给小根堆加一个 $0$。

2. 如果 $d<0$，那么 $f_i$ 是先减小后增大，设最小值为 $w$。对于 $f_{i-1,j}<w$ 的位置有 $f_{i,j}=f_{i-1,j+1}$，这一部分相当于是删除最小的 $g$ 并插入一个 $0$。后半部分是递增的，与（1）部分的处理相同，直接插入一个 $0$ 就行了。

（如果没看懂可以自己手画个图来理解一下）

```cpp
#include<bits/stdc++.h>
#define IOS cin.tie(0),cout.tie(0),ios::sync_with_stdio(0)
#define ll long long
#define db double
#define pb push_back
#define eb emplace_back
#define MS(x,y) memset(x,y,sizeof(x))
#define MC(x,y) memcpy(x,y,sizeof(x))
#define PLL pair<ll,ll>
#define PII pair<int,int>
#define lb(x) ((x)&(-x))
using namespace std;
const int N=2e5+20,M=1e5+20;
const ll INF=1e18,mod=998244353;
namespace H_H{
	int n;
	ll a[N],c[N];
	void solve(){
		cin>>n;
		for(int i=1;i<=n;i++) cin>>a[i];
		if(n==1){
			cout<<a[1]<<"\n";
			return ;
		}
		if(n==2){
			cout<<2ll*(a[1]+a[2])<<"\n";
			return ;
		}
		ll sum=0;
		for(int i=1;i<n;i++) c[i]=a[i]+a[i+1];
		for(int i=1;i<=n;i++) sum+=a[i];
		priority_queue< ll,vector<ll>,greater<ll> > q;
		ll tag=c[1],ans=0;
		for(int i=2;i<n;i++){
			if(!q.empty() && q.top()+tag<0){
				ans+=q.top()+tag;
				q.pop();
				q.push(-tag);q.push(-tag);
			}
			else q.push(-tag);
			tag+=c[i];
		}
		cout<<sum+ans+tag<<"\n";
	}
	int main(){
		int T=1;cin>>T;
		while(T--) solve();
		return 0;
	}
}
int main(){	
	freopen("1.in","r",stdin);
	freopen("1.out","w",stdout);
	IOS;H_H::main();
	return 0;
}
```
