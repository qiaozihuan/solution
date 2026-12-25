好题。但是在任务计划待了半年多了，现在才做出来。

把信心值看成数轴上的点，初始在位置 $k$。每做一题，若当前信心值等于题目要求的 $c$，就做对并右移一步，即 $x\to x+1$；否则做错并左移一步，即 $x\to x-1$。

于是题目等价于：数轴上某些整数位置允许右移，其余时候只能左移，问从 $k$ 出发最多能右移几步。

记 $cnt_c$ 为 $c$ 的出现次数。只有 $cnt$ 连续大于 $0$ 的位置才能形成一条连续右移的通道。也就是说，如果有一段 $[l,r]$ 满足其中所有 $cnt_i>0$，那么只要能到达 $l$，就可以沿着这段一路做到 $r+1$。如果中间某个值缺失，就无法从缺失位置继续向右。

同一个位置有多道题也有用。比如当前位置是 $x$，做出一道 $c=x$ 的题后会到 $x+1$。如果还想继续做另一道 $c=x$ 的题，可以先故意做错一道题回到 $x$，再做这道题。

接下来考虑最多可能做对到哪个题目要求值。设这个上界为 $top$。

如果 $cnt_k>0$，那么从 $k$ 开始可以向右做题。于是从 $k$ 出发一直向右扩展，直到遇到第一个 $cnt=0$ 的位置，最后一个 $cnt>0$ 的位置就是 $top$。

如果 $cnt_k=0$，那么第一步一定做不出来，信心值只能变成 $k-1$。之后由于没有 $c=k$ 的题，不可能从 $k$ 再向右走，所以最多只能考虑 $k-1$ 及以下的题目，此时 $top=k-1$。

因此，所有 $c>top$ 的题都不可能被做出来。

因为题目可以任意排列，所以我们不需要按 $c$ 从小到大做。可以先下降到一个较高的连续段，把这个连续段中的题做掉；然后再通过做错继续下降，到更低的连续段继续做。也就是说，如果我们最后选择的最低连续段是 $[l,r]$，那么 $[l,top]$ 之间所有出现过的题都有机会被做出来。

对于一个连续段 $[l,r]$，假设最后一次做对的题是 $c=r$，做完之后信心值为 $r+1$。

设最终做对了 $s$ 题，做错了 $d$ 题。由于初始信心值为 $k$，做对一次信心值加 $1$，做错一次信心值减 $1$，所以有

$$
k+s-d=r+1
$$

移项得到

$$
d=k+s-(r+1)
$$

一共只有 $n$ 道题，因此做对和做错的题数之和不能超过 $n$：

$$
s+d\le n
$$

代入 $d=k+s-(r+1)$，得到

$$
s+k+s-(r+1)\le n
$$

即

$$
2s\le n-k+r+1
$$

所以

$$
s\le \left\lfloor\frac{n-k+r+1}{2}\right\rfloor
$$

这说明，如果最后一次做对的题是 $c=r$，那么由于题目总数限制，最多只能做对

$$
\left\lfloor\frac{n-k+r+1}{2}\right\rfloor
$$

道题。

另一方面，如果最低连续段是 $[l,r]$，那么能被选来做对的题只能来自 $[l,top]$，数量为

$$
cnt_l+cnt_{l+1}+\cdots+cnt_{top}
$$

用前缀和可以快速求出这个值。

因此，对于每一个连续段 $[l,r]$，答案候选为

$$
\min\left(\sum_{i=l}^{top}cnt_i,\left\lfloor\frac{n-k+r+1}{2}\right\rfloor\right)
$$

枚举所有 $[1,top]$ 内的连续正数段，取最大值即可。

注意，如果最后一次做对的位置不在某个连续段的右端点，那么把它扩展到这个连续段的右端点只会让 $\left\lfloor\frac{n-k+r+1}{2}\right\rfloor$ 变大，不会让可用题数变少，所以只需要枚举连续段的右端点。

时间复杂度为 $O(n+C)$，其中 $C=10^6$。

:::success[代码]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 1e6 + 5;
ll pre[N];
int T, n, k, cnt[N];
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
//	freopen(".in", "r", stdin);
//	freopen(".out", "w", stdout);
	cin >> T;
	while(T--)
	{
		cin >> n >> k;
        memset(cnt, 0, sizeof(cnt));
        memset(pre, 0, sizeof(pre));
		for(int i = 1; i <= n; i++)
		{
			int x;
			cin >> x;
			cnt[x]++;
		}
		for(int i = 1; i < N; i++) pre[i] = pre[i - 1] + cnt[i];
		int top;
		if(cnt[k])
		{
			top = k;
			while(top + 1 < N && cnt[top + 1]) top++;
		}
		else top = k - 1;
		ll ans = 0;
		for(int i = 1; i <= top; )
		{
			if(!cnt[i])
			{
				i++;
				continue;
			}
			int l = i;
			while(i <= top && cnt[i]) i++;
			int r = i - 1;
			ll lim = (ll)n - k + r + 1;
			if(lim >= 0) ans = max(ans, min(pre[top] - pre[l - 1], lim / 2));
		}
		cout << ans << "\n";
	}
	return 0;
}
```
:::
