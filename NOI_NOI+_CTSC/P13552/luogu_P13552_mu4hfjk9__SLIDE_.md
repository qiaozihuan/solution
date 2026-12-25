首先要发现一件事情，就是最优的方案一定可以形如“先 $\otimes$ 后 $+$”，因为 $(x+y)\otimes z\le z\le(x\otimes y)+z$。

所以答案的结构一定是，将 $a$ 划分成 $k$ 个子序列，子序列内按位与，子序列间相加。

考虑如何划分，考虑拆位贪，从高到低枚举 $b$ 这一位，要使这一位为 1 的子序列尽量多。

:::info[拆位贪为什么是对的？]
假设 $x$ 在 $b$ 位是 1，$y$ 和 $z$ 是 0，因为 $b$ 是从高到低枚举的，那么 $x+(y\otimes z)\ge y+(x\otimes z)$。

假设 $x$ 和 $y$ 在 $b$ 位是 1，$z$ 是 0，那么将它们分成两个子序列时，无论如何都是恰好 1 个在 $b$ 位是 1。

假设三者都是 0，那就没啥好说的。

因此，把划分序列看作将数合并的话，如果在 $b$ 位为 1 的值数量有不同可能，要取尽量多的。
:::

对当前的 $a$ 降序排序，前 $c1$ 个在这位为 1，后面都为 0。

- 首先 $c1=k$ 或 $c1=0$ 先判掉。
- 当 $c1<k$ 时，最优的情况一定是这 $c1$ 个数都独成一个子序列，因为一个 1 和啥在一起都会浪费一个 1。把它们加入答案并删除，$k\larr k-c1$，就变成了一个新的同类问题。
- 当 $c1\ge k$ 时，最优情况同理，所有 0 必须合在一起。现在无论如何都只有一个 0，所以恰有一段在这位为 0，$2^b$ 共贡献 $k-1$ 次。将 $k\cdot 2^b$ 加入答案，$k\larr c1+1$，再将这 $c1$ 个数减去 $2^b$，又变成了一个新的同类问题。

每次处理 $b$ 都减 1，上面总共处理 $\log$ 次，复杂度正确。

```cpp
#include <bits/stdc++.h>
#define fi first
#define se second
#define mid ((l+r)>>1)
#define bmid ((l+r+1)>>1)
#define pb push_back
#define eb emplace_back
#define mp make_pair
#define fswap(a,b) ((a)^=(b)^=(a)^=(b))
using namespace std;
using ll= long long;
#ifndef ONLINE_JUDGE
template <typename tp>
void _debug(const tp& t) {cerr<<t<<'\n';}
template <typename tp,typename... args>
void _debug(const tp& t, const args&... rest) {cerr<<t<<' ';_debug(rest...);}
#define debug(...) _debug(#__VA_ARGS__ " =", __VA_ARGS__)
#else
#define debug(...) 0
#endif
#define int ll
constexpr int N=1000005,H=N<<2,inf=1000000000,mod=1000000007;
int n,a[N];
inline ll gao(int l,int r,int k,int b) {
	debug(l,r,k,b);
	if(b<0) return 0;
	if(k==1) {
		int ret=a[l];
		for(int i=l+1;i<=r;i++)
			ret&=a[i];
		return ret;
	}
	int c1=0;
	for(int i=l;i<=r;i++)
		if((a[i]>>b)&1)
			c1++;
	if(!c1) return gao(l,r,k,b-1);
	if(c1==r-l+1) {
		for(int i=l;i<=r;i++)
			a[i]^=1ll<<b;
		return (1ll<<b)*k+gao(l,r,k,b-1);
	}
	sort(a+l,a+r+1,[&](int x,int y) {
		return (x>>b&1)>(y>>b&1);
	});
	if(c1<k) {
		ll ret=gao(l+c1,r,k-c1,b-1);
		for(int i=l;i<l+c1;i++)
			ret+=a[i];
		return ret;
	}
	ll ret=(1ll<<b)*(k-1);
	for(int i=l;i<l+c1;i++) a[i]^=1<<b;
	for(int i=l+c1+1;i<=r;i++)
		a[l+c1]&=a[i];
	return ret+gao(l,l+c1,k,b-1);
}
void solve() {
	int k;
	cin>>n>>k;
	for(int i=1;i<=n;i++)
		cin>>a[i];
	cout<<gao(1,n,k,29)<<'\n';
}
signed main() {
	cin.tie(nullptr)->sync_with_stdio(false);
	int T;
	for(cin>>T;T--;solve());
	return 0;
}
```
