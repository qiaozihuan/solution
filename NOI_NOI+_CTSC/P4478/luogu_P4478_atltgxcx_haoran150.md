upd on 2026/5/4，修复部分格式问题。

---
### 发现问题

拿到这道题目，首先发现当 $T$ 为 $0$ 时就是一个最基础的格路计数题。但是一看数据范围，发现格路计数只能拿到 20pts，主要问题有：

- $n$ 和 $m$ 过大，无法直接阶乘求组合数。
- 如果你将 $1019663265$ 分解质因数，会发现它不是一个质数，它由 $3$、$5$、$6793$、$10007$，无法通过阶乘求组合数。

这些问题会在后面进行解决。

---

### 提出容斥

现在我们考虑如何加上 $T$ 个格子不能走的限制。思考，当有一个格子不能走的时候，最终答案改变了多少。

最终答案应该减少了从起点到达当前格子的方案数量乘上当前格子到达终点的方案数量。

但是每个格子都**互相独立**吗？

很显然，某些路径会同时经过两个或更多不能走的格子，这些都会被重复计算，需要将这些多算的部分减去，因此，可以考虑**容斥**。

---

### 答案统计

我们使用 $g_i$ 表示**至少**经过了 $i$ 个不能走的格子的路径数，那么最终的答案就是**恰好**经过 $0$ 个不能走的格子的路径数，即 $ans = \sum\limits_{i=0}^{T}(-1)^ig_i$。

:::info[答案统计]
```cpp
int ans = 0;
for(int i=0;i<=t;++i){
  ans+=(i&1?mod-g[i]:g[i])%mod;
  if(ans>=mod) ans-=mod;
}
cout<<ans;
```
:::

---

### 容斥转移

那么如何计算出 $g$ 呢？  
我们发现每次改变的方案数量是与上一个到达的位置有关，所以转移的状态就顺水推舟地定义出来了，定义 $f_{i,j}$ 表示至少经过 $i$ 个不能经过的点，当前停留在 $j$ 号点的方案数量。转移显然：$f_{i,j} = \sum\limits_{k=1,k\not=j}^Tf_{i-1,k}\times d_{k,j}$（$d_{k,j}$ 表示从第 $k$ 个不能走的格子到第 $j$ 个不能走的格子，将 $(0,0)$ 设置为第 $0$ 个格子，将 $(N,M)$ 设置为第 $T+1$ 个格子，一起预处理）

这里就有聪明的小朋友要提问了：它会不会走回去呢？\
每两个点都是单向连边的，不存在互相跑的情况，于是保证了我们的容斥转移的正确性。

那么 $g_i=\sum\limits_{k=1}^Tf_{i,k}\times d_{k,T+1}$。

:::info[预处理方案数 + 容斥转移]
```cpp
int getd(pair<int,int> fi,pair<int,int> se){
  int a = fi.first,b = fi.second;
  int x = se.first,y = se.second;
  if(x<a||y<b) return 0; 
  return C(x-a,x-a+y-b);
}
```

```cpp
for(int i=1;i<=t;++i){
  cin>>cr[i].first>>cr[i].second;
}
cr[0] = {0,0};
cr[t+1] = {n,m};
for(int i=0;i<=t+1;++i){
  for(int j=0;j<=t+1;++j){
    d[i][j] = getd(cr[i],cr[j]);
  }
}
f[0][0] = 1;
g[0] = d[0][t+1];
for(int i=1;i<=t;++i){
  for(int j=1;j<=t;++j){
    for(int k=0;k<=t;++k){
      if(j==k) continue;
      f[i][j] += f[i-1][k]*d[k][j]%mod;
      if(f[i][j]>=mod) f[i][j]-=mod;
    }
    g[i]+=f[i][j]*d[j][t+1]%mod;
    if(g[i]>=mod) g[i]-=mod;
  }
}
```
:::

如果你完成了以上部分，组合数在质数时使用阶乘，非质数使用递推，可以获得 60pts。

---

### 处理组合数

那么回到开头的问题，如何处理组合数，计算 $\binom{n}{m}\bmod P$ 呢？

对于第一个问题，我们可以在 $P$ 为**质数**时使用 $Lucas$ 定理，$\binom{n}{m}\equiv\binom{n\bmod P}{m\bmod P}\binom{\lfloor{\frac{n}{P}}\rfloor}{\lfloor{\frac{m}{P}}\rfloor}\pmod P$。

对于第二个问题，我们可以采用中国剩余定理。

中国剩余定理用于求解关于 $x$ 的方程组 $x\equiv x_i\pmod{m_i}$，要求 $m_i$ 两两互质。

为什么使用中国剩余定理？\
因为我们能够将模数 $1019663265$ 分解成若干个质数，且这几个质数都只有 $1$ 次，那么我们就可以设 $x=\binom{n}{m}\bmod P$，那么 $x$ 满足 $x\equiv \binom{n}{m}\pmod{m_i},\prod m_i = P$。如果你不嫌麻烦也可以使用 $exLucas$，不过没有必要。

中国剩余定理的求解方法这里不进行展开，可以查看 [oi-wiki](https://oi-wiki.org/math/number-theory/crt/)。

综上所述，这就是这道题的 100pts 做法，时间复杂度为 $\mathcal O(T^2\log P+T^3)$，这里贴上完整代码。

:::info[参考代码]
由考场代码优化而来，较为凌乱。

```cpp
#include<iostream>
#include<cstdio>
#include<cstring>
#include<algorithm>
#include<vector>
#include<bitset>
#include<unordered_map>
using namespace std;
long long fpow(long long a,long long p,long long mod){
	long long ans = 1;
	while(p){
		if(p&1) ans = ans*a%mod;
		a = a*a%mod;
		p>>=1;
	}
	return ans;
}
#define T 205
#define int long long
int n,m,t,mod;
//f_i,j表示经过至少i个施工路口最终到达点 
int f[T][T],g[T],fact[5][500005],ivf[5][500005];
int md[7] = {1000003,3,5,6793,10007},c[5];
unordered_map<int,int> mp;
pair<int,int> cr[T];
int C(int m,int n,int p){
	if(m>n) return 0;
	if(m<p&&n<p)return fact[mp[p]][n]*ivf[mp[p]][m]%p*ivf[mp[p]][n-m]%p;
	return C(m/p,n/p,p)*C(m%p,n%p,p)%p;
}
int crt(int *a,int *b){
	int M = mod,res = 0;
	for(int i=1;i<=4;++i){
		int Mi = M/a[i],Ti = fpow(Mi,a[i]-2,a[i]);
		res = (res+Mi*Ti%M*b[i]%M)%M;
	}
	return res;
}
int C(int m,int n){
	if(~mp[mod]) return C(m,n,mod);
	for(int i=1;i<=4;++i) c[i] = C(m,n,md[i]);
	return crt(md,c);
}
namespace DSWS{
	int getd(int a,int b,int x,int y){
		if(x<a||y<b) return 0;
		return C(x-a,x-a+y-b);
	}
	int getd(pair<int,int> fi,int x,int y){
		int a = fi.first,b = fi.second;
		if(x<a||y<b) return 0; 
		return C(x-a,x-a+y-b);
	}
	int getd(pair<int,int> fi,pair<int,int> se){
		int a = fi.first,b = fi.second;
		int x = se.first,y = se.second;
		if(x<a||y<b) return 0; 
		return C(x-a,x-a+y-b);
	}
	int getd(int a,int b,pair<int,int> se){
		int x = se.first,y = se.second;
		if(x<a||y<b) return 0; 
		return C(x-a,x-a+y-b);
	}
}using namespace DSWS;
int d[T][T];
signed main(){
	mp[1019663265] = -1;
	mp[1000003] = 0;
	mp[3] = 1;
	mp[5] = 2;
	mp[6793] = 3;
	mp[10007] = 4;
	cin>>n>>m>>t>>mod;
	for(int p=0;p<5;++p){
		fact[p][0] = ivf[p][0] = 1;
		for(int i=1;i<md[p];++i){
			fact[p][i] = fact[p][i-1]*i%md[p];
		}
		ivf[p][md[p]-1] = fpow(fact[p][md[p]-1],md[p]-2,md[p]);
		for(int i=md[p]-2;i;--i) ivf[p][i] = ivf[p][i+1]*(i+1)%md[p];
	}
	for(int i=1;i<=t;++i){
		cin>>cr[i].first>>cr[i].second;
	}
	cr[0] = {0,0};
	cr[t+1] = {n,m};
	for(int i=0;i<=t+1;++i){
		for(int j=0;j<=t+1;++j){
			d[i][j] = getd(cr[i],cr[j]);
		}
	}
	f[0][0] = 1;
	g[0] = d[0][t+1];
	for(int i=1;i<=t;++i){
		for(int j=1;j<=t;++j){
			for(int k=0;k<=t;++k){
				if(j==k) continue;
				f[i][j] += f[i-1][k]*d[k][j]%mod;
				if(f[i][j]>=mod) f[i][j]-=mod;
			}
			g[i]+=f[i][j]*d[j][t+1]%mod;
			if(g[i]>=mod) g[i]-=mod;
		}
	}
	int ans = 0;
	for(int i=0;i<=t;++i){
		ans+=(i&1?mod-g[i]:g[i])%mod;
		if(ans>=mod) ans-=mod;
	}
	cout<<ans;
	return 0;
}
```
:::
