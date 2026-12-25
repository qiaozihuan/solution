对于没见过这种 trick 的我，这道题显得异常困难。

我赛时的弱小状态：$f_{i,j}$ 表示已经有 $i$ 个上升段目前上升段结尾为 $j$ 的方案数。这里的上升段指的是如果有相邻两个数 $x \ge y$，那么才在 $y$ 这里重开一个上升段。有点贪心的味道，想让序列有可能在原序列中出现，尽可能让上升段少一点（不同的上升段必须得在不同的 $1 \dots m$ 周期中）。这个 dp 需要推式子，建立两个辅助数组才能勉强做到 $O(n)$，并且没有优化空间了。

---
考虑更简单的状态，直接设 $f_i$ 表示以第 $i$ 个数为结尾的方案数。

不好直接转移，会算重。一个经典的套路是：对于 $f_i$，只对每种颜色在后面出现的第一个位置贡献。具体地，$f_i=\sum\limits_{j=1}^mf_{las_j}$，其中 $las_j$ 表示颜色 $j$ 上一次出现的位置。这个 dp 是适用于任意类型的序列的，而我们还没用利用“$1 \dots m$ 形成周期”这一特性，由于形成周期，故能将式子简化为 $f_i=\sum\limits_{j=1}^mf_{i-j}$，到了这一步，加个前缀和优化已经可以轻松 $O(n)$ 求解了。~~（我不会告诉你看到这么简洁的 dp 谁红温了）~~


还不够，继续考虑优化，将前缀和表示出来，设 $s_i=\sum\limits_{j=1}^i f_j$，则 $f_i=s_{i-1}-s_{i-m-1}$，发现可以省去 $f$，直接有关于 $s$ 的转移式 $s_i=2s_{i-1}-s_{i-m-1}$。特别地，最终答案为 $s_n$，初始状态 $s_0=1$。

这个式子很简洁了，但依旧是 $O(n)$ 的，考虑快速计算单点 $s_n$ 的值。一个经典的 trick 是：考虑初始值 $s_0$ 不断往后刷贡献的过程。形象地刻画出来：每次可以移动到 $+1$ 的位置，贡献 $\times 2$，或者移动到 $+m+1$ 的位置，贡献 $\times (-1)$，就这样不断移动，到了 $n$ 就加上贡献。

有了这一步转化，我们只需要快速计算到 $n$ 的总贡献。我们发现移动时有两种方法，只要知道其中一种移动方法的次数，就可以求出另一种的次数，并计算出到 $n$ 的贡献。故考虑枚举 $+m+1$ 的方法次数，则有式子：

$Ans=\sum\limits_{i=0}^{\lfloor\frac{n}{m+1}\rfloor}C_{i+n-i(m+1)}^i(-1)^i2^{n-i(m+1)}$

为什么要枚举 $+m+1$ 的方法次数呢，因为这样对于一个 $m$ 复杂度就是 $O(\lfloor\frac{n}{m+1}\rfloor)$ 级别的了，对于每个 $m \in[1,n]$ 都做一次最终复杂度就是 $O(\sum\limits_{m=1}^{n}\lfloor\frac{n}{m+1}\rfloor )\approx O(n \log n)$ 了（调和级数）。

---
### 贴个代码
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e6,mod=1e9+7;
int n,q;
int fac[N+5],inv[N+5],pw[N+5];
int ans[N+5];
void addv(int &x,int y){
	x=(x+y>=mod?x+y-mod:x+y);
}
void init(){
	fac[0]=fac[1]=inv[0]=inv[1]=1;
	for(int i=2;i<=N;++i){
		fac[i]=fac[i-1]*i%mod;
		inv[i]=(mod-mod/i)*inv[mod%i]%mod;
	} 
	for(int i=1;i<=N;++i)
		inv[i]=inv[i-1]*inv[i]%mod;
	pw[0]=1;
	for(int i=1;i<=N;++i)
		pw[i]=pw[i-1]*2ll%mod; 
}
int C(int x,int y){
	return fac[x]*inv[y]%mod*inv[x-y]%mod;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	init();
	cin>>n>>q;
	for(int m=1;m<=n;++m)
		for(int i=0;i<=n/(m+1);++i)
			addv(ans[m],pw[n-(m+1)*i]*(i&1?mod-1:1ll)%mod*C(n-(m+1)*i+i,i)%mod);
	while(q--){
		int m;
		cin>>m;
		cout<<ans[m]<<'\n';
	}
	return 0;
}
```
---
### 总结
积累了几个重要的 trick：

①求不同子序列时 dp 贡献只需钦定贡献到第一个。

②有了一些辅助转移数组后可以通过式子省去原 dp 数组。

③：如果是像求解 $s_n$ 那样求解单点的值，可以通过 dp 式子快速计算初值一路转移过来的贡献。
