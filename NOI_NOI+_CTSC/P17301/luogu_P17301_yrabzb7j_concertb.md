我觉得这题直接顺推更好理解。

直接按题意 DP，很容易写出 $O(am)$ 的转移。

$$
dp(m,a)=1 \\
dp(i-1,j) \gets dp(i-1,j) + dp(i,j) \\
dp(i-1,j \bmod i) \gets dp(i-1,j \bmod i) + dp(i,j)
$$

答案是 $dp(0,b)$。

我们发现有些取模操作是无效的（值不变），如：我们令 $x = y \bmod k, x < k \le \min(m,y)$，现在对 $y$ 做一次取模（模 $k$）是有效的，而之后模 $[x+1,k-1]$ 的数是无效的，然后两种选择算作不同方案，对答案的贡献直接乘 $2^{k-x-1}$。

发现这个性质之后，我们把 DP 状态转化一下：令 $f(x)$ 表示所有大于 $x$ 的模数已经处理完时，现在是 $x$ 的方案数，初始 $f(a)=1$。从大到小枚举 $y$，枚举有效的模数 $k \in [1, \min(m,y)]$，转移：

$$
f(x) \gets f(x) + f(y) \cdot 2^{k-x-1}
$$

答案是 $f(b)$。

这个转移实际不改变复杂度，还是 $O(am)$，实质是我们把里外的循环换一下，但这样我们才能根号分治。

对于固定的阈值 $B$，若 $k \le B$，直接按上面的暴力转移即可 $O(aB)$。下面考虑 $k > B$ 的情况。

枚举商 $q = \lfloor \frac{y}{k} \rfloor \in [1,\frac{y}{B+1}]$。对于固定的 $q$，$k \in [L,R]$，其中：

$$
L=\max(B+1,\lfloor \frac{y}{q+1} \rfloor+1) \\
R=\min(m,\lfloor \frac{y}{q} \rfloor)
$$

此时 $x=y-qk$，$k$ 从 $L$ 递增到 $R$ 时，$x$ 是等差递减的。

展开贡献为 $f(y) \cdot 2^{(q+1)k-y-1}$，$k$ 每加一，目标位置减 $k$，贡献乘了 $2^{q+1}$。

这样就很好维护了，可以类比差分维护。

$$
s(q,x \bmod q) \gets s(q, x \bmod q) \cdot 2^{q+1} + ev(x,q)
$$

令 $C=f(y) \cdot 2^{(q+1)L-y-1}$。在 $x_{max}$ 加 $C$，在 $x_{min}-q$ 减本来的下一项 $C \cdot 2^{(R-L+1)(q+1)}$。

在遍历到 $f(x)$ 时，将所有 $s(q,y \bmod q)$ 加到 $f(x)$ 上就完事了。

复杂度 $O(aB + \frac{a^2}{B})$，空间 $O(\frac{a^2}{B})$，取 $B=\sqrt a$ 为 $O(a \sqrt a)$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=2e5+5;
const int B=500;
const int mod=998244353;
int a,b,m;
array<int,N> pw;
array<int,N> f;
array<array<int,B>,N> ev;
array<array<int,B>,B> s;
signed Main(){
	cin>>a>>b>>m;
	fill(f.begin(),f.begin()+1+a,0);
	fill(ev.begin()+b,ev.begin()+1+a,array<int,B>{});
	for(int q=1;q<=a/(B+1);q++)
		fill(s[q].begin(),s[q].begin()+q,0);
	f[a]=1;
	for(int y=a;y>=b;y--){
		for(int q=1;q<=(a-y)/(B+1);q++){
			s[q][y%q]=(s[q][y%q]*pw[q+1]+ev[y][q])%mod;
			f[y]=(f[y]+s[q][y%q])%mod;
		}
		if(!f[y])	continue;
		if(y==b)	break;
		for(int k=1,x=y%k;k<=min(B,min(m,y));k++,x=y%k)
			if(x>=b)	f[x]=(f[x]+f[y]*pw[k-x-1])%mod;
		for(int q=1;q<=y/(B+1);q++){
			int L=max(B+1,y/(q+1)+1);
			int R=min(m,y/q);
			if(L>R)	continue;
			int mx=y-L*q,mn=y-R*q-q;
			if(mx<b)	continue;
			int c=f[y]*pw[L*(q+1)-y-1];
			ev[mx][q]=(ev[mx][q]+c)%mod;
			if(mn>=b){
				c=c*pw[(q+1)*(R-L+1)]%mod;
				ev[mn][q]=(ev[mn][q]-c+mod)%mod;
			}
		}
	}
	cout<<f[b]<<endl;
	return 0;
}
signed main(){
	// freopen("in.in","r",stdin);
	// freopen("out.out","w",stdout);
	pw[0]=1;
	for(int i=1;i<N;i++)
		pw[i]=pw[i-1]*2%mod;
	int T;
	cin>>T;
	while(T--)
		Main();
	return 0;
}
```

PS：用 $dp(i,j)$ 代替了 $dp_{i,j}$ 的写法，感觉清楚一点。
