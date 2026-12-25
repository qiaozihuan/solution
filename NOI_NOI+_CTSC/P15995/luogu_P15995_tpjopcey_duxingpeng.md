很神的题啊！  
模拟赛加强到了 $m \le 10^9,k \le 10^7$，算是爆了个标？贡献一个 $\mathcal{O}(k+\sqrt{k}\log m)$ 的做法。
## $\mathcal{Description}$
:::info[题意]
有若干个袋子，每个袋子里有 $k$ 枚金币，所有真币质量完全相同，所有假币质量完全相同，假袋中全是假币，其余袋子中全是真币，假币质量严格大于真币，但初始时真假币质量和质量差均未知。  
**注意，袋子数不是一定的，你要求出袋子数的最大合法值，以下假设有 $n$ 个袋子**。  
定义一次对 $n$ 个袋子的检查如下：  
> 你可以用天平最多称 $m$ 次，**但你要固定一个方案称**。具体地，一个方案可以被描述为第 $i(1 \le i \le m)$ 次称量，左右盘分别放了 $l_{i,j}$，$r_{i,j}$ 个 $j(1 \le j \le n)$ 袋子里的金币。**每次称量，你需要保证每个袋子放的金币数不超限，同时左右盘金币总数相同**。  
> **不同次称量可以重复使用同一枚金币，且每枚金币所属袋子已知**。每次称量后，你可以得到左右盘的质量差，区分正负。你需要利用这些信息，判断出哪一袋金币是假的。

如果存在一种方案可以找出 $n$ 袋中的假袋子，就称你对 $n$ 个袋子的检查是成功的。现在给定称量次数 $m$ 和每袋金币数 $k$，求能成功检查的 $n$ 的最大值，对 $998244353$ 取模。
:::
## $\mathcal{Analysis}$
不妨令假币袋编号为 $p$，第 $j$ 袋一个金币质量为 $w_j$，真币质量为 $w$，真假币质量差为 $\delta$。  
显然用满 $m$ 次天平一定最优。考察一次有效的称量 $i$，信息是：
$$\Delta W_i = W_{i,l} - W_{i,r} = \displaystyle \sum_{j = 1}^{n}{w_j \times l_{i,j}} - \displaystyle \sum_{j = 1}^{n}{w_j \times r_{i,j}}$$
$$= \displaystyle \sum_{j = 1}^{n}{w_j \times (l_{i,j} - r_{i,j})}$$
刻画一下题目的条件  
$$\forall 1 \le i \le m,1 \le j \le n,l_{i,j} + r_{i,j} \le k$$
$$\forall 1 \le i \le m,\displaystyle \sum_{j = 1}^{n}{l_{i,j}} = \displaystyle \sum_{j = 1}^{n}{r_{i,j}}$$
考虑两边总数相等的限制有什么用，移项得
$$\displaystyle \sum_{j = 1}^{n}{(l_{i,j} - r_{i,j})} = 0$$
于是
$$\Delta W_i = w \displaystyle \sum_{j = 1}^{n}{(l_{i,j} - r_{i,j})} + \delta \times (l_{i,p} - r_{i,p})$$
$$ = \delta \times (l_{i,p} - r_{i,p})$$
**因此第 $i$ 次称量结果只与假袋 $p$ 的差值 $l_{i,p} - r_{i,p}$ 有关，比例系数是未知正数 $\delta$**。因此不妨对于每个袋子 $j$，记 $a_j = (l_{i,j} - r_{i,j})$，则观察到的结果向量为 $\Delta W = (\Delta W_i) = \delta \cdot a_p$，其中 $1 \le i \le m$。也就是说，我们实际得到的只是假袋对应序列 $a_p$ 乘上一个未知正数 $\delta$。  
考虑什么时候一定无法成功检查。由于 $\delta>0$ 完全未知，我们无法从结果中区分“序列 $a_p$ 乘 $\delta$ ”和“另一个序列乘上另一个正数”。  
具体来说，如果两个袋子 $p$，$q$ 对应的序列满足$a_p=\lambda a_q(\lambda>0)$，那么当假袋为 $p$ 时，结果为 $\Delta W=\delta a_p=\delta\lambda a_q$；而当假袋为 $q$ 且假币质量差恰好为 $\delta\lambda$ 时，结果也是$\Delta W=(\delta\lambda)a_q$。这两种情况产生完全相同的结果向量，而我们又不知道真实的质量差是多少，因此无法判断假袋到底是 $p$ 还是 $q$。  
**所以，要能够唯一确定假袋，必须保证任意两个袋子的序列 $a_p,a_q$ 都不成正比例，即不存在正数 $\lambda>0$ 使得 $a_p=\lambda a_q$**。  
注意 $\lambda$ 必须为正，因为质量差区分正负，所以如果一正一负是可以根据符号辨别的。还有个 corner case 是全零序列，如果同时有两个袋子都是全零序列，那么无论其中哪一个是假袋，观察到的结果都全是 $0$，同样无法区分。**因此全零序列最多只能出现一次**。  
考虑称量方案对 $a$ 的约束：
$$\sum_{j=1}^n a_j=0.$$
$$\forall 1 \le i \le m,1 \le j \le n,l_{i,j} + r_{i,j} \le k$$
有
$$|a_{i,j}|=|l_{i,j}-r_{i,j}|\le l_{i,j}+r_{i,j}\le k$$ 
于是问题已经转化为了对 $a$ 的选取：
> 在长度为 $m$、每个坐标都在 $[-k,k]$ 内的整数序列中，选出尽可能多的序列 $a$，使得：
> - 所有选出的序列逐项相加为零；
> - 任意两个序列不成正比例；
> - 全零序列最多选一个。
> 
> 求最多能选出多少个序列。这个最大数量就是最大袋子数 $n$。

可以证明序列 $a_i$ 能够反过来构造称量方案：  
令$l_{i,j}=\max(a_{i,j},0),r_{i,j}=\max(-a_{i,j},0)$，此时 $l_{i,j}+r_{i,j}=|a_{i,j}|\le k$，且 $l_{i,j}-r_{i,j}=a_{i,j}$。又因为 $\displaystyle \sum_{j=1}^n a_j=0$，所以$\displaystyle \sum_{j = 1}^n l_{i,j}=\displaystyle \sum_{j = 1}^n r_{i,j}$，满足左右盘总数相等。因此原问题确实等价于选取尽可能多的合法向量组。  
接下来考虑如何达到这个最大数量。把所有非零整数序列按正比例分类，如果两个序列相差一个正数倍，就归为同一个类。显然每类选且只选一个代表最优，所以选出的非零序列数量不可能超过正比例类的总数。更进一步地，每类都选绝对值和最小的代表，而比例系数绝对值相同的两个代表序列一正一负成对出现，完美保证了总和为 $0$！最后再选上全零序列就做完了。  
**因此最大袋子数为 $n_{\max}=1+f(k)$，其中 $f(k)$ 表示所有坐标绝对值不超过 $k$ 的非零 $m$ 元互质组的数量**。加一是因为要选上全零序列。注意这里的互质不要求两两互质，总的 $\gcd$ 为 $1$ 即可。  
现在只剩下计算 $f(k)$。所有坐标绝对值不超过 $k$ 的非零整数序列总数是 $(2k+1)^m-1$，而每个非零序列 $v$ 都可以唯一地写成 $v=d\cdot u$，其中 $d=\gcd(|v_1|,\dots,|v_m|)\ge 1$，$u$ 是那一个代表序列。反过来，由于 $v$ 的每个坐标绝对值都不超过 $k$，那么对应的代表序列 $u$ 的每个坐标绝对值都不超过 $\lfloor\frac{k}{d}\rfloor$。因此，按照最大公因数 $d$ 分类，所有非零序列的总数可以写成
$$(2k+1)^m-1=\sum_{d=1}^k f\!\left(\left\lfloor\frac{k}{d}\right\rfloor\right)$$
这是莫比乌斯反演下取整卷积的经典形式！令 $g(t)=(2t+1)^m-1$，则
$$g(k)=\sum_{d=1}^k f\!\left(\left\lfloor\frac{k}{d}\right\rfloor\right)$$
莫反得
$$f(k)=\sum_{d=1}^k \mu(d)\,g\!\left(\left\lfloor\frac{k}{d}\right\rfloor\right)$$
:::info[莫比乌斯反演下取整卷积的证明]
$$ \displaystyle \sum_{d=1}^{k}\mu(d)\,g\left(\left\lfloor\frac{k}{d}\right\rfloor\right) = \sum_{d=1}^{k}\mu(d) \sum_{e=1}^{\lfloor\frac{k}{d}\rfloor} f\!\left(\left\lfloor\frac{k}{de}\right\rfloor\right) $$
$$ \displaystyle = \sum_{n=1}^{k} f\!\left(\left\lfloor\frac{k}{n}\right\rfloor\right) \sum_{d\mid n}\mu(d) $$
$$ \displaystyle = \sum_{n=1}^{k} f\!\left(\left\lfloor\frac{k}{n}\right\rfloor\right)[n = 1] $$
$$ \displaystyle = f(k) $$
$\square$
:::
于是
$$f(k)=\sum_{d=1}^k \mu(d)\left[\left(2\left\lfloor\frac{k}{d}\right\rfloor+1\right)^m-1\right]$$
所以最终答案就是
$$n_{\max}=1+\sum_{d=1}^k \mu(d)\left[\left(2\left\lfloor\frac{k}{d}\right\rfloor+1\right)^m-1\right]$$
别忘了对 $998244353$ 取模。
## $\mathcal{Optimization}$
直接枚举 $d$ 的复杂度是 $\mathcal{O}(k\log m)$。观察式子，**不难发现 $\left\lfloor\frac{k}{d}\right\rfloor$ 的取值只有 $\mathcal{O}(\sqrt{k})$ 种，因此可以使用整除分块优化**。  
注意到统计贡献时要乘上这一段的莫比乌斯函数和，前缀和一下即可 $\mathcal{O}(1)$ 求出 $\displaystyle\sum_{d=l}^r \mu(d)=pre_r-pre_{l-1}$，其中$pre_x = \displaystyle\sum_{i=1}^x \mu(i)$。  
于是总复杂度降为$\mathcal{O}(k+\sqrt{k}\log m)$ ，轻松通过。
## $\mathcal{Code}$
:::success[]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll N = 1e7 + 5;
#define MOD 998244353
ll m;
ll k;
ll cnt;
ll ans = 1;
ll p[N];
ll mu[N];
ll pre[N];
bitset <N> vis;
inline ll power(ll a,ll x,ll p)
{
	if(!x)
		return 1;
	ll tmp = power(a,x >> 1,p);
	if(x & 1)
		return a % p * tmp % p * tmp % p;
	return tmp * tmp % p;
}
inline void Euler()
{
	mu[1] = 1;
	for(ll i = 2;i < N;++i)
	{
		if(!vis[i])
		{
			p[++cnt] = i;
			mu[i] = -1;
		}
		for(ll j = 1;j <= cnt && i * p[j] < N;++j)
		{
			vis[i * p[j]] = true;
			if(!(i % p[j]))
				break;
			mu[i * p[j]] = -mu[i];
		}
	}
	for(ll i = 1;i < N;++i)
		pre[i] = (pre[i - 1] + mu[i] + MOD) % MOD;
}
inline ll query(ll l,ll r)
{
	if(l > r)
		return 0;
	return (pre[r] - pre[l - 1] + MOD) % MOD;
}
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cout.tie(nullptr);
	Euler();
	cin >> m >> k;
	ll l = 1;
	while(l <= k)
	{
		ll r = k / (k / l);
		ll sum = (power(((k / l) << 1) + 1,m,MOD) - 1 + MOD) % MOD * query(l,r) % MOD;
		ans = (ans + sum + MOD) % MOD;
		l = r + 1;
	}
	cout << ans;
	return 0;
}
```
:::
