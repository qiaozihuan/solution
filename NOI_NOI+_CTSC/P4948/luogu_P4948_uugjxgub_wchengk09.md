先考虑如下问题：给定生成函数 $F(x)$ 和常数 $k$，设 $f_i=[x^i]F(x)$，求

$$\sum_{i=0}^{+\infty}f_ii^k$$

直接计算这个式子较为困难，考虑上式关于 $k$ 的 EGF：

$$\sum_{k=0}^{+\infty}\frac{t^k}{k!}\sum_{i=0}^{+\infty}f_ii^k$$

交换求和顺序：

$$\sum_{i=0}^{+\infty}f_i\sum_{k=0}^{+\infty}\frac{(it)^k}{k!}$$

$$=\sum_{i=0}^{+\infty}f_ie^{it}$$

$$=F(e^t)$$

因此，如果我们想对于一个生成函数 $F(x)$ 计算 $\sum\limits_{i=0}^{+\infty}i^k[x^i]F(x)$，只需要代入 $x=e^t$，最后取出 $[\frac{t^k}{k!}]$ 项系数即可。

***

有了这一技巧，我们就可以轻松解决本题了。

考虑构造生成函数 $F(x)=\sum\limits_{i=1}^n a^ix^i=\frac{1-(ax)^{n+1}}{1-ax}-1$，容易发现所求即为 $\sum\limits_{i=0}^{+\infty}i^k[x^i]F(x)$。

代入 $x=e^t$：

$$[\frac{t^k}{k!}]F(e^t)$$

$$=[\frac{t^k}{k!}]\frac{1-(ae^t)^{n+1}}{1-ae^t}-1$$

$$=[\frac{t^k}{k!}]\frac{1-a^{n+1}e^{(n+1)t}}{1-ae^t}-1$$

将分子和分母分别展开到 $k$ 次项，然后多项式求逆即可。时间复杂度 $O(k\log k+\log n)$。

由于我懒得写 MTT，因此我直接写了一个 $O(k^2)$ 的多项式求逆，也能通过本题。

```cpp
#include <bits/stdc++.h>
using namespace std;
using PO = vector<int>;
using ll = long long;
const int MAXN = 2005;
const int MOD = 1e9 + 7;
ll n;
int a,k;
int fac[MAXN],invfac[MAXN];

inline void add_eq(int &x,int d){
    x += d;
    if (x >= MOD)x -= MOD;
}
inline int add(int x,int y){add_eq(x,y); return x;}
inline void sub_eq(int &x,int d){add_eq(x,MOD - d);}
inline int sub(int x,int y){sub_eq(x,y); return x;}

int qpow(int a,ll b){
    int ans = 1;
    while (b){
        if (b & 1)ans = (ll)ans * a % MOD;
        b >>= 1;
        a = (ll)a * a % MOD;
    }
    return ans;
}

inline int C(int n,int m){
    return (ll)fac[n] * invfac[n - m] % MOD * invfac[m] % MOD;
}

void init(){
    fac[0] = 1;
    for (int i = 1;i < MAXN;i ++)fac[i] = (ll)fac[i - 1] * i % MOD;
    invfac[MAXN - 1] = qpow(fac[MAXN - 1],MOD - 2);
    for (int i = MAXN - 2;i >= 0;i --)invfac[i] = (ll)invfac[i + 1] * (i + 1) % MOD;
}

PO operator * (PO a,PO b){
	PO ans(a.size() + b.size() - 1);
	for (size_t i = 0;i < a.size();i ++)
		for (size_t j = 0;j < b.size();j ++)
			add_eq(ans[i + j],(ll)a[i] * b[j] % MOD);
	return ans;
}

PO inv(PO p){
	PO ans(p.size());
	int inv = qpow(p[0],MOD - 2);
	for (size_t i = 0;i < p.size();i ++){
		int val = (i == 0);
		for (size_t j = 1;j <= i;j ++)sub_eq(val,(ll)p[j] * ans[i - j] % MOD);
		ans[i] = (ll)val * inv % MOD;
	}
	return ans;
}

int main(){
    init();

	scanf("%lld%d%d",&n,&a,&k);
	PO p(k + 2),q(k + 2);
	int b = qpow(a,n + 1);
	for (int i = 0,pw = 1;i <= k + 1;i ++,pw = (ll)pw * (n % MOD + 1) % MOD)p[i] = (ll)b * pw % MOD * invfac[i] % MOD;
	for (int i = 0;i <= k + 1;i ++)q[i] = (ll)a * invfac[i] % MOD;
	if (a == 1)p.erase(p.begin()),q.erase(q.begin());
	else sub_eq(p[0],1),sub_eq(q[0],1);
	q = inv(q);
	int ans = 0;
	for (int i = 0;i <= k;i ++)add_eq(ans,(ll)p[i] * q[k - i] % MOD);
	if (k == 0)sub_eq(ans,1);
	printf("%lld\n",(ll)ans * fac[k] % MOD);
    return 0;
}
```
