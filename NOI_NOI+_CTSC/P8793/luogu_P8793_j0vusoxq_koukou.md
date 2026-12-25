考虑这个拼接顺序是怎么影响答案的，显然是上一个字符串的末尾和这一个字符串的开头会拼出新的 `owo`，所以一个字符串内部的 `owo` 可以直接统计掉，接着就不用管了。

你发现 `owo` 只有这三种拼接方式：
- `ow` 拼上 `o`；
- `o` 拼上 `wo`；
- `o` 拼上 `w` 拼上 `o`。

第三个比较特别，因为它涉及到了三个字符串，我们先考虑前两个。

不妨将一个字符串的开头分为三类：
- $0$：不能接在任何结尾后面（即都不会产生贡献）；
- $1$：以 `wo` 开头，需要前面以 `o` 结尾；
- $2$：以 `o` 开头，需要前面以 `wo` 结尾。

结尾也可以分为三类：
- $0$：不能产生任何跨边界的 `owo`；
- $1$：以 `o` 结尾，需要后面以 `wo` 开头；
- $2$：以 `ow` 结尾，需要后面以 `o` 开头。

能够产生的贡献只有对应数字的结尾和开头的匹配（$0$ 除外）。设普通字符串共 $sum$ 个，最后被分成 $t$ 段（一段是指段内相邻两个拼接均可以产生贡献），则跨边界产生的答案为 $sum-t$。

你考虑怎么算这个 $t$：
- 对于开头为 $0$ 的字符串，它只能自己新开一段，设有 $q$ 个；
- 开头是 $1$ 的必须接在结尾是 $1$ 的后面，如果不够用就要自己新开一段，于是个数为 $\max(0,l_1-r_1)$；
- 同理，$2$ 的个数为 $\max(0,l_2-r_2)$。

把三个加起来就可以了吗？肯定是不够的，你考虑一个特殊情况，就是所有的 $1$ 或 $2$ 可以恰好匹配完成，这样你算出来是 $0$，但是它必须有一个数作为端头。

具体的，对于以下两种情况都需要增加端头：
- $1\to2$ 和 $2\to1$ 的开头结尾恰好匹配，形成一个类似闭环的东西；
- $1\to1$ 自己可以匹配，或者 $2\to2$ 自己可以匹配。

然后这就做完了，但是别忘了还有种情况我们没有处理！

你考虑 `o` 拼 `w` 拼 `o` 到底是在干什么，如果把这个 `w` 忽略掉就是允许一个尾部 $1$ 拼上一个开头 $2$，也就是消耗一个尾部 $1$ 和开头 $2$，即提供一个开头 $1$ 和尾部 $2$。

假设我们用了 $x$ 个 `w`，本质就是让 $l_1$ 和 $r_2$ 都加上 $x$，带回去算即可。

那么 $x$ 最优取多少呢？你考虑这个函数：

$$
t(x)=q+\max(0,l_1+x-r_1)+\max(0,l_2-r_2- x)+\dots
$$

你发现这是个分段函数，只需要检查 $0,r_1-l_1,l_2-r_2,k$ 附近的几个点即可。

:::success[代码]{open}
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 1e6 + 5;
string s;
ll ans1, ans2;
int n, k, sum, cnt[3][3];
int getl()
{
	if(s[0] == 'o') return 2;
	if(s[0] == 'w' && s[1] == 'o') return 1;
	return 0;
}
int getr(int len)
{
	if(s[len - 1] == 'o') return 1;
	if(len >= 2 && s[len - 2] == 'o' && s[len - 1] == 'w') return 2;
	return 0;
}
ll calc(ll x)
{
	ll l1 = cnt[1][0] + cnt[1][1] + cnt[1][2] + x;
	ll l2 = cnt[2][0] + cnt[2][1] + cnt[2][2];
	ll r1 = cnt[0][1] + cnt[1][1] + cnt[2][1];
	ll r2 = cnt[0][2] + cnt[1][2] + cnt[2][2] + x;
	ll q = cnt[0][0] + cnt[0][1] + cnt[0][2];	
	ll t = q + max(0ll, l1 - r1) + max(0ll, l2 - r2);	
	bool has1 = (l1 > 0 || r1 > 0);
	bool has2 = (l2 > 0 || r2 > 0);
	if(x > 0 || cnt[1][2] > 0 || cnt[2][1] > 0)
	{
		if((has1 || has2) && cnt[0][1] + max(0ll, l1 - r1) + cnt[0][2] + max(0ll, l2 - r2) == 0) t++;
	}
	else
	{
		if(has1 && cnt[0][1] + max(0ll, l1 - r1) == 0) t++;
		if(has2 && cnt[0][2] + max(0ll, l2 - r2) == 0) t++;
	}	
	return sum - t;
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
//	freopen(".in", "r", stdin);
//	freopen(".out", "w", stdout);
	cin >> n;
	for(int i = 1; i <= n; i++)
	{
		cin >> s;
		int len = s.size();
		for(int j = 0; j + 2 < len; j++)
        {
			if(s[j] == 'o' && s[j + 1] == 'w' && s[j + 2] == 'o') ans1++;
        }
		if(len == 1 && s[0] == 'w') k++;
        else
        {
    		int l = getl();
    		int r = getr(len);
    		cnt[l][r]++;
    		sum++;
        }
		ll l1 = cnt[1][0] + cnt[1][1] + cnt[1][2];
		ll l2 = cnt[2][0] + cnt[2][1] + cnt[2][2];
		ll r1 = cnt[0][1] + cnt[1][1] + cnt[2][1];
		ll r2 = cnt[0][2] + cnt[1][2] + cnt[2][2];
		ll p1 = r1 - l1, p2 = l2 - r2;
		vector<ll> check;
		check.push_back(0);
		check.push_back(1);
		check.push_back(k);
		for(ll j = p1 - 2; j <= p1 + 2; j++) check.push_back(j);
		for(ll j = p2 - 2; j <= p2 + 2; j++) check.push_back(j);
		ll mx = -1;
		for(auto x : check)
        {
			if(x >= 0 && x <= k) mx = max(mx, calc(x));
        }
		ans2 = mx;
		cout << ans1 + ans2 << "\n";
	}
	return 0;
}
```
:::
