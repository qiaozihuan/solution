因为有 $a \le 200$ 和 $b \le 200$，所以我们考虑把每一种比分和总得分的情况提前预处理出来。

我们开一个数组 $mark_{i,j,k,k1}$，表示比分为 $i ： k$，总得分分别为 $j$ 和 $k1$。对于前 $4$ 局，最大为 $25$ 分，我们考虑一下四种情况：

- 本局是以 $25$ 分结束，我们就可以从 $0$ 到 $23$ 枚举另一个队的得分，假设为 $point$。若本队获胜，则向 $mark_{i + 1,j + 25,k,k1 + point}$，反之则向 $mark_{i ,j + point,k + 1,k1 + 25}$ 转移。
- 本局是以 $15$ 分结束，我们就可以从 $0$ 到 $13$ 枚举另一个队的得分，假设为 $point$。若本队获胜，则向 $mark_{i + 1,j + 15,k,k1 + point}$，反之则向 $mark_{i ,j + point,k + 1,k1 + 15}$ 转移。

而答案只需在转移过程中记录即可。

所以总状态为 $4 \times 200 \times 4 \times 200 = 640000$。转移枚举量为 $200$。总计算量为 $128000000$，不会超时。

因为我们是要找出最好的比分，所以应从本队胜利，比分为 $3:0$ 开始枚举。

下面是代码环节：

```cpp
#include<bits/stdc++.h>
struct Node {
	int pointa, pointb;
} x[7][205][7][205][5];
using namespace std;
int m, a, b, len[7][205][7][205];
bool mark[7][205][7][205];
signed main() {
	ios_base::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	mark[0][0][0][0] = true;
	for (int i = 0; i <= 2; i ++) {
		for (int j = 0; j <= 200; j ++) {
			for (int k = 0; k <= 2; k ++) {
				for (int k1 = 0; k1 <= 200; k1 ++) {
					if (!mark[i][j][k][k1]) {
						continue;
					}
					if (i + k <= 3) {
						for (int point = 0; point <= 23; point ++) {
							if (j + 25 <= 200 && k1 + point <= 200 && !mark[i + 1][j + 25][k][k1 + point]) {
								mark[i + 1][j + 25][k][k1 + point] = mark[i][j][k][k1];
								len[i + 1][j + 25][k][k1 + point] = len[i][j][k][k1] + 1;
								for (int k2 = 1; k2 <= len[i][j][k][k1]; k2 ++) {
									x[i + 1][j + 25][k][k1 + point][k2] = x[i][j][k][k1][k2];
								}
								x[i + 1][j + 25][k][k1 + point][len[i + 1][j + 25][k][k1 + point]].pointa = 25;
								x[i + 1][j + 25][k][k1 + point][len[i + 1][j + 25][k][k1 + point]].pointb = point;
							}
							if (j + point <= 200 && k1 + 25 <= 200 && !mark[i][j + point][k + 1][k1 + 25]) {
								mark[i][j + point][k + 1][k1 + 25] = mark[i][j][k][k1];
								len[i][j + point][k + 1][k1 + 25] = len[i][j][k][k1] + 1;
								for (int k2 = 1; k2 <= len[i][j][k][k1]; k2 ++) {
									x[i][j + point][k + 1][k1 + 25][k2] = x[i][j][k][k1][k2];
								}
								x[i][j + point][k + 1][k1 + 25][len[i][j + point][k + 1][k1 + 25]].pointa = point;
								x[i][j + point][k + 1][k1 + 25][len[i][j + point][k + 1][k1 + 25]].pointb = 25;
							}
						}
						for (int point = 26; point <= 200; point ++) {
							if (j + point <= 200 && k1 + point - 2 <= 200 && !mark[i + 1][j + point][k][k1 + point - 2]) {
								mark[i + 1][j + point][k][k1 + point - 2] = mark[i][j][k][k1];
								len[i + 1][j + point][k][k1 + point - 2] = len[i][j][k][k1] + 1;
								for (int k2 = 1; k2 <= len[i][j][k][k1]; k2 ++) {
									x[i + 1][j + point][k][k1 + point - 2][k2] = x[i][j][k][k1][k2];
								}
								x[i + 1][j + point][k][k1 + point - 2][len[i + 1][j + point][k][k1 + point - 2]].pointa = point;
								x[i + 1][j + point][k][k1 + point - 2][len[i + 1][j + point][k][k1 + point - 2]].pointb = point - 2;
							}
							if (j + point - 2 <= 200 && k1 + point <= 200 && !mark[i][j + point - 2][k + 1][k1 + point]) {
								mark[i][j + point - 2][k + 1][k1 + point] = mark[i][j][k][k1];
								len[i][j + point - 2][k + 1][k1 + point] = len[i][j][k][k1] + 1;
								for (int k2 = 1; k2 <= len[i][j][k][k1]; k2 ++) {
									x[i][j + point - 2][k + 1][k1 + point][k2] = x[i][j][k][k1][k2];
								}
								x[i][j + point - 2][k + 1][k1 + point][len[i][j + point - 2][k + 1][k1 + point]].pointa = point - 2;
								x[i][j + point - 2][k + 1][k1 + point][len[i][j + point - 2][k + 1][k1 + point]].pointb = point;
							}
						}
					} else {
						for (int point = 0; point <= 13; point ++) {
							if (j + 15 <= 200 && k1 + point <= 200 && !mark[i + 1][j + 15][k][k1 + point]) {
								mark[i + 1][j + 15][k][k1 + point] = mark[i][j][k][k1];
								len[i + 1][j + 15][k][k1 + point] = len[i][j][k][k1] + 1;
								for (int k2 = 1; k2 <= len[i][j][k][k1]; k2 ++) {
									x[i + 1][j + 15][k][k1 + point][k2] = x[i][j][k][k1][k2];
								}
								x[i + 1][j + 15][k][k1 + point][len[i + 1][j + 15][k][k1 + point]].pointa = 15;
								x[i + 1][j + 15][k][k1 + point][len[i + 1][j + 15][k][k1 + point]].pointb = point;
							}
							if (j + point <= 200 && k1 + 15 <= 200 && !mark[i][j + point][k + 1][k1 + 15]) {
								mark[i][j + point][k + 1][k1 + 15] = mark[i][j][k][k1];
								len[i][j + point][k + 1][k1 + 15] = len[i][j][k][k1] + 1;
								for (int k2 = 1; k2 <= len[i][j][k][k1]; k2 ++) {
									x[i][j + point][k + 1][k1 + 15][k2] = x[i][j][k][k1][k2];
								}
								x[i][j + point][k + 1][k1 + 15][len[i][j + point][k + 1][k1 + 15]].pointa = point;
								x[i][j + point][k + 1][k1 + 15][len[i][j + point][k + 1][k1 + 15]].pointb = 15;
							}
						}
						for (int point = 16; point <= 200; point ++) {
							if (j + point <= 200 && k1 + point - 2 <= 200 && !mark[i + 1][j + point][k][k1 + point - 2]) {
								mark[i + 1][j + point][k][k1 + point - 2] = mark[i][j][k][k1];
								len[i + 1][j + point][k][k1 + point - 2] = len[i][j][k][k1] + 1;
								for (int k2 = 1; k2 <= len[i][j][k][k1]; k2 ++) {
									x[i + 1][j + point][k][k1 + point - 2][k2] = x[i][j][k][k1][k2];
								}
								x[i + 1][j + point][k][k1 + point - 2][len[i + 1][j + point][k][k1 + point - 2]].pointa = point;
								x[i + 1][j + point][k][k1 + point - 2][len[i + 1][j + point][k][k1 + point - 2]].pointb = point - 2;
							}
							if (j + point - 2 <= 200 && k1 + point <= 200 && !mark[i][j + point - 2][k + 1][k1 + point]) {
								mark[i][j + point - 2][k + 1][k1 + point] = mark[i][j][k][k1];
								len[i][j + point - 2][k + 1][k1 + point] = len[i][j][k][k1] + 1;
								for (int k2 = 1; k2 <= len[i][j][k][k1]; k2 ++) {
									x[i][j + point - 2][k + 1][k1 + point][k2] = x[i][j][k][k1][k2];
								}
								x[i][j + point - 2][k + 1][k1 + point][len[i][j + point - 2][k + 1][k1 + point]].pointa = point - 2;
								x[i][j + point - 2][k + 1][k1 + point][len[i][j + point - 2][k + 1][k1 + point]].pointb = point;
							}
						}
					}
				}
			}
		}
	}
	cin >> m;
	while (m --) {
		cin >> a >> b;
		if (mark[3][a][0][b]) {
			cout << "3:0\n";
			for (int i = 1; i <= len[3][a][0][b]; i ++) {
				cout << x[3][a][0][b][i].pointa << ":" << x[3][a][0][b][i].pointb << " ";
			}
			cout << "\n";
		} else if (mark[3][a][1][b]) {
			cout << "3:1\n";
			for (int i = 1; i <= len[3][a][1][b]; i ++) {
				cout << x[3][a][1][b][i].pointa << ":" << x[3][a][1][b][i].pointb << " ";
			}
			cout << "\n";
		} else if (mark[3][a][2][b]) {
			cout << "3:2\n";
			for (int i = 1; i <= len[3][a][2][b]; i ++) {
				cout << x[3][a][2][b][i].pointa << ":" << x[3][a][2][b][i].pointb << " ";
			}
			cout << "\n";
		} else if (mark[2][a][3][b]) {
			cout << "2:3\n";
			for (int i = 1; i <= len[2][a][3][b]; i ++) {
				cout << x[2][a][3][b][i].pointa << ":" << x[2][a][3][b][i].pointb << " ";
			}
			cout << "\n";
		} else if (mark[1][a][3][b]) {
			cout << "1:3\n";
			for (int i = 1; i <= len[1][a][3][b]; i ++) {
				cout << x[1][a][3][b][i].pointa << ":" << x[1][a][3][b][i].pointb << " ";
			}
			cout << "\n";
		} else if (mark[0][a][3][b]) {
			cout << "0:3\n";
			for (int i = 1; i <= len[0][a][3][b]; i ++) {
				cout << x[0][a][3][b][i].pointa << ":" << x[0][a][3][b][i].pointb << " ";
			}
			cout << "\n";
		} else {
			cout << "Impossible\n";
		}
	}
	return 0;
}
```
