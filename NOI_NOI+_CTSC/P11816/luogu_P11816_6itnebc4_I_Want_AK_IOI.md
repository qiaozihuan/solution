困难题目，非常神仙。首先这是一个判双射题目，然后我就不会了。

首先，若两个集合元素数量不等，则必定不可，否则，我们判断是否有初始棋子向目标棋子的满射，使用 Hall 定理。

我们选出若干格中的初始棋子后，需要让它们右后上的所有目标棋子的并的数量减选出的棋子数量均不大于 $0$。为了尽可能让选出的棋子数量大而不增大右后上的所有目标棋子的并的数量，我们必定是选整个长方体右后上角切出的一个块。观察发现，每一维均小的不选大的选，如果我们切开 $A$ 这一维，我们发现每一层由切开这一层的线决定，一共有 $\binom{A+B}A$ 中且一层的方式。

相邻两层必定需要满足上面的一层盖住下面的一层，于是有 $\binom{A+B}A^2$ 种转移（实际上跑不满这个数，但是还需要优化），转以后加上这一层的切出来的初始棋子数量减上这一层切出来的结束棋子数量即可。若存在 DP 值大于 $0$ 则不合法。最终从高到低一遍 $A$ 这一维，同时维护当前层切出来的角的样子。转移过程中不是需要把当前层切的角的大小缩小吗，我们每次只缩小边缘的一个块，后面的接着缩，就可以实现优化转移的复杂度了，最终复杂度是 $O(\sum n\binom{A+B}AA)$ 的。

```cpp
int n, m1, m2;
ll a[10005][6][7];
struct stage {
	int h[6];
	stage()
		: h{0, 0, 0, 0, 0, 0} {}
	stage(const int (&_h)[6])
		: h{_h[0], _h[1], _h[2], _h[3], _h[4], _h[5]} {}
	bool operator==(const stage &b) const {
		return h[0] == b.h[0]
			&& h[1] == b.h[1]
			&& h[2] == b.h[2]
			&& h[3] == b.h[3]
			&& h[4] == b.h[4]
			&& h[5] == b.h[5];
	}
} its[924];
template<>
struct std::hash<stage> {
	hash<int> hasher;
	inline size_t operator()(const stage &a) const {
		return a.h[0] << 15 | a.h[1] << 12 | a.h[2] << 9 | a.h[3] << 6 | a.h[4] << 3 | a.h[5];
	}
};
unordered_map<stage, int, hash<stage> > sti;
array_fs<int, 924, 2772 * 2> st;
signed main() {
	for (int i[6]{6, 0, 0, 0, 0, 0}, cnt = 0; ~i[0]; i[0]--)
		for (i[1] = i[0]; ~i[1]; i[1]--)
			for (i[2] = i[1]; ~i[2]; i[2]--)
				for (i[3] = i[2]; ~i[3]; i[3]--)
					for (i[4] = i[3]; ~i[4]; i[4]--)
						for (i[5] = i[4]; ~i[5]; i[5]--) {
							its[sti[stage(i)] = cnt] = {i};
							cnt++;
						}
	for (int i[6]{6, 0, 0, 0, 0, 0}, cnt = 0; ~i[0]; i[0]--)
		for (i[1] = i[0]; ~i[1]; i[1]--)
			for (i[2] = i[1]; ~i[2]; i[2]--)
				for (i[3] = i[2]; ~i[3]; i[3]--)
					for (i[4] = i[3]; ~i[4]; i[4]--)
						for (i[5] = i[4]; ~i[5]; i[5]--) {
							for (int j = 0; j < 6; j++) {
								if (i[j] < 6 && (j == 0 || i[j] < i[j - 1])) {
									i[j]++;
									st[sti[{i}]].push_back(cnt);
									i[j]--;
								}
							}
							cnt++;
						}
	multiple_cases(T) {
		cin >> n >> m1 >> m2;
		for (int i = n; i >= 1; i--) {
			memset(a[i], 0, sizeof(a[i]));
			for (int j1 = m1 - 1; ~j1; j1--) {
				for (int j2 = m2; j2; j2--) {
					cin >> a[i][j1][j2];
				}
			}
		}
		ll totsum = 0;
		for (int i = n; i >= 1; i--) {
			ll x;
			for (int j1 = m1 - 1; ~j1; j1--) {
				for (int j2 = m2; j2; j2--) {
					cin >> x;
					a[i][j1][j2] -= x;
					totsum += a[i][j1][j2];
				}
			}
			for (int j1 = 0; j1 < 6; j1++) {
				for (int j2 = 1; j2 <= 6; j2++) {
					a[i][j1][j2] += a[i][j1][j2 - 1];
				}
			}
		}
		if (totsum != 0) {
			ewout << "NIE\n";
			continue;
		}
		ll dp[924];
		memset(dp, 0, sizeof(dp));
		bool flag = 1;
		for (int i = 1; i <= n; i++) {
			for (int j = 0; j < 924; j++) { // 算上切出的位置的贡献
				for (int k = 0; k < 6; k++) {
					dp[j] += a[i][k][its[j].h[k]];
				}
			}
			for (int j = 0; j < 924; j++) { // 转移层过程中可以缩小
				for (int k : st[j]) {
					if (dp[j] > dp[k]) {
						dp[k] = dp[j];
					}
				}
			}
			if (dp[923] > 0) {
				ewout << "NIE\n";
				flag = 0;
				break;
			}
		}
		if (flag) {
			ewout << "TAK\n";
		}
	}
	return 0;
}
```
