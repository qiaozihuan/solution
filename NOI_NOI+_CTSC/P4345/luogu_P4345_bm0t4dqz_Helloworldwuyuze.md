# P4345 [SHOI2015] 超能粒子炮·改

## Des

求：
$$
\sum_{i=0}^k \binom{n}{i} \pmod p
$$
其中 $n,k\le 10^{18}$，$p = 2333$，多组询问。

## Sol

显然，$p$ 很小的情况下是可以使用 $\text{Lucas}$ 定理的。也就是说，我们现在要求：
$$
\sum_{i=0}^k\binom{\left\lfloor\frac{n}{p}\right\rfloor}{\left\lfloor \frac{i}{p} \right\rfloor}\binom{n\mod p}{i\mod p}
$$
注意到前面的 $\left\lfloor\frac{i}{p}\right\rfloor$ 是每 $p$ 个数会修改一次，而后面 $i\mod p$ 每 $p$ 个数一周期。于是枚举 $\left\lfloor \frac{i}{p} \right\rfloor$ 可以得到下式：
$$
\sum_{i=0}^{\left\lfloor\frac{k}{p}\right\rfloor-1} \binom{\left\lfloor \frac{n}{p}\right\rfloor}{i}\sum_{i=0}^{p-1}\binom{n\mod p}{i}
$$
需要注意的是，后面 $\mod p$ 可能会剩下一些凑不齐一个周期的项，因此整个式子还需要加上：
$$
\binom{\left\lfloor\frac{n}{p}\right\rfloor}{\left\lfloor\frac{k}{p}\right\rfloor}\sum_{i = 0}^{k\mod p} \binom{n\mod p}{i}
$$
因此我们记 $g_{i,j} = \sum\limits_{k=0}^j\binom{i}{k}$，于是式子就可以变成：
$$
g_{n\mod p,p-1}\sum_{i=0}^{\left\lfloor\frac{k}{p}\right\rfloor-1} \binom{\left\lfloor\frac{n}{p}\right\rfloor}{i}+\binom{\left\lfloor\frac{n}{p}\right\rfloor}{\left\lfloor \frac{k}{p} \right\rfloor}g_{n\mod p,k\mod p}
$$
其中，$\displaystyle \sum_{i=0}^{\left\lfloor\frac{k}{p}\right\rfloor-1} \binom{\left\lfloor\frac{n}{p}\right\rfloor}{i}$ 可以递归处理，$\displaystyle\binom{\left\lfloor\frac{n}{p}\right\rfloor}{\left\lfloor\frac{k}{p}\right\rfloor}$ 可以使用 $\text{Lucas}$ 定理在 $O(\log)$ 的时间内完成。于是，我们先预处理一个 $p\times p$ 的 $g$ 数组，就可以做到单次询问 $O(\log^2)$ 完成了。

```cpp
using namespace std;
#define int long long
const int INF = 0x3f3f3f3f;
typedef pair<int,int> PII;
typedef pair<int,PII> PIII;
typedef pair<int,bool*> PIB;
const int N = 3e3 + 10;
const int M = 1e5 + 10;
const int p = 2333;
inline int max(int x,int y){ return x<y ? y : x; }
inline int min(int x,int y){ return x<y ? x : y; }

int fact[N], infact[N], g[N][N];
int ksm(int x,int m){
	int ans = 1;
	for(; m; m>>=1, x=x*x%p)	if(m&1)	ans = ans*x%p;
	return ans;
}
int C(int n, int m, int p){
	if(n < m)	return 0;
	return fact[n] * infact[m] % p * infact[n-m] % p;
}
int Lucas(int n, int m, int p){
	if(m == 0)	return 1;
	else	return Lucas(n/p, m/p, p) * C(n%p, m%p, p) %p;
}
void init(int n = p-1){
	fact[0] = 1;
	for(int i=1;i<=n;++i)	fact[i] = fact[i-1] * i % p;
	infact[n] = ksm(fact[n], p-2);
	for(int i=n-1;~i;--i)	infact[i] = infact[i+1] * (i+1) % p;
	for(int i=0;i<=n;++i){
		g[i][0] = 1;
		for(int j=1;j<=n;++j)
			g[i][j] = (g[i][j-1] + C(i, j, p)) % p;
	}
}

int f(int n,int m,int p){
	if(n < p && m < p)	return g[n][m];
	else if(m < p)	return g[n%p][m];
	int res = f(n/p, m/p-1, p), en = Lucas(n/p, m/p, p);
	return (res * g[n%p][p-1] % p + en * g[n%p][m%p] % p) % p;
}

signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0); init();
	int T; cin>>T;
	while(T--){
		int n, m; cin>>n>>m;
		cout<<f(n, m, p)<<endl;
	}
	return 0;
}
```
