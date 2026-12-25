傻了，连换维都没想到。

显然以物品数量为维度可以设计一个愚蠢的 dp，令 $dp_n$ 表示要确认 $n$ 个物品所需的最小天数，有转移 $dp_n=\min\limits_{k=1}^{n-1}\set{\max(dp_k+B,dp_{n-k}+A)}$，通过决策单调性等手段可以优化到 $O(Tn)$，但已经是这个做法的极限了，因为状态数本身爆炸了。换维的思想基于一个观察：

- 确定 $n$ 个物品的天数不会超过 $B\log_2 n$。

其实从上述递推式就可以观察到，每次令 $k=n/2$ 就能确定的取到这个上界。

那我们将 dp 换到天数维，令 $f(x)$ 表示 $x$ 天最多能确定多少物品，不妨设这个上界为 $n$，假设第一次尝试了 $t$ 个物品，如果结果是阳性那么需要在剩下的 $x-B$ 天确认，需要满足 $t\le f(x-B)$，如果是阴性需要在 $x-A$ 天确认 $n-t$ 个物品，需要有 $n-t\le f(x-A)$，则 $n=t+(n-t)\le f(x-B)+f(x-A)$，因此得到转移 $f(x)=f(x-B)+f(x-A)$，这个上界显然也是可以取到了，第一天问 $f(x-B)$ 个即可。考虑边界，如果 $x<A$ 就没时间问了，只能确认一个 $1$ 个食物。综上：

$$
f(x)=
\begin{cases}
1 & x<A \\
f(x-B)+f(x-A) & \mathrm{otherwise}.
\end{cases}
$$

这个东西就很简洁了，答案就是满足 $f(m)\ge n$ 的最小 $m$。不妨二分答案为 $m$，我们希望快速求解 $f(m)$ 的值，满足 $m\le B\log_2 n$。显然这个递推可以看成类似决策树的结构，如果不将值相同的项合并这就构成了一棵严格二叉树，每个非叶节点都有两个子节点，最后的结果就是叶子节点的个数，根据经典结论叶子节点个数 $=$ 非叶节点个数 $+1$，用点边容斥容易证明。因此只需要算非叶节点的数量就好了，考察值为 $m-xA-yB\ge A$ 的点有多少个，看成格路计数不难发现有 $\binom{x+y}{y}$ 个。注意到因为 $m\le B\log_2 n$，有 $y\le \log_2 n$，不妨枚举 $y$，解出 $x$ 的上界 $X=\lfloor(m-yB)/A\rfloor-1$，于是答案就是：

$$
\sum_{x=0}^X\binom{x+y}{y}=\sum_{x^\prime=y}^{X+y}\binom{x^\prime}{y}=\binom{X+y+1}{y+1}
$$

直接暴力计算组合数即可。时间复杂度 $O(T\log^3 n)$，可以通过预处理一些 $\binom{a}{b}$ 中 $b$ 比较大的组合数来优化到 $O(T\log^2 n)$。

:::success[代码]
偷懒写了 $3\log$。
```cpp
#include <bits/stdc++.h>
#define bint __int128

using namespace std;

typedef long long ll;
const ll INF=2e18;
ll n,A,B;

ll binom(ll a,ll b)
{
	bint ans=1;
	for (ll i=a,j=1;j<=b;i--,j++)
	{
		ans*=i, ans/=j;
		if (ans>n) return INF;
	}
	return ans;
}

bool check(ll m)
{
	ll ans=1;
	for (int y=0;;y++)
	{
		if (ans>=n) return true;
		ll X=(m-B*y)/A-1; if (X<0) return false;
		ans+=binom(X+y+1,y+1); 
	}
	return (ans>=n);
}

void solve(int _)
{
	cin >> n >> A >> B;
	ll l=0, r=B*(__lg(n)+1),res=-1;
	while (l<=r)
	{
		ll mid=l+(r-l)/2;
		if (check(mid)) res=mid, r=mid-1;
		else l=mid+1;
	}
	cout << "Case #" << _ << ": " << res << "\n";
}

int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	int T; cin >> T; for (int _=1;_<=T;_++) solve(_);
	return 0;
}
```
:::
