看到 $n, q \leq 3 \times 10^3$ 与 8s 的时限，我的第一反应是下面这个做法：

- 考虑对每行 $\mathcal{P}$ 和每个原来在同一行、但旋转后变成同一列的列 $\mathcal{Q}$ 维护一棵平衡树。
- 进行旋转操作时，把 $\mathcal{P}[x_1, x_2]$ 中的元素映射到 $\mathcal{Q}[x_1, x_2]$ 中去，反之亦然。显然我们每次一定会切下来完整的一段、插入到完整的空里去。
- 进行子矩阵加操作时，枚举行列，在平衡树上区间加即可。
- 时间复杂度为 $O(nq \log n)$。

然后测了一下极限数据，要跑 40s 左右。交上去[获得了与暴力同分的好成绩](https://loj.ac/s/1983973)，但感觉可能不如暴力快 /fad

如果不用平衡树，感觉也没有啥带 $\log$ 的数据结构适于维护这玩意了 /ng

考虑回到问题的本质，**每次进行旋转操作后矩阵发生了什么变化**？

我们所操作的子矩形内部和外部的**相对关系**是不变的，唯一变化的是该子矩形的边界与外部接壤的位置。

注意到这些位置只有 $O(n)$ 个，考虑把它们抓出来暴力修改与外部何点接壤。

具体地，我们对每个位置维护其四联通的位置。由于上下左右关系时刻变化，我们需要维护哪两对位置在内部相对。

于是我们需要支持查询一个坐标 $(x, y)$ 的位置：从边界开始走即可。

接下来考虑子矩阵加操作。如果没有旋转操作，我们直接差分维护即可；注意到差分的本质就是**相邻信息的差**，于是我们再对每个点维护其值与和其四联通位置的差即可。

不难发现在每次子矩阵加操作中，我们还是只需要修改那 $O(n)$ 个点的信息。

时间复杂度为 $O(nq)$。可能需要一些常数优化。

具体细节可以参考代码。

代码：
```cpp
#include <stdio.h>

typedef long long ll;

typedef struct {
	int to[4];
	int delta[4];
} Node;

typedef struct Info_tag {
	int pos;
	int from;
	int val;
	Info_tag(){}
	Info_tag(int pos_, int from_, int val_){
		pos = pos_;
		from = from_;
		val = val_;
	}
} Info;

const int mod1 = 998244353, mod2 = 1e9 + 7, seed = 12345;
int id[3007][3007], a[3007][3007], dx[4] = {-1, 0, 0, 1}, dy[4] = {0, -1, 1, 0}, pos[3007][3007], rdir[3007][3007][4];
Node b[9012007];

inline int sub1(int x, int y){
	return x - y < 0 ? x - y + mod2 : x - y;
}

inline void add(int &x, int y){
	if ((x += y) >= mod2) x -= mod2;
}

inline void sub2(int &x, int y){
	if ((x -= y) < 0) x += mod2;
}

inline int get_way(int x, int y){
	if (b[y].to[0] == x) return 0;
	if (b[y].to[1] == x) return 1;
	if (b[y].to[2] == x) return 2;
	return 3;
}

Info findx(int x, int y){
	int pos = id[0][y], dir = 3;
	ll val = 0;
	for (register int i = 1; i <= x; i++){
		int t = b[pos].to[dir];
		val += b[pos].delta[dir];
		dir = get_way(pos, t) ^ 3;
		pos = t;
	}
	return Info(pos, dir, mod2 - val % mod2);
}

int findy(int x, int y){
	int pos = id[x][0], dir = 2;
	for (register int i = 1; i <= y; i++){
		int t = b[pos].to[dir];
		dir = get_way(pos, t) ^ 3;
		pos = t;
	}
	return dir;
}

inline void around(int x1, int y1, int x2, int y2){
	int dir;
	Info info1 = findx(x1, y1), info2 = findx(x2, y2);
	pos[x1][y1] = info1.pos;
	dir = info1.from;
	a[x1][y1] = info1.val;
	for (register int i = x1 + 1; i <= x2; i++){
		pos[i][y1] = b[pos[i - 1][y1]].to[dir];
		a[i][y1] = sub1(a[i - 1][y1], b[pos[i - 1][y1]].delta[dir]);
		dir = get_way(pos[i - 1][y1], pos[i][y1]) ^ 3;
	}
	dir = findy(x1, y1);
	for (register int i = y1 + 1; i <= y2; i++){
		pos[x1][i] = b[pos[x1][i - 1]].to[dir];
		a[x1][i] = sub1(a[x1][i - 1], b[pos[x1][i - 1]].delta[dir]);
		dir = get_way(pos[x1][i - 1], pos[x1][i]) ^ 3;
	}
	pos[x2][y2] = info2.pos;
	dir = info2.from ^ 3;
	a[x2][y2] = info2.val;
	for (register int i = x2 - 1; i > x1; i--){
		pos[i][y2] = b[pos[i + 1][y2]].to[dir];
		a[i][y2] = sub1(a[i + 1][y2], b[pos[i + 1][y2]].delta[dir]);
		dir = get_way(pos[i + 1][y2], pos[i][y2]) ^ 3;
	}
	dir = findy(x2, y2) ^ 3;
	for (register int i = y2 - 1; i > y1; i--){
		pos[x2][i] = b[pos[x2][i + 1]].to[dir];
		a[x2][i] = sub1(a[x2][i + 1], b[pos[x2][i + 1]].delta[dir]);
		dir = get_way(pos[x2][i + 1], pos[x2][i]) ^ 3;
	}
}

inline void extract(int n){
	for (register int i = 1; i <= n; i++){
		int pos = id[i][0], dir = 2, val = 0;
		for (register int j = 1; j <= n; j++){
			int t = b[pos].to[dir];
			sub2(val, b[pos].delta[dir]);
			a[i][j] = val;
			dir = get_way(pos, t) ^ 3;
			pos = t;
		}
	}
}

int main(){
	int n, q, ni, val = 1, cnt = 0, ans = 0;
	scanf("%d %d", &n, &q);
	ni = n + 1;
	for (register int i = 1; i <= n; i++){
		int val = 1, ii = i + 1;
		for (register int j = 1; j <= n; j++){
			val = a[i][j] = 1ll * val * ii % mod1;
		}
	}
	for (register int i = 0; i <= ni; i++){
		for (register int j = 0; j <= ni; j++){
			id[i][j] = ++cnt;
		}
	}
	for (register int i = 0; i <= ni; i++){
		for (register int j = 0; j <= ni; j++){
			for (register int k = 0; k <= 3; k++){
				int new_x = i + dx[k], new_y = j + dy[k];
				if (new_x >= 0 && new_x <= ni && new_y >= 0 && new_y <= ni){
					b[id[i][j]].to[k] = id[new_x][new_y];
					b[id[i][j]].delta[k] = sub1(a[i][j], a[new_x][new_y]);
				}
			}
		}
	}
	for (register int i = 1; i <= q; i++){
		int op, x1, y1, x2, y2;
		scanf("%d %d %d %d %d", &op, &x1, &y1, &x2, &y2);
		around(x1, y1, x2, y2);
		around(x1 - 1, y1 - 1, x2 + 1, y2 + 1);
		for (register int j = x1; j <= x2; j++){
			rdir[j][y1][1] = get_way(pos[j][y1 - 1], pos[j][y1]);
			rdir[j][y2][2] = get_way(pos[j][y2 + 1], pos[j][y2]);
		}
		for (register int j = y1; j <= y2; j++){
			rdir[x1][j][0] = get_way(pos[x1 - 1][j], pos[x1][j]);
			rdir[x2][j][3] = get_way(pos[x2 + 1][j], pos[x2][j]);
		}
		if (op == 1){
			for (register int j = x1, k = y1; j <= x2; j++, k++){
				int p = rdir[j][y1][1], pre = get_way(pos[x2][k], pos[x2 + 1][k]), q = rdir[j][y2][2];
				b[pos[j][y1]].to[p] = pos[x2 + 1][k];
				b[pos[j][y1]].delta[p] = sub1(a[j][y1], a[x2 + 1][k]);
				b[pos[x2 + 1][k]].to[pre] = pos[j][y1];
				b[pos[x2 + 1][k]].delta[pre] = mod2 - b[pos[j][y1]].delta[p];
				pre = get_way(pos[x1][k], pos[x1 - 1][k]);
				b[pos[j][y2]].to[q] = pos[x1 - 1][k];
				b[pos[j][y2]].delta[q] = sub1(a[j][y2], a[x1 - 1][k]);
				b[pos[x1 - 1][k]].to[pre] = pos[j][y2];
				b[pos[x1 - 1][k]].delta[pre] = mod2 - b[pos[j][y2]].delta[q];
			}
			for (register int j = y1, k = x2; j <= y2; j++, k--){
				int p = rdir[x1][j][0], pre = get_way(pos[k][y1], pos[k][y1 - 1]), q = rdir[x2][j][3];
				b[pos[x1][j]].to[p] = pos[k][y1 - 1];
				b[pos[x1][j]].delta[p] = sub1(a[x1][j], a[k][y1 - 1]);
				b[pos[k][y1 - 1]].to[pre] = pos[x1][j];
				b[pos[k][y1 - 1]].delta[pre] = mod2 - b[pos[x1][j]].delta[p];
				pre = get_way(pos[k][y2], pos[k][y2 + 1]);
				b[pos[x2][j]].to[q] = pos[k][y2 + 1];
				b[pos[x2][j]].delta[q] = sub1(a[x2][j], a[k][y2 + 1]);
				b[pos[k][y2 + 1]].to[pre] = pos[x2][j];
				b[pos[k][y2 + 1]].delta[pre] = mod2 - b[pos[x2][j]].delta[q];
			}
		} else {
			int d;
			scanf("%d", &d);
			for (register int j = x1; j <= x2; j++){
				add(b[pos[j][y1]].delta[rdir[j][y1][1]], d);
				sub2(b[pos[j][y1 - 1]].delta[get_way(pos[j][y1], pos[j][y1 - 1])], d);
				add(b[pos[j][y2]].delta[rdir[j][y2][2]], d);
				sub2(b[pos[j][y2 + 1]].delta[get_way(pos[j][y2], pos[j][y2 + 1])], d);
			}
			for (register int j = y1; j <= y2; j++){
				add(b[pos[x1][j]].delta[rdir[x1][j][0]], d);
				sub2(b[pos[x1 - 1][j]].delta[get_way(pos[x1][j], pos[x1 - 1][j])], d);
				add(b[pos[x2][j]].delta[rdir[x2][j][3]], d);
				sub2(b[pos[x2 + 1][j]].delta[get_way(pos[x2][j], pos[x2 + 1][j])], d);
			}
		}
	}
	extract(n);
	for (register int i = 1; i <= n; i++){
		for (register int j = 1; j <= n; j++){
			val = 1ll * val * seed % mod2;
			add(ans, 1ll * val * a[i][j] % mod2);
		}
	}
	printf("%d", ans);
	return 0;
}
```
