# 前言

好题啊，考察 Lucas 定理的应用。

# 思路

先把式子列出来。记 $n=i,k=j$ 时的答案为 $f(n,k)$；$p=2333$。 

$$f(n,k)=(\sum_{i=0}^{k} C_n^i) \bmod p$$

这么大的 $n$ 和这么小的 $p$，看上去要用 Lucas 定理。

直接展开。 

$$f(n,k)=(\sum_{i=0}^{k} C_{\lfloor \frac{n}{p}\rfloor}^{\lfloor \frac{i}{p}\rfloor}\cdot C_{n \bmod p}^{i\bmod p}) \bmod p$$

这一步很关键。发现在 $\lfloor \frac{i}{p}\rfloor$ 固定的时候，对于绝大部分 $\lfloor \frac{i}{p}\rfloor$，它们都跟所有 $C_{n\bmod p}^{j}(0\leq j\leq p)$ 乘了一遍。

把它们放到一起。 

$$f(n,k)=(\sum_{i=0}^{\lfloor \frac{k}{p}\rfloor -1}C_{\lfloor\frac{n}{p}\rfloor}^i\cdot (\sum_{j=0}^{p-1} C_{n\bmod p}^j)\ +\sum_{i=k-k\bmod p}^{k} C_{\lfloor \frac{n}{p}\rfloor}^{\lfloor \frac{i}{p}\rfloor}\cdot C_{n \bmod p}^{i\bmod p}) \bmod p$$
$$=((\sum_{j=0}^{p-1} C_{n\bmod p}^j)\cdot\sum_{i=0}^{\lfloor \frac{k}{p}\rfloor -1}C_{\lfloor\frac{n}{p}\rfloor}^i\ +C_{\lfloor \frac{n}{p}\rfloor}^{\lfloor \frac{k}{p}\rfloor}\cdot\sum_{i=0}^{k\bmod p} C_{n \bmod p}^i) \bmod p$$

然后把一些地方整理成含 $f(n,k)$ 的递归形式。 

$$f(n,k)=f(n\bmod p,p-1)\cdot f(\lfloor\frac{n}{p}\rfloor,\lfloor\frac{k}{p}\rfloor-1)+C_{\lfloor \frac{n}{p}\rfloor}^{\lfloor \frac{k}{p}\rfloor}\cdot f(n\bmod p,k\bmod p)$$

预处理出 $n<p$ 的所有 $f(n,k)$，然后递归计算即可。注意里面的 $C_{\lfloor \frac{n}{p}\rfloor}^{\lfloor \frac{k}{p}\rfloor}$ 也得用 Lucas 定理。

预处理 $O(p^2)$，递归 $O(\log n)$ 层，每层有两次调用预处理 $O(1)$ 和一次算组合数 $O(\log n)$，总复杂度 $O(p^2+t\log^2 n)$，但是常数特别小。

# AC CODE

```cpp
#include <iostream>
#define int long long
using namespace std;

const int MOD=2333;

int c[MOD][MOD];
int pref[MOD][MOD];

int C(int n,int m){
	if(n<MOD && m<MOD){
		return c[n][m];
	}return 1ll*C(n%MOD,m%MOD)*C(n/MOD,m/MOD)%MOD;
}

int f(int n,int k){
	if(k<0) return 0;
	if(n<MOD){
		return pref[n][min(n,k)];
	}return (1ll*f(n%MOD,MOD-1)*f(n/MOD,k/MOD-1)%MOD
				+1ll*C(n/MOD,k/MOD)*f(n%MOD,k%MOD)%MOD)%MOD;
}

signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	for(int i=0;i<MOD;++i) c[i][0]=1;
	for(int i=1;i<MOD;++i){
		for(int j=1;j<=i;++j){
			c[i][j]=(c[i-1][j]+c[i-1][j-1])%MOD;
		}
	}
	for(int n=0;n<MOD;++n){
		pref[n][0]=c[n][0];
		for(int k=1;k<MOD;++k){
			pref[n][k]=(pref[n][k-1]+c[n][k])%MOD;
		}
	}
	int t;
	cin>>t;
	while(t--){
		int n,k;
		cin>>n>>k;
		cout<<f(n,k)<<'\n';
	}
	return 0;
}
```
