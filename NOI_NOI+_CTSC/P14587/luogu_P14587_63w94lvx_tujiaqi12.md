先把树转化为 **Prüfer 序列**，度数最大的节点即为出现次数最多的数值，叶子节点即为没有出现过的数值。

设转化后的序列为 $a$，由于题目要求的是无根树，所以我们可以钦定根节点必须为 $1$，即 $a_{n-1} = 1$，于是我们需要确定前 $n-2$ 个的数值。

先把节点按照权值排序，枚举众数中权值最大的节点为 $i$，每个众数出现的次数为 $x$，有 $j$ 种众数，有 $k$ 个非叶子也非众数节点，则方案数如下。

设 $c_i$ 表示节点 $i$ 的出现次数，$d_i$ 表示出现 $i$ 次的非众数有 $d_i$ 个，众数集为 $S$。
$$ \begin{align}
&\binom{i-1}{j-1}\times\binom{n-j}{k}\times\frac{(n-2)!}{\prod_{l=1}^{k} c_l!}\times\frac{k!}{\prod_{l=1}^{x-1}d_l!}\\
=& \binom{i-1}{j-1}\times\frac{(n-j)!}{(n-j-k)!}\times(n-2)!\times\frac{1}{\prod_{l\in S}c_l!}\times\frac{1}{\prod_{l=1}^{x-1}d_l!\times\prod_{l\notin S} c_l!}\\
=& \binom{i-1}{j-1}\times\frac{(n-j)!}{(n-j-k)!}\times(n-2)!\times\frac{1}{(x!)^j}\times\frac{1}{\prod_{l=1}^{x-1}d_l!\times\prod_{c_l<x} c_l!}
\end{align}
$$

注意到 $xj \le n-2$，所以这两维总共 $n\log n$ 。所以 $i,x,j,k$ 的枚举量为 $O(n^3\log n)$。$\frac{1}{\prod_{l=1}^{x-1}d_l!\times\prod_{c_l<x} c_l!}$ 可以动态规划，$f_{i,j,k}$ 表示当前 $x=i$，种类数为 $j$，出现次数总和为 $k$，状态数 $O(n^3)$，转移用调和级数均摊可以做到 $O(\log n)$。

时间复杂度 $O(n^3\log n)$。
:::info[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
const ll N = 255,p = 998244353;
ll t,n,a[N + 2],f[N + 5][N + 5][N + 5],len,A[N + 5],I[N + 5],c[N + 5][N + 5],ans;
#define A(x,y) ll z = y;x = (x + z >= p ? x + z - p : x + z) 
ll qpow(ll x,ll y){
	ll res = 1,w = x;
	while(y){
		if(y & 1) res = res * w % p;
		w = w * w % p;
		y >>= 1;
	}
	return res;
}
int main(){
	for(ll i = 0;i <= N;++i) c[i][0] = 1;
	for(ll i = 1;i <= N;++i){
		for(ll j = 1;j <= i;++j){
			c[i][j] = (c[i-1][j] + c[i-1][j-1]) % p;
		}
	}
	A[0] = 1;
	for(ll i = 1;i <= N;++i) A[i] = A[i-1] * i % p;
	I[N] = qpow(A[N],p-2);
	for(ll i = N - 1;i >= 0;i--) I[i] = I[i+1] * (i+1) % p;
	scanf("%lld",&t);
	while(t--){
		ans = 0;
		scanf("%lld",&n);
		len = n - 2;
		for(ll i = 1;i <= n;++i) scanf("%lld",&a[i]);
		sort(a+1,a+n+1);
		for(ll i = 0;i <= n;++i){
			for(ll j = 0;j <= n;++j){
				for(ll k = 0;k <= n;++k){
					f[i][j][k] = 0;
				}
			}
		}
		f[0][0][0] = 1;
		for(ll i = 1;i <= len;++i){
			memcpy(f[i],f[i-1],sizeof(f[i])); 
			for(ll j = 0;j <= n;++j){
				for(ll k = 0;k <= n;++k){
					if(f[i-1][j][k]){
						for(ll x = 1;k + x * i <= n && j + x <= n;++x){
							A(f[i][j+x][k + x * i],f[i-1][j][k]*qpow(I[i],x)%p*I[x]%p);
						}
					}
				} 
			}
		}
		for(ll i = 1;i <= n;++i){
			for(ll x = 1;x <= len;++x){//个数 
				for(ll j = 1;j * x <= len;++j){//j 种类数 
					ll bs = A[len] * qpow(I[x],j) % p;
					ll lim = min(len-x*j,n-j-a[i]);
					for(ll k = 0;k <= lim;++k){//非叶子，非众数的种类数 
						A(ans,c[i-1][j-1] * f[x-1][k][len-x*j] % p * c[n-j][k] % p * A[k] % p * bs % p);
					}
				}
			}
		}
		printf("%lld\n",ans);
	}
	return 0;
}
:::
