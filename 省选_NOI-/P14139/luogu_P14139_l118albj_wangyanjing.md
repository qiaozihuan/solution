# Solution

## Step1：转换式子
$$
\sum_{x=1}^{n} \left(\left\lfloor \frac{x^2}{n} \right\rfloor + \left\lfloor \sqrt{nx} \right\rfloor\right)
$$
$$ = \sum_{x = 1}^n \left\lfloor \frac{x^2}{n} \right\rfloor + \sum_{x = 1}^n \left\lfloor \sqrt{nx} \right\rfloor$$

先看左边的算式：

当 $x \in [1,n]$ 时，$\lfloor \frac{x^2}{n} \rfloor \in [0,n]$。

那么：我们可以枚举 $\lfloor \frac{x^2}{n} \rfloor$ 的取值，计算其出现次数。

记：$k_i$ 为 $x$ 满足 $\lfloor \frac{x^2}{n} \rfloor = i$ 的个数。

那原式变为：
$$\sum_{i = 0}^n k_i i$$

若 $\lfloor \frac{x^2}{n} \rfloor = i$ 则：
$$i \le \left\lfloor \frac{x^2}{n} \right\rfloor  <i+1$$
$$in \le x^2<(i+1)n$$
$$\sqrt{in} \le x< \sqrt{(i+1)n}$$
$$\because x \in N \therefore \left\lceil \sqrt{in} \right\rceil \le x < \left\lceil \sqrt{(i+1)n} \right\rceil$$

$$\therefore k_i =  \left\lceil \sqrt{(i+1)n} \right\rceil - \left\lceil \sqrt{in} \right\rceil $$

把 $i = n$ 单独拿出来，得原式为：
$$n + \sum_{i = 0}^{n-1} i(\left\lceil \sqrt{(i+1)n} \right\rceil - \left\lceil \sqrt{in} \right\rceil)$$
$$ = n + \sum_{i = 1}^n (i-1) \left\lceil \sqrt{in} \right\rceil - \sum_{i = 0}^{n-1} i \left\lceil \sqrt{in} \right\rceil$$
$$ = n + \sum_{i = 1}^n i \left\lceil \sqrt{in} \right\rceil - \sum_{i = 0}^{n-1} i \left\lceil \sqrt{in} \right\rceil - \sum_{i = 1}^n\left\lceil \sqrt{in} \right\rceil$$
$$ = n + n^2 - \sum_{i = 1}^n\left\lceil \sqrt{in} \right\rceil$$

再拼上 $\sum_{x = 1}^n \lfloor \sqrt{nx} \rfloor$：

$$n + n^2+ \sum_{i = 1}^n \left\lfloor \sqrt{in} \right\rfloor - \left\lceil \sqrt{in} \right\rceil$$
$$ = n^2 + \sum_{i = 1}^n 1 + \left\lfloor \sqrt{in} \right\rfloor - \left\lceil \sqrt{in} \right\rceil$$
$$ = n^2 + \sum_{i = 1}^n [in = x^2 ](x \in Z)$$

## Step2：求答案
那么：$i$ 就把一部分分给 $n$ 让 $n$ 为平方数，然后补完后 $i$ 也是平方数。

也就是说：$i = k y^2$，$k,y$ 满足 $k n  = x^2 (x \in Z),y \in N_{+}$。

记：
$$n = \prod_{i = 1} ^ k p_i ^ {\alpha_i}$$

那么，补完后，$\forall \alpha_i \bmod2 = 0$。

那么：

$$k_{\min} = \prod_{i = 1} ^ k p_i ^ {\alpha_i \bmod 2}$$

试枚举 $y$。
$$i \in [1,n] \therefore ky^2 \in [1,n] \therefore y \in [1, \sqrt{\frac{n}{k_{\min}}}]$$

记：$M = \sqrt{\frac{n}{k_{\min}}}$。

那么：最终的答案为 $M + n^2$。

那么现在的难点为求 $M$。

发现：
$$M = \prod_{i =  1}^n p_i^{\left\lfloor \frac{\alpha_i}{2} \right\rfloor}$$

那就是说：如果 $p_i$ 对 $M$ 有贡献，那么 $\alpha_i \ge 2$。

枚举 $p_i \in [2,n^{\frac{1}{3}}]$，剩下来的就至多有两个质因子，可以写为 $p_x p_y$。

那么：只有 $p_x = p_y$ 才有用，那只用判一下 $p_xp_y$ 是不是平方数即可。

# Step3：分析时间复杂度

$[1,n]$ 中，质数约有 $\frac{n}{ \ln n}$ 个。

那么，时间复杂度：

$$O(T\frac{n^{\frac{1}{3}}}{\ln n})$$

足以通过本题。

# Code
短小精悍。
```cpp
#include<cstdio>
#include<cmath>
#define ll long long
const ll P = 1e9+7;
const int N = 1e6+5;
ll pri[N],cnt;
bool vis[N];
inline void init(int n){
	for(int i = 2;i<=n;++i){
		if(vis[i]) continue;
		pri[++cnt] = i;
		for(int j = 1;i*j<=n;++j) vis[i*j] = true;
	}
}
inline void Solve(void){
	ll n;
	std::scanf("%lld",&n);
	ll M = 1,tmp = n;
	for(int i = 1;pri[i]*pri[i]*pri[i]<=tmp;++i){
		int cnt = 0;
		while(tmp % pri[i] == 0) ++cnt,tmp /= pri[i];
		for(int j = 1;j<=cnt>>1;++j) M *= pri[i],M %= P;
	}
	ll tmp2 = std::sqrt(tmp);
	if(tmp2*tmp2 == tmp) M *= tmp2,M %= P;
	ll ans = ((n%P)*(n%P) + M) % P;
	std::printf("%lld\n",ans);
}
int main(){
	init(1e6);
	int T ;
	std::scanf("%d",&T);
	while(T--) Solve();
	return 0;
}


```
