## Description
数轴上有一动点，初始位置已知，它左边、右边各有一虫洞，动点每次等概率地向左或右移动一单位，问第一次到达虫洞的移动次数期望是多少。
## Solution
不妨设位置 $x$ 的期望是 $f_x$。有两个条件：

1. $x$ 处有虫洞时 $f_x=0$。
2. $x$ 处无虫洞时 $f_x=\frac{1}{2}f_{x-1}+\frac{1}{2}f_{x+1}+1$。

条件 2 变形为 $(f_{x+1}-f_x)-(f_x-f_{x-1})=-2$。

把 $f$ 扩充定义域，构造 $\R$ 上可导函数 $f(x)$，那么上式表明它总能构造出 $f''(x)=-2$。

对它求不定积分（反导数）有 $f'(x)=-2x+C_1$ 进而得出 $f(x)=-x^2+C_1 x+C_2$，其中 $C_1,C_2$ 为某个常数。

也就是说，条件 2 转化为：$f(x)$ 是一个二次项系数为 $-1$ 的二次函数。

再看回条件 1 的两个 $f_x=0$ 限制，其实是给定了 $f(x)$ 两个零点位置。设这两个位置分别为 $a,b$，那么 $f(x)=-(x-a)(x-b)$。

然后做完了，对每次询问用双指针或二分找出前驱和后继虫洞，带入上式即可。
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
constexpr int N=100005,H=N<<2,inf=1000000000,mod=998244353;
int n,q,p[N];
int main() {
	cin.tie(nullptr)->sync_with_stdio(false);
	cin>>n>>n>>q;
	for(int i=1;i<=n;i++)
		cin>>p[i];
	sort(p+1,p+n+1);
	int ans1=0,ans2=0,ans3=0,ans4=mod;
	for(int y;q--;) {
		cin>>y;
		auto it=lower_bound(p+1,p+n+1,y);
		const int ans=(-1ll*(y-*prev(it))*(y-*it))%mod;
		ans1^=ans,ans2+=(ans&1),ans3=max(ans3,ans),ans4=min(ans4,ans);
	}
	cout<<ans1<<'\n'<<ans2<<'\n'<<ans3<<'\n'<<ans4;
	return 0;
}
```
