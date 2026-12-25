## Problem

有一个 $n\times m$ 的网格，有一个人在这个网格图上乱跳，有很多种跳的方式，具体看题面，是国际象棋中一些棋子的走法。

其中有 $k$ 个点是关键点，这个人的初始位置在 $(x,y)$，问你这个人从初始位置跳到所有关键点**所经过的格子的总数最少是多少（包括关键点）。**

## Solution

斯坦纳树，注意到棋子的走法与题目几乎无关，只会影响建图。

还有一个，这个题是点权，不是边权，在一些其它的东西也会用到点权边权互相转化的 trick，比如树剖。

在斯坦纳树中将点权转为边权在转移时体现，如下：

```cpp
for(int S2 = S1 & S1 - 1; S2; S2 = S2 - 1 & S1) f[i][S1] = min(f[i][S1], f[i][S2] + f[i][S1 ^ S2] - 1);
```

当然 spfa 时就无需额外进行任何操作。

注意答案并不是 $\min\limits_{\forall u\in S} f_{u,(1<<k)-1}$，而是 $f_{id_{x,y},(1<<k)-1}$，$id(x,y)$ 是点 $(x,y)$ 转化为一维后的下标，$S$ 是关键点集合。

建图，其余是板子：
```cpp
const int Kingdx[] = { -1, -1, -1, 0, 0, 1, 1, 1 };
const int Kingdy[] = { -1, 0, 1, -1, 1, -1, 0, 1 };
const int Knightdx[] = { 1, 2, 2, 1, -1, -2, -2, -1 };
const int Knightdy[] = { -2, -1, 1, 2, 2, 1, -1, -2 };

//上面拿的别人的

void add_edge(char id) {
	if(id == 'N') {
		rep(i, 1, n) {
			rep(j, 1, m) {
				rep(pp, 0, 7) {
					int x = i + Knightdx[pp], y = j + Knightdy[pp];
					if(x < 1 || x > n || y < 1 || y > m) continue;
					e[H(i, j)].pb(H(x, y));
				}
			}
		}
	}
	if(id == 'K') {
		rep(i, 1, n) {
			rep(j, 1, m) {
				rep(pp, 0, 7) {
					int x = i + Kingdx[pp], y = j + Kingdy[pp];
					if(x < 1 || x > n || y < 1 || y > m) continue;
					e[H(i, j)].pb(H(x, y));
				}
			}
		}
	}
	if(id == 'R') {
		rep(i, 1, n) {
			rep(j, 1, m) {
				rep(pp, 1, n) if(pp != i) e[H(i, j)].pb(H(pp, j));
				rep(pp, 1, m) if(pp != j) e[H(i, j)].pb(H(i, pp));
			}
		}
	}
	if(id == 'B') {
		rep(i, 1, n) {
			rep(j, 1, m) {
				rep(l, 1, n) rep(r, 1, m) if(i + j == l + r || i - j == l - r) e[H(i, j)].pb(H(l, r));
			}
		}
	}
	if(id == 'Q') {
		rep(i, 1, n) {
			rep(j, 1, m) {
				rep(pp, 1, n) if(pp != i) e[H(i, j)].pb(H(pp, j));
				rep(pp, 1, m) if(pp != j) e[H(i, j)].pb(H(i, pp));
			}
		}
		rep(i, 1, n) {
			rep(j, 1, m) {
				rep(l, 1, n) rep(r, 1, m) if(i + j == l + r || i - j == l - r) e[H(i, j)].pb(H(l, r));
			}
		}
	}
}
```

[code](https://www.luogu.me/paste/nujo6hq8)
