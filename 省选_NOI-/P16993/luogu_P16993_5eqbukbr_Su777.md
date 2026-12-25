在最坏情况下，Julia 肯定每局都会输。否则就是扩大 Julia 的领先优势，一定不优。

这样，Julia 的分数就变成了定值。设在当前局中，最大分数为 $M$，一共有 $x$ 个，那么选择最少的 $\lceil \cfrac{x}{2} \rceil$ 个人去误导 Julia，其他所有人都正确选择，分数加 $1$，这样的方案肯定是最优的。

考虑把一堆人的分数都加 $1$ 难以考虑，由于只关心分数之间的大小关系，不妨把规则改成选择正确则分数不变，选择错误则分数减 $1$，这样每一局，分数序列发生的变化就是：

- Julia 的分数减去 $1$。
- 其余所有分数等于最高分 $M$ 的 $x$ 个人当中，有 $\lceil \cfrac{x}{2} \rceil$ 个人的分数减去 $1$。

考虑模拟一些情况。假设有 $x$ 个最高分，那么最高分人数会从 $x$ 变成 $x-\lceil \cfrac{x}{2} \rceil=\lfloor \cfrac{x}{2} \rfloor$，再变成 $\lfloor \cfrac{\lfloor \cfrac{x}{2} \rfloor}{2} \rfloor$……

因此经过 $\log_2 x + 1$ 轮，最高分人数会变成 $0$，所有此前的最高分 $M$ 分的人都变成了 $M-1$ 分，而 Julia 每一轮都被减了 $1$ 分，一共减掉了 $\log_2 x + 1$ 分。

那么按最高分从大到小枚举这个过程，每一次判断 Julia 的分数减去 $\log_2 x + 1$ 和最高分减去 $1$ 的大小关系，如果 Julia 保持领先则进行操作，否则代表这一批操作结束前，游戏就已经结束，答案是 Julia 的分数减去当前的最高分，因为每过一局最高分就会加上 $1$。

这部分的暴力代码：

```cpp
#include <bits/stdc++.h>
using namespace std;

typedef long long ll;
const int N = 1e5 + 10;
ll n, lg[N], p[N], tot, v[N];
unordered_map<ll, int> cnt;
int main() {
	scanf("%lld", &n);
	lg[0] = -1;
	for (int i = 1; i <= n; i ++) {
		scanf("%lld", &p[i]);
		lg[i] = lg[i >> 1] + 1;
	}
	sort(p + 1, p + n + 1, greater<ll>());
	for (int i = 2; i <= n; i ++) {
		if (i == 2 || p[i] != p[i - 1])
			v[++tot] = p[i];
		cnt[p[i]] ++;
	}
	ll maxval = v[1], pos = 1;
	ll p1 = p[1], ans = 0;
	while (p1 >= maxval) {
		if (p1 - (lg[cnt[maxval]] + 1) >= maxval - 1) {
			cnt[maxval - 1] += cnt[maxval];
			p1 -= lg[cnt[maxval]] + 1;
			ans += lg[cnt[maxval]] + 1;
			maxval --;
		} else {
			ans += p1 - maxval;
			break;
		}
	}
	printf("%lld\n", ans);
	return 0;
}

```

然后发现有很多操作是可以合并的，最高分维护初始序列中出现过的两个值中间时，最大值的出现次数一直没有变化，所有的累加操作都可以批量完成（这是第一个优化）。

这样跳到不能再跳之后，再二分找到最终的最高分，批量计算这一段操作的贡献（这是第二个优化）。

```cpp
#include <bits/stdc++.h>
using namespace std;

typedef long long ll;
const int N = 1e5 + 10;
ll n, lg[N], p[N], tot, v[N];
unordered_map<ll, ll> cnt;
int main() {
	scanf("%lld", &n);
	lg[0] = -1;
	for (int i = 1; i <= n; i ++) {
		scanf("%lld", &p[i]);
		lg[i] = lg[i >> 1] + 1;
	}
	sort(p + 1, p + n + 1, greater<ll>());
	for (int i = 2; i <= n; i ++) {
		if (i == 2 || p[i] != p[i - 1])
			v[++tot] = p[i];
		cnt[p[i]] ++;
	}
	ll maxval = v[1], pos = 1;
	ll p1 = p[1], ans = 0;
	while (p1 >= maxval) {
		if (pos < tot) { // 第一个优化
			ll dt = (lg[cnt[maxval]] + 1) * (maxval - v[pos + 1]);
			if (p1 - dt >= v[pos + 1]) {
				cnt[v[pos + 1]] += cnt[maxval];
				p1 -= dt;
				ans += dt;
				maxval = v[pos + 1]; pos ++;
				continue;
			}
		}
		ll sig = lg[cnt[maxval]] + 1;
		if (p1 - sig < maxval - 1) {
			ans += p1 - maxval;
			break;
		}
        // 第二个优化
		ll L = -1e18, R = maxval, ret = maxval; // 注意二分左端点 -inf
		while (L <= R) {
			ll mid = (L + R) >> 1;
			ll dt = sig * (maxval - mid);
			if (p1 - dt >= mid) {
				ret = mid;
				R = mid - 1;
			} else {
				L = mid + 1;
			}
		}
		p1 -= sig * (maxval - ret);
		ans += sig * (maxval - ret);
		maxval = ret;
		ans += p1 - maxval;
		break;
	}
	printf("%lld\n", ans);
	return 0;
}

```
