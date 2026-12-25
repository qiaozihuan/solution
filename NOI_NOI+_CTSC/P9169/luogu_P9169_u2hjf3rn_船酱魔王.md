# 破除心魔记 &P9169 [省选联考 2023] 过河卒 题解

## 前情提要

2023 年 4 月 2 日，联合省选 Day2，死磕 T1 一整场，没调出来，爆零，省选总分全省 rk125。

自从知道出题人是小 E 之后，在 LA 群里频繁地攻击小 E，在别人 NOI 前造谣小 E 被 npy 甩，被群友痛斥“爆零了说明你菜”“小 E 允许你这样说他了吗”。破防了，发了一些颠，也认识到了自己行为的恶劣和菜鸡之处，因此决定补掉这个题。

## 题意回顾

* 一个棋盘尺寸为 $ n \times m $。

* 上面有一些障碍物，两个红棋，一个黑棋。黑棋能向上左右三个方向走，红棋能向上下左右四个方向走。

* 红子先走棋，任何棋子只要吃掉对方中至少一个即可胜利，黑棋到达最上面一行即可胜利，哪一方无路可走即为失败。

* 每方会按照最优策略来，胜利则最小化步数，失败则最大化步数。

* 判断游戏结果（胜利/失败/平局），不平局的话输出步数。

* 多测，$ T $ 组数据。

* $ n,m \le 10 $，$ T \le 10 $，1s，1GB。

## 分析

首先，注意到 $ n,m $ 不大，考虑暴力定义状态，状态有七维，分别是一维 0 或 1 表示这一步轮到谁，三个两维表示三个棋子的位置坐标。

不难发现，棋子们离初始点的距离为奇数时，显然应该黑子走棋，否则红子走棋，因此可以省略一维。

接下来我们考虑哪些状态是合法状态，合法状态中哪些状态是红子已胜态、黑子已胜态、状态未知态。

我们对于每个状态考虑这一步所有的走棋方案，建反向边，即由这个状态的所有走棋可能的下一步状态向它连边。

此时，我们得到了一个有向图，可能带环。

我们把已经决出胜负的状态入队，每次从队列里取出一个结点：

* 如果被取出的结点是当前走棋人必败态，则它在这个图中的所有出边指向的点更新为必胜态并更新最小步数，若没入过队则入队，入度记为负无穷。

* 如果被取出的结点是当前走棋人必胜态，则它在这个图中的所有出边指向的点入度减一，如果不是已经必胜就更新最大步数，如果入度为 $ 0 $ 就入队。

之后输出初始态的胜负情况和步数（如果不是平局的话）即可。

## 注意事项

* 把每个状态编号成一个自然数，减少六维的壮观数组的使用。

* 很多重复出现的东西算一次后存下来。

* 不要弄混胜败，也注意状态的定义是“红子/黑子必胜”还是“当前走棋人必胜/必败”。

* 本题**极其卡常**，请不要使用 ```vector```，每个点最多只有 $ 8 $ 条出边，内存很大，直接用静态二维数组存就行。

* 代码建议注释，这里删去注释是为了本人看着更舒服，实际上在写代码的时候注释挺多的。

* 特判红子重合，及时剪枝非法状态。

* 一个显然的剪枝是当已经从队列里取出初始状态的时候就可以结束循环了。

* 多测必须清空。

* 考试不要死磕 T1，不要对于自己的代码能力过于自信，不要因为你的偏执毁了你整个赛季甚至 OI 生涯。

## AC 代码

```
#include <iostream>
#include <cstdio>
#include <algorithm>
using namespace std;
const int N = 12;
const int S = 1111115;
int dir[4][2] = {{0, 1}, {0, -1}, {-1, 0}, {1, 0}};
int qwq, T;
int n, m;
char ch[N][N];
inline int id(int h1x, int h1y, int h2x, int h2y, int b1x, int b1y) {
	return h1x * 100000 + h1y * 10000 + h2x * 1000 + h2y * 100 + b1x * 10 + b1y;
}
int pre[S];
int xhs[S];
inline bool in(int x, int y) {
	return 1 <= x && x <= n && 1 <= y && y <= m;
}
int rd[S];
int stp[S];
bool te[S];
int st, ed;
int num[S];
inline void clear() {
	st = 1;
	ed = 0;
}
inline void push(int x) {
	num[++ed] = x;
}
inline void pop() {
	st++;
}
inline bool empty() {
	return st > ed;
}
inline int front() {
	return num[st];
}
inline int Min(int x, int y) {
	if(x < y) {
		return x;
	}
	return y;
}
inline int Max(int x, int y) {
	if(x > y) {
		return x;
	}
	return y;
}
int dc[N][N][N][N][N][N];
int bian[S][9];
int bs[S];
void link(int x, int y) {
	bs[x]++;
	bian[x][bs[x]] = y;
}
int main() {
	cin >> qwq >> T;
	int awa, tx, ty, tid;
	for(int d1 = 1; d1 <= 10; d1++) {
		for(int d2 = 1; d2 <= 10; d2++) {
			for(int d3 = 1; d3 <= 10; d3++) {
				for(int d4 = 1; d4 <= 10; d4++) {
					for(int d5 = 1; d5 <= 10; d5++) {
						for(int d6 = 1; d6 <= 10; d6++) {
							dc[d1][d2][d3][d4][d5][d6] = id(d1, d2, d3, d4, d5, d6);
						}
					}
				}
			}
		} 
	}
	for(int ti = 1; ti <= T; ti++) {
		cin >> n >> m;
		int hx = 0, hy = 0, rx = 0, ry = 0, sx = 0, sy = 0;
		for(int i = 0; i <= 1111110; i++) {
			pre[i] = xhs[i] = -5;
			rd[i] = 0;
			bs[i] = 0;
			stp[i] = 0;
			te[i] = 0;
		}
		clear();
		for(int i = 1; i <= n; i++) {
			for(int j = 1; j <= m; j++) {
				cin >> ch[i][j];
				if(ch[i][j] == 'O') {
					if(rx + ry == 0) {
						rx = i, ry = j;
					} else {
						sx = i, sy = j;
					}
				} else if(ch[i][j] == 'X') {
					hx = i, hy = j;
				}
			}
		}
		for(int r1x = 1; r1x <= n; r1x++) {
			for(int r1y = 1; r1y <= m; r1y++) {
				if(ch[r1x][r1y] == '#') {
					continue;
				}
				for(int r2x = 1; r2x <= n; r2x++) {
					for(int r2y = 1; r2y <= m; r2y++) {
						if(ch[r2x][r2y] == '#' || (r2x == r1x && r2y == r1y)) {
							continue;
						}
						for(int b1x = 1; b1x <= n; b1x++) {
							for(int b1y = 1; b1y <= m; b1y++) {
								if(ch[b1x][b1y] == '#') {
									continue;
								}
								tid = dc[r1x][r1y][r2x][r2y][b1x][b1y];
								xhs[tid] = (r1x - rx) + (r1y - ry) + (r2x - sx) + (r2y - sy) + (b1x - hx) + (b1y - hy);
								xhs[tid] = (xhs[tid] % 2 + 2) % 2;
								if(b1x == 1) {
									pre[tid] = -1;
									push(tid);
								} else if((r1x == b1x && r1y == b1y) || (r2x == b1x && r2y == b1y)) {
									pre[tid] = xhs[tid] * 2 - 1;
									push(tid);
								} else {
									pre[tid] = 0;
								}
							}
						}
					}
				}
			} 
		}
		for(int r1x = 1; r1x <= n; r1x++) {
			for(int r1y = 1; r1y <= m; r1y++) {
				if(ch[r1x][r1y] == '#') {
					continue;
				}
				for(int r2x = 1; r2x <= n; r2x++) {
					for(int r2y = 1; r2y <= m; r2y++) {
						if(ch[r2x][r2y] == '#' || (r2x == r1x && r2y == r1y)) {
							continue;
						}
						for(int b1x = 1; b1x <= n; b1x++) {
							for(int b1y = 1; b1y <= m; b1y++) {
								if(ch[b1x][b1y] == '#') {
									continue;
								}
								tid = dc[r1x][r1y][r2x][r2y][b1x][b1y];
								if(pre[tid] != 0) {
									continue;
								}
								if(xhs[tid] == 0) {
									for(int k = 0; k < 4; k++) {
										tx = r1x + dir[k][0];
										ty = r1y + dir[k][1];
										if(in(tx, ty) && ch[tx][ty] != '#') {
											awa = dc[tx][ty][r2x][r2y][b1x][b1y];
											if(pre[awa] != -5) {
												link(awa, tid);
												rd[tid]++;
											}
										}
										tx = r2x + dir[k][0];
										ty = r2y + dir[k][1];
										if(in(tx, ty) && ch[tx][ty] != '#') {
											awa = dc[r1x][r1y][tx][ty][b1x][b1y];
											if(pre[awa] != -5) {
												link(awa, tid);
												rd[tid]++;
											}
										}
									}
								} else {
									for(int k = 0; k < 3; k++) {
										tx = b1x + dir[k][0];
										ty = b1y + dir[k][1];
										if(in(tx, ty) && ch[tx][ty] != '#') {
											awa = dc[r1x][r1y][r2x][r2y][tx][ty];
											if(pre[awa] != -5) {
												link(awa, tid);
												rd[tid]++;
											}
										}
									}
								}
								if(rd[tid] == 0) {
									pre[tid] = xhs[tid] * 2 - 1;
									push(tid);
								}
							}
						}
					}
				}
			} 
		}
		int nxt, now;
		int sd = dc[rx][ry][sx][sy][hx][hy];
		while(!empty()) {
			now = front();
			pop();
			if(now == sd) {
				break;
			}
			if(pre[now] == 1 && xhs[now] == 1) {
				for(int i = 1; i <= bs[now]; i++) {
					nxt = bian[now][i];
					if(pre[nxt] != 1) {
						stp[nxt] = stp[now] + 1;
						pre[nxt] = 1;
						push(nxt);
						rd[nxt] = -1;
					} else {
						stp[nxt] = Min(stp[nxt], stp[now] + 1);
					}
				}
			} else if(pre[now] == -1 && xhs[now] == 0) {
				for(int i = 1; i <= bs[now]; i++) {
					nxt = bian[now][i];
					if(pre[nxt] != -1) {
						stp[nxt] = stp[now] + 1;
						pre[nxt] = -1;
						push(nxt);
						rd[nxt] = -1;
					} else {
						stp[nxt] = Min(stp[nxt], stp[now] + 1);
					}
				}
			} else {
				for(int i = 1; i <= bs[now]; i++) {
					nxt = bian[now][i];
					if(pre[nxt] == 0) {
						rd[nxt]--;
						if(rd[nxt] == 0) {
							push(nxt);
							pre[nxt] = pre[now];
							if(te[nxt]) {
								pre[nxt] = 0;
							}
						}
						stp[nxt] = Max(stp[nxt], stp[now] + 1);
					}
				}
			}
		}
		if(pre[sd] == 1) {
			cout << "Red " << stp[sd] << endl;
		} else if(pre[sd] == -1) {
			cout << "Black " << stp[sd] << endl;
		} else {
			cout << "Tie" << endl;
		}
	}
	return 0;
}
```

## 结语

11 个小时，24 发提交，终于过了这个题。

比赛结束后三个月，用了一整天补完了这道 d2t1。

我代码的能力得到了锻炼，多过了一道紫题。同时，我也填补了省选赛场上没调出来这个题的遗憾，破除了缠绕已久的心魔。

愿写这篇题解的人和看到这篇题解的人的 OI 之路上，不要再因为任何原因发挥出远低于自己水平的成绩。

后面几年省选，让我们一起加油。

另外，表白毒瘤卡常大模拟出题人 E_Space。

就说这么多吧。

（本文完）
