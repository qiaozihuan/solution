强行在线的做法。

直接维护每一次修改后的新相对大小下逆序对数量。

令 $(x, y) = \sum\limits_{i=1}^n\sum\limits_{j=i+1}^n [a_i=y\land a_j=x]$，$s_x$ 表示序列中 $x$ 的出现次数。

若此时交换值 $p, q$，显然只有 $p, q$ 两者内部的逆序对受到影响。而这次答案与上次答案的变化量 $\Delta=-(p, q)+(q, p)$。

注意到 $(p,q) + (q,p)=s_p\times s_q$，则只需要考虑计算 $(p,q)$ 或 $(q,p)$ 其中之一即可。

设定阈值 $B$。

对于 $cnt_p > B$，称这样的 $p$ 为“少量的”。这样的 $p$ 不会超过 $\frac{n}{B}$ 个，考虑预处理。对于每一个“少量的” $p$，预处理 $cnt_v=\sum\limits_{i=1}^n\sum\limits_{j=i+1}^n [a_i=v\land a_j=p]$。只需要扫一遍 $a$ 数组，$a_i$ 会对 $cnt_{a_i}$ 作出的贡献，就是 $i$ 右边 $p$ 的数量。总时间复杂度和空间复杂度为 $\mathcal O(\frac{n^2}{B})$，查询复杂度为 $\mathcal O(1)$。

预处理好上面的数组，就可以轻易维护变化量了。

- 若 $cnt_p>B$，直接得出 $(p, q)=cnt_q$；
- 否则，若 $cnt_q>B$，直接得出 $(q, p) = cnt_p$。

注意上述两种情况中的 $cnt$ 数组是不同的，其对应的是“少量的”数的 $cnt$ 数组。

- 上述两种情况外，有 $cnt_p\leq B, cnt_q\leq B$，此时使用双指针求逆序对即可，时间复杂度 $\mathcal O(B)$。

总时间复杂度 $\mathcal O(\frac{n^2}{B} + qB)$，显然有 $B=\frac{n}{\sqrt q}=100$ 时最优，然而此时被卡空间。

实测这个题时限是比较松的，$B=1000$ 就能通过。调了一下取 $B=250$。

而离线处理“少量的”数的询问就能避免空间问题，降至 $\mathcal O(n+q)$。

[AC record](https://www.luogu.com.cn/record/172086602)

```cpp
int n, k, q, B, a[MAXN], p[MAXN], idx[MAXN], s[MAXN]; ll ans0, cnt[405][MAXN];
vector <int> pos[MAXN], mrt;

struct {
	int sum[MAXN];
	
	il void add(int x) {
		while (x) ++sum[x], x -= lowbit(x);
	}
	
	il int query(int x) {
		int ans = 0;
		while (x <= k) ans += sum[x], x += lowbit(x);
		return ans;
	}
} T;

int main() {
	read(n, k, q); B = 250;
	rep1(i, 1, n) {
		read(a[i]); pos[a[i]].eb(i); ++s[a[i]];
		ans0 += T.query(a[i] + 1); T.add(a[i]);
	}
	rep1(i, 1, k) p[i] = i;
	rep1(i, 1, k) if (pos[i].size() > B) {
		int r = pos[i].size(), lst = 0; mrt.eb(i); idx[i] = mrt.size();
		for (auto v : pos[i]) {
			rep1(j, lst + 1, v - 1) cnt[idx[i]][a[j]] += r;
			--r; lst = v;
		}
	} int t;
	while (q--) {
		read(t); int a = p[t], b = p[t + 1]; swap(p[t], p[t + 1]);
		const ll f = 1ll * s[a] * s[b]; ll pre = 0;
		if (!s[a] || !s[b]) {
			printf("%lld\n", ans0);
			continue;
		}
		if (idx[a]) pre = cnt[idx[a]][b];
		else if (idx[b]) pre = 1ll * s[a] * s[b] - cnt[idx[b]][a];
		else {
			for (int i = 0, j = -1; i < pos[a].size() && j < (int)pos[b].size(); ++i) {
				while (j + 1 < (int)pos[b].size() && pos[b][j + 1] < pos[a][i]) ++j;
				pre += j + 1;
			}
		} ans0 -= pre, ans0 += f - pre; printf("%lld\n", ans0);
	}
	return 0;
}
```
