# 题解：P1263 [CEOI2002] Royal guards

（码风最好的题解，没有之一）

难在建图，最后储存。



**最小点覆盖的板子**



每个连通的一行/列 ， 用一个数字表示 ， 把数字连起来，则每条边上的两个点只能选一个。



即： 从一个图中选出最多的点，使得选出的点之间没有边。

注意代码储存每个 $cnt$ 表示的 行 和 列 的位置。



**代码奉上**

```
#include<bits/stdc++.h>
using namespace std;
const int N = 210;
int n, m;
int mp1[N][N], mp2[N][N];
int cnt1, cnt2;
int ch[N][N];
int e[N * N], ne[N * N], h[N * N], cnt;
void add(int a, int b) {
	e[++cnt] = b;
	ne[cnt] = h[a];
	h[a] = cnt;
}

int match[N * N];
int st[N * N];
int lie[N * N], hang[N * N];

bool mat(int u) {
	for (int i = h[u]; ~i; i = ne[i]) {
		int j = e[i];
		if (!st[j]) {
			st[j] = 1;
			if (!match[j] || mat(match[j])) {
				match[j] = u;
				return true;
			}
		}
	}
	return false;
}


int main() {
	scanf("%d%d", &n, &m);

	memset(h, -1, sizeof h);
	for (int i = 1; i <= n; i++)
		for (int j = 1; j <= m; j++)
			scanf("%d", &ch[i][j]);


	for (int i = 1; i <= n; i++)
		for (int j = 1; j <= m; j++) {
			if (ch[i][j] == 2) continue;
			if ((j == 1) || (ch[i][j - 1] == 2)) cnt1++;
			mp1[i][j] = cnt1;
			hang[cnt1] = i;
		}

	for (int i = 1; i <= m; i++)
		for (int j = 1; j <= n; j++) {
			if (ch[j][i] == 2) continue;
			if ( (j == 1) || (ch[j - 1][i] == 2)) cnt2++;
			mp2[j][i] = cnt2;
			if (ch[j][i] == 0) add(mp1[j][i], mp2[j][i]);
			lie[cnt2] = i;
		}

	int ans = 0;
	for (int i = 1; i <= cnt1; i++) {
		memset(st, 0, sizeof st);
		if (mat(i))  ans ++;
	}
	printf("%d\n", ans);
	for (int i = 1; i <= cnt2; i++)
		if (match[i])
			printf("%d %d\n", hang[match[i]], lie[i]);


	return 0;
}
```

**三倍经验**

P1263

P6062

P2825
