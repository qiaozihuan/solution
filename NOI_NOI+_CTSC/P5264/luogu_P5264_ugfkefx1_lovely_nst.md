由欧拉公式可得：

$$
e^{ix}=\cos x+i\sin x\\
$$

$$
e^{-ix}=\cos (-x)+i\sin (-x)\\
=\cos x-i\sin x
$$

两式相加、相减，可以得到：

$$
\cos x=\frac{e^{ix}+e^{-ix}}2\\
\sin x=\frac{e^{ix}-e^{-ix}}{2i}
$$

$e^x$ 直接多项式 exp 即可，由于多项式 exp 项数对 $p$ 取模，$i$ 在模 $p$ 意义下为 $\omega_4=g^{\frac{p-1}4}$，其中 $g$ 为原根，在 $p=998244353$ 时 $i\equiv 86583718\pmod {99824353}$。

## AC Code

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 4e6 + 5 , mod = 998244353 , G = 3 , Gi = 332748118 , I = 86583718 , i2 = 499122177;
int power (int x , int y)
{
	int ans = 1;
	while (y)
	{
		if (y & 1) ans = ans * x % mod;
		x = x * x % mod;
		y >>= 1;
	}
	return ans;
}
inline int Mod (int x)
{
	if (x >= mod) return x - mod;
	if (x < 0) return x + mod;
	return x;
}
int rev[N] , a_[N] , b_[N];
void NTT (int n , int *a , int type = 1)
{
	for (int i = 0;i < n;i ++) if (i < rev[i])
		swap (a[i] , a[rev[i]]);
	for (int l = 2 , ml = 1;l <= n;l <<= 1 , ml <<= 1)
	{
		int omega = power (type ? G : Gi , (mod - 1) / l);
		for (int L = 0 , R = l - 1;R < n;L += l , R += l)
		{
			int mid = L + ml , w = 1 , t;
			for (int i = L;i < mid;i ++)
			{
				t = a[i + ml] * w % mod;
				a[i + ml] = Mod (a[i] - t);
				a[i] = Mod (a[i] + t);
				w = w * omega % mod;
			}
		}
	}
}
void init (int n)
{
	int lg = __lg (n);
	for (int i = 0;i < n;i ++)
		rev[i] = (rev[i >> 1] >> 1) | ((i & 1) << (lg - 1));
}
void Mul (int n , int *x , int *a , int *b)
{
	init (n);
	for (int i = 0;i < n;i ++) a_[i] = a[i] , b_[i] = b[i];
	NTT (n , a_);
	NTT (n , b_);
	for (int i = 0;i < n;i ++) x[i] = a_[i] * b_[i] % mod;
	NTT (n , x , 0);
	int inv = power (n , mod - 2);
	for (int i = 0;i < n;i ++) x[i] = x[i] * inv % mod;
}
int n , m , p , lg;
int a[N] , b[N] , f[N] , g[N];
void solve (int l , int r)
{
	if (l == r)
	{
		if (l == 0) f[l] = 1;
		else f[l] = f[l] * power (l , mod - 2) % mod;
		return ;
	}
	int mid = l + r >> 1;
	solve (l , mid);
	int p = (r - l + 1) * 2;
	for (int i = 0;i <= p;i ++) a[i] = b[i] = 0;
	for (int i = l;i <= mid;i ++) a[i - l] = f[i];
	for (int i = l;i <= r;i ++) b[i - l] = g[i - l];
	Mul (p , a , a , b);
	for (int i = mid + 1;i <= r;i ++) f[i] = Mod (f[i] + a[i - l]);
	solve (mid + 1 , r);
}
int A[N];
signed main ()
{
	bool type;
	ios::sync_with_stdio (0) , cin.tie (0) , cout.tie (0);
	cin >> n >> type;
	g[0] = 0;
	for (int i = 0;i < n;i ++) cin >> g[i] , g[i] = g[i] * i % mod * I % mod;
	p = 1;
	while (p <= n) p <<= 1;
	solve (0 , p - 1);
	for (int i = 0;i < n;i ++) A[i] = f[i];
	for (int i = 0;i < p;i ++) f[i] = 0;
	for (int i = 0;i < n;i ++) g[i] = -g[i] + mod;
	solve (0 , p - 1);
	for (int i = 0;i < n;i ++) A[i] = (type ? A[i] + f[i] : A[i] - f[i] + mod) % mod;
	for (int i = 0;i < n;i ++) cout << A[i] * i2 % mod * (type ? 1 : power (I , mod - 2)) % mod << ' ';
	return 0;
}
```
