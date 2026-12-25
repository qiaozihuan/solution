宝宝题。下文中的 $l,r$ 均为左开右闭的区间，即不做特殊说明时 $l$ 表示的是区间的左端点的前一位。

对一个串的 $f$ 值有一些观察。因为插入是任意的，所以我们只会做至多一次变换操作，先变换序列，然后插入。并且能证明插入的次数正好是补齐左右括号个数的最小次数，即两种括号个数的差。通过构造证明：把原串用栈做朴素的括号匹配之后会剩下一个形如 `)...))((...(` 的子序列，我们取前缀左括号和后缀右括号之间的分割点作为操作位置就可以把序列变成 `((...(())...))`，此时匹配完之后还会剩下一些左括号或者右括号，用插入补足，插入次数显然是左右括号个数之差。

插入和变换的贡献分别统计。把左括号记为 $1$，右括号记为 $-1$，那么插入次数即为区间和的绝对值，设前缀和数组为 $s$，贡献为 $\sum_{l=0}^{n-1}\sum_{r=l+1}^n |s_r-s_l|$，因为取绝对值了，所以 $l,r$ 的顺序无关，可以直接排序去掉绝对值，设排序后的前缀和数组为 $s'$，那么贡献为 $\sum_{l=0}^{n-1}\sum_{r=l+1}^n (s_r-s_l)$，这个式子从前往后扫可以直接计算。用桶排序做到 $\Theta(n)$。

接下来考察变换的贡献，我们计数不用变换的子区间个数，拿总区间个数 $n(n+1)/2$ 减去它得到需要加一的次数。这些子区间直接进行贪心的括号匹配后得到的子序列是 `(...((` 或者 `)..))`。以只剩下左括号为例，由于无右括号残余，所以满足 $s_l$ 是区间最小值，所以求出 $p_l$ 表示 $l$ 往后第一个小于 $s_l$ 的位置，贡献为 $p_l-l-1$。只剩下右括号同理，$s_r$ 是区间最小值，求出往前第一个比他小的位置计算贡献。但是注意到如果子区间本身是一个合法串，那么会计算两遍，所以我们单独统计出合法括号串子区间的个数，并斥去。这个的统计也 trivial，显然这种区间满足 $s_l=s_r$ 并且最小值是区间的两端点，所以 $r<p_l$。把相同 $s_i$ 的下标拿出来双指针一下即可。复杂度 $\Theta(n)$。

```cpp
#include <bits/stdc++.h>
#define LL long long
#define ull unsigned long long
#define uint unsigned int
using namespace std;
const int N = 2e6 + 10;
int n, sum[N], cnt[N * 2], stk[N], tp, pos[N * 2], pre[N], nxt[N]; bool vis[N]; 
int cur[N], len;
int main() {
	freopen(".in", "r", stdin); freopen(".out", "w", stdout);
	ios::sync_with_stdio(false); cin.tie(0), cout.tie(0);
	int _; cin >> _;
	while (_ --) {
		cin >> n; char c; cnt[n] ++;
		for (int i = 1, s = 0; i <= n; i ++) {
			cin >> c; s += (c == '(' ? 1 : -1); sum[i] = s; 
			pre[i] = pos[s + n]; pos[s + n] = i; cnt[s + n] ++; vis[i] = false;
		}
		LL Ans = 1ll * n * (n + 1) / 2;
		LL curs = 0, curc = 0;
		for (int i = 0; i <= n * 2; i ++) {
			pos[i] = 0; 
			if (cnt[i]) {
				Ans += cnt[i] * (curc * i - curs); curc += cnt[i], curs += 1ll * cnt[i] * i; cnt[i] = 0;
			}
		}
		sum[n + 1] = -1e9; stk[0] = n + 1; stk[tp = 1] = n; nxt[n] = n + 1;
		for (int i = n - 1; i >= 0; i --) {
			while (tp && sum[stk[tp]] >= sum[i]) tp --;
			Ans -= stk[tp] - i - 1; nxt[i] = stk[tp]; stk[++ tp] = i;
		}
		stk[0] = -1; stk[tp = 1] = 0;
		for (int i = 1; i <= n; i ++) {
			while (tp && sum[stk[tp]] >= sum[i]) tp --;
			Ans -= i - stk[tp] - 1; stk[++ tp] = i;
		}
		for (int i = n; i >= 0; i --) if (!vis[i]) {
			int t = i; len = 0;
			while (t) cur[++ len] = t, t = pre[t], vis[t] = true;
			if (!sum[i]) cur[++ len] = 0, vis[0] = false;
			reverse(cur + 1, cur + 1 + len);
			for (int j = 1, p = 0; j <= len; j ++) {
				while (p < len && cur[p + 1] < nxt[cur[j]]) ++ p;
				Ans += p - j; 
			}
		}
		cout << Ans << "\n";
	}
	return 0;
}
```
