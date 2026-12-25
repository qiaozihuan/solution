# Solution

$01$ Trie 上节点数的定义为：存在多少个 $01$ 字符串，满足他可能是一个合法字符串的前缀。

把基本字符改为 $01$ 和 $0$。

一个前缀可以由若干个基本字符拼接而成，**也有可能最后用了一半的 $01$**。

先只考虑 $01$ 拼接。假设有 $x$ 个 $01$ 和 $y$ 个 $0$，则方案是 $\binom{x+y}{x}$。

所以这类总的方案就是 $\sum_{i=0}^{c_{01}} \sum_{j=0}^{c_0} \binom{i+j}{i}$。发现内层实际上就是 $\binom{i+c_0+1}{i+1} = \binom{i+c_0+1}{c_0}$，再求一次和是 $\binom{c_0+c_{01}+2}{c_0+1} - 1$。

你还要减去钦定全串时末尾不是 $01$。这比较简单，就是 $\binom{c_{01}+c_0-1}{c_{01}}$。以及把 $01$ 全部用光了但是 $0$ 还没用光，就是 $\sum_{j=0}^{c_0-1} \binom{j+c_{01}}{c_{01}} = \binom{c_0+c_{01}}{c_{01}+1}$。

而一个前缀什么时候一定要用一半的 $01$ 呢？那就是 $0$ 已经不够用了。所以说，就是 $\sum_{i=0}^{c_{01}-1} \binom{c_0 + i}{ i }$，这个东西求和得到 $\binom{c_0+c_{01}}{c_0+1}$。

所以说！答案就是 $\binom{c_0+c_{01}+2}{c_0+1} - 2 - \binom{c_{01}+c_0-1}{c_{01}} - \binom{c_0+c_{01}}{c_{01}+1} + \binom{c_0+c_{01}}{c_0+1}$。

其中 $c_0=m-n$，$c_{01} = n$。

题目给了你一个 $2 \times 10^7$ 的模数，说明可以直接用 Lucas 定理算组合数。复杂度可以认为是 $O(1)$ 算一次。

芝士袋蚂：

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=2e7+10,MOD=18888913;
int T,frac[MAXN],inv[MAXN];
int qpow(int base,int p) {
	int ans=1;
	while(p) {
		if(p&1) ans=ans*base%MOD;
		base=base*base%MOD,p>>=1;
	}
	return ans;
}
int cc(int u,int d) {
	if(u>d) return 0;
	return frac[d]*inv[u]%MOD*inv[d-u]%MOD;	
}
int C(int u,int d) {
	if(u<0||u>d) return 0;
	if(u==0&&d==0) return 1;
	return cc(u%MOD,d%MOD)*C(u/MOD,d/MOD)%MOD;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>T;
	frac[0]=1; ffor(i,1,MOD-1) frac[i]=frac[i-1]*i%MOD;
	inv[MOD-1]=qpow(frac[MOD-1],MOD-2);
	roff(i,MOD-2,0) inv[i]=inv[i+1]*(i+1)%MOD;
	int ans=0;
	while(T--) {
		int n,m,c01,c0;
		cin>>n>>m,c01=n,c0=m-n;
		if(c0<0) continue ;	
		int res=((C(c0+1,c0+c01+2)-C(c01,c01+c0-1)-C(c01+1,c0+c01)+C(c0+1,c0+c01)-2)%MOD+MOD)%MOD;
		ans^=res;
	}
	cout<<ans;
	return 0;
}
```
