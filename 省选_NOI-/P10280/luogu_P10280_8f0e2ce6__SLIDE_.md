NOIP 模拟赛 T2。

设有位置 $A<B<C<D$，下面箭头表示移动。

显然 $B\rarr C,A\rarr B$ 不优于 $A\rarr C$，$A\rarr C,D\rarr B$ 不优于 $A\rarr B,D\rarr C$。

此外 $A\rarr D,C\rarr B$ 不优于 $A\rarr B,C\rarr D$。
:::info[证明]
设 $x=B-A,y=D-C,z=C-B$，则
$$
\begin{aligned}
\left\lceil\frac{x}{k}\right\rceil+\left\lceil\frac{y}{k}\right\rceil\le&\left\lceil\frac{x+y}{k}\right\rceil+1\\
\le&\left\lceil\frac{x+y+z}{k}\right\rceil+\left\lceil\frac{z}{k}\right\rceil
\end{aligned}
$$
故 $A\rarr B,C\rarr D$ 更优。
:::

实际上，上面结论能得出对相邻的 $S_i=1\ne T_i$ 连续段与 $S_i=0\ne T_i$ 连续段匹配，段内的顺序需要我们考虑。~~我在场上只能想到这……~~

注意到 $x,y(x<y)$ 匹配的代价
$$
\begin{aligned}
&\left\lceil\frac{y-x}{k}\right\rceil\\
=&\frac{y-x+[k-(y-x)\bmod k]\bmod k}{k}\\
=&\frac{y-x+(x-y)\bmod k}{k}\\
\end{aligned}
$$
由于没有跨段，则每段往左 / 右匹配的数量都确定，故 $\sum(y-x)$ 固定，问题变成求 $\min\{\sum[(x-y)\bmod k]\}$。

设 $p=x\bmod k$，$q=y\bmod k$，那么 $(x-y)\bmod k\in\{x-y,x-y+k\}$。我们要使 $+k$ 尽量少。`set` 维护 $p$，先找 $\min\limits_{p\ge q} p$，否则使用 $\min p$。

代码。
```cpp
#include <bits/stdc++.h>
#define fi first
#define se second
#define pb push_back
#define eb emplace_back
#define mp make_pair
#define em emplace
#define ppb pop_back
#define fswap(a,b) ((a)^=(b)^=(a)^=(b))
using namespace std;
using ll= long long;
using ull= unsigned long long;
#ifndef ONLINE_JUDGE
template <typename tp>
void _debug(const tp& t) {cerr<<t<<'\n';}
template <typename tp,typename... args>
void _debug(const tp& t, const args&... rest) {cerr<<t<<' ';_debug(rest...);}
#define debug(...) _debug(#__VA_ARGS__ " =", __VA_ARGS__)
#else
#define debug(...) 0
#endif
bool M1;
constexpr int N=100005,H=N<<2,inf=1000000000,mod=1000000007;
int n,k;
map<int,vector<int> > bst[2];
string s,t;
inline void meow() {
	cin>>n>>k>>s>>t; s="@"+s,t="@"+t;
	bst[0].clear(),bst[1].clear();
	ll ans=0;
	for(int i=1;i<=n;i++) if(s[i]^t[i]) {
		if(bst[s[i]^'1'].empty()) bst[s[i]^'0'][i%k].pb(i);
		else {
			auto t=bst[s[i]^'1'].lower_bound(i%k);
			if(t==bst[s[i]^'1'].end()) t=bst[s[i]^'1'].begin();
			ans+=(i-t->se.back()+k-1)/k;
			t->se.pop_back();
			if(t->se.empty()) bst[s[i]^'1'].erase(t);
		}
	}
	cout<<ans<<'\n';
}
bool M2;
int main() {
//	freopen("cows.in","r",stdin);
//	freopen("cows.out","w",stdout);
	cin.tie(nullptr)->sync_with_stdio(false),cout.tie(nullptr);
	int TwT=1;
	while(TwT--) meow();
	cerr<<"\nTime = "<<(signed)(1000*clock()/CLOCKS_PER_SEC)
		<<"ms\nMemory = "<<(signed)((&M1-&M2)/1024/1024)<<"MB";
	return 0;
}
```
