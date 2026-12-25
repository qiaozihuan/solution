以前没做过这种题。

## 思路
对于所有人共享的信息：当前由输入给出的限制，前几次 `Meltdown!` 的人。

可以通过这两种信息排除一些情况，设 $f_S, S = \sum\limits_{i = 0}^{n - 1}c_i\cdot 2^{i}$ 为仅考虑共享信息（即不知道任何序列信息）的情况下，序列为 $S$ 的情况是否可能。

同时设 $g_S$ 为当前情况下，若序列为 $S$，喊过 `Meltdown!` 的人的集合。

每次维护即可。

## 实现
类似于模拟，每回合：
1. 输入限制条件，更新 $f_S$。
2. 根据当前条件更新 $g_S$。
3. 根据 $g_S$ 更新 $ans_i$ 和 $f_S$（若 $g_S\not=g_{fact}$ 则会与事实不符）。

## 代码
```cpp
const int N = 16;
int n, m, fact;
int ans[N];
int c[N][4];
int f[1 << N], g[1 << N];
int main() {
	read(n, m);
	rep (s, 0, (1 << n) - 1) f[s] = 1;
	rep (i, 0, n - 1) {
		int t; read(t);
		fact |= t << i;
		ans[i] = -1;
		int x = (i - 1 + n) % n;
		int y = (i + 1) % n;
		rep (j, 0, 3) {
			c[i][j] = ((j & 1) << x) | (((j >> 1) & 1) << y);
		}
	}
	rep (t0, 1, m) {
		int k; read(k);
		rep (t1, 1, k) {
			int p; read(p);
			int x = 0;
			rep (i, 1, p) {
				int y; read(y);
				x |= 1 << y;
			}
			int c; read(c);
			rep (s, 0, (1 << n) - 1) {
				if (!f[s]) continue;
				if (c == 1) {
					if ((s & x) == 0) {
						f[s] = 0;
					}
				}
				if (c == 0) {
					if ((~s & x) == 0) {
						f[s] = 0;
					}
				}
			}
		}
		rep (s, 0, (1 << n) - 1) {
			if (!f[s]) continue;
			g[s] = 0;
			rep (i, 0, n - 1) {
				int now = -1;
				rep (j, 0, 3) {
					int t = s ^ c[i][j];
					if (f[t] == 0) continue;
					int u = t & c[i][3];
					if (s >> i & 1) {
						if (u > 0 && (u & (u - 1)) == 0) {
							u = 1;
						}
						else {
							u = 0;
						}
						if (now == -1) now = u;
						else {
							if (now != u) {
								now = 7;
								break;
							}
						}
					}
					else {
						u = u > 0;
						if (now == -1) now = u;
						else {
							if (now != u) {
								now = 7;
								break;
							}
						}
					}
				}
				if (now != 7) {
					g[s] |= 1 << i;
				}
			}
		}
		rep (i, 0, n - 1) {
			if (ans[i] == -1 && (g[fact] >> i) & 1) {
				ans[i] = t0;
			}
		}
		rep (s, 0, (1 << n) - 1) {
			if (f[s] && g[s] != g[fact]) {
				f[s] = 0;
			}
		}
	}
	rep (i, 0, n - 1) {
		printf("%d ", ans[i]);
	}
	return 0;
}
```
