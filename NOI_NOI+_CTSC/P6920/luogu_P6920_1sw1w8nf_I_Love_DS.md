## 前言

建议到文章页面观看，观感更佳。

管理员要是觉得这篇题解像 AI 那我也没招了。

给一个思路清晰，代码实现简单的写法。本人用这种方法一遍过了。

## 整体框架

枚举初始时间，然后判断这个时间对于这 $n$ 个相邻时间是否冲突，如果不，把这种情况统计入答案，最后输出可能的方案表。

## 代码细节

### 0. 初始化一些数组

$b_{x, y}$ 数组表示这个位置是否有灯。  
$c_{num, x, y}$ 数组表示每个数字的灯的情况。  
$a_{id, x, y}$ 为读入数组。  
$f_{x, y, 0/1/2}$ 为状态数组，表示每盏灯有没有可能是一直亮(0)，一直关(1)，或者正常(2)。在输出中，如果至少两种情况成立，说明状态不确定，该输出 `?`。

#### $b$ 数组初始化：

```cpp

void init(int y) {
	b[1][y + 1] = 1;
	b[1][y + 2] = 1;
	b[2][y] = 1;
	b[2][y + 3] = 1;
	b[3][y] = 1;
	b[3][y + 3] = 1;
	b[4][y + 1] = 1;
	b[4][y + 2] = 1;
	b[5][y] = 1;
	b[5][y + 3] = 1;
	b[6][y] = 1;
	b[6][y + 3] = 1;
	b[7][y + 1] = 1;
	b[7][y + 2] = 1;
}

int main() {
	init(1);
	init(6);
	init(13);
	init(18);
}
```

#### $c$ 数组初始化：

```cpp
for (int i = 0; i <= 9; i++) {
  if (i == 0 || i == 2 || i == 3 || i >= 5) c[i][1][1] = c[i][1][2] = 1;
  if (i == 0 || (i >= 4 && i != 7)) c[i][2][0] = c[i][3][0] = 1;
  if (i != 5 && i != 6) c[i][2][3] = c[i][3][3] = 1;
  if (i >= 2 && i != 7) c[i][4][1] = c[i][4][2] = 1;
  if ((i <= 2 && i != 1) || (i == 6 || i == 8)) c[i][5][0] = c[i][6][0] = 1;
  if (i != 2) c[i][5][3] = c[i][6][3] = 1;
  if (i != 1 && i != 4 && i != 7) c[i][7][1] = c[i][7][2] = 1;
}
```

#### $a$ 数组初始化

~~读入，还有必要讲吗？~~

### 1. 初步判断（$f$ 数组第一次填写）

如果一盏灯在整个 $n$ 次变换中都是一种状态，两种可能：

1. 坏掉了，只能显示一种状态；
2. 有可能它是正确状态，只是恰巧这 $n$ 种状态中，它始终扮演着一种状态。

否则，如果 $n$ 次变换状态不同，只有一种可能：这盏灯是好的。（我们暂时不考虑无解）

部分代码：

```cpp
for (int x = 1; x <= 7; x++) 
  for (int y = 1; y <= 21; y++) {
    if (!b[x][y]) continue;
    int ok = 0;
    for (int i = 2; i <= n && !ok; i++) 
      if (a[i][x][y] != a[i - 1][x][y]) {
        f[x][y][2] = 1;
        ok = 1;
      }
    if (ok) continue;
    if (a[1][x][y] == 'X') f[x][y][1] = 1;
    else f[x][y][0] = 1;
  }
```

对 `:` 部分进行分类讨论：

- 如果状态不同，一定无解。
- 否则，如果灯是亮的，则可能是常亮，也可能是好的。

代码：

```cpp
for (int i = 2; i <= n; i++) 
  if (a[i][3][11] != a[i - 1][3][11] || a[i][5][11] != a[i - 1][5][11]) {
    printf("impossible\n");
    return 0;
  }
if (a[1][3][11] == 'X') f[3][11][1] = f[3][11][2] = 1;
else f[3][11][0] = 1;
if (a[1][5][11] == 'X') f[5][11][1] = f[5][11][2] = 1;
else f[5][11][0] = 1;
```

### 2. 枚举开始时间，判断无解，有解输出表

这里我枚举小时和分钟。没啥好讲的，直接上代码吧。

```cpp
	int ok = 0;
	for (int i = 0; i < 24; i++) 
		for (int j = 0; j < 60; j++) 
			if (check(i, j)) 
				ok = 1, work(i, j);
	if (!ok) printf("impossible\n");
	else {
		for (int i = 1; i <= 7; i++, printf("\n")) 
			for (int j = 1; j <= 21; j++) {
				if (f[i][j][0] + f[i][j][1] + f[i][j][2] >= 2) printf("?");
				else if (f[i][j][0]) printf("0");
				else if (f[i][j][1]) printf("1");
				else if (f[i][j][2]) printf("W");
				else printf(".");
			}
	}
```

### 3. 判断状态是否合法

已知起始时间，就知道了每个状态的时间。对于每个时间判断当前状态是否合法。具体的：

- 如果这个灯可以解释成坏掉了，一直显示亮或者不亮，那么这个肯定合法；
- 否则这个灯肯定是好的。如果当前状态对不上，或者灯位于前导 $0$ 上，那么不合法。

参考代码：

```cpp
bool check(int y, int num, int s, int id) {
	for (int i = 1; i <= 7; i++) 
		for (int j = 0; j < 4; j++) {
			if (!b[i][y + j]) continue;
			if (f[i][y + j][0] || f[i][y + j][1]) continue;
			if ((!s && (c[num][i][j] != (a[id][i][y + j] == 'X'))) || (s && a[id][i][y + j] == 'X')) return 0;
		}
	return 1;
}

bool check(int t1, int t2) {
	for (int _ = 1; _ <= n; _++) {
		if (!check(1, t1 / 10, t1 / 10 == 0, _)) return 0;
		if (!check(6, t1 % 10, 0, _)) return 0;
		if (!check(13, t2 / 10, 0, _)) return 0;
		if (!check(18, t2 % 10, 0, _)) return 0;
		t2++;
		if (t2 == 60) t1++, t2 = 0;
		if (t1 == 24) t1 = 0;
	}
	return 1;
}
```

### 4. 更新状态

跟判断差不多，枚举每个时间，依次进行状态更新。如果当前灯在当前状态下是正确的，那么这个灯就加一种正确的可能性。

代码：

```cpp
int g[8][25];

void work(int y, int num, int s, int id) {
	for (int i = 1; i <= 7; i++) 
		for (int j = 0; j < 4; j++) {
			if (!b[i][y + j]) continue;
			if ((c[num][i][j] != (a[id][i][y + j] == 'X') && !s) || (s && a[id][i][y + j] == 'X')) 
				g[i][y + j] = 0;
		}
}

void work(int t1, int t2) {
	for (int i = 1; i <= 7; i++) 
		for (int j = 1; j <= 21; j++) 
			if (b[i][j]) 
				g[i][j] = 1;
	for (int _ = 1; _ <= n; _++) {
		work(1, t1 / 10, t1 / 10 == 0, _);
		work(6, t1 % 10, 0, _);
		work(13, t2 / 10, 0, _);
		work(18, t2 % 10, 0, _);
		t2++;
		if (t2 == 60) t1++, t2 = 0;
		if (t1 == 24) t1 = 0;
	}
	for (int i = 1; i <= 7; i++) 
		for (int j = 1; j <= 21; j++) 
			if (b[i][j] && g[i][j]) 
				f[i][j][2] = 1;
}
```

## 整体代码

接下来是完整代码！

~~我知道你就是奔这里来的。~~

```cpp
#include <bits/stdc++.h>

using namespace std;

int n;
char a[105][8][25];
int f[8][25][3], b[8][25];
int c[10][8][4];

void init(int y) {
	b[1][y + 1] = 1;
	b[1][y + 2] = 1;
	b[2][y] = 1;
	b[2][y + 3] = 1;
	b[3][y] = 1;
	b[3][y + 3] = 1;
	b[4][y + 1] = 1;
	b[4][y + 2] = 1;
	b[5][y] = 1;
	b[5][y + 3] = 1;
	b[6][y] = 1;
	b[6][y + 3] = 1;
	b[7][y + 1] = 1;
	b[7][y + 2] = 1;
}

bool check(int y, int num, int s, int id) {
	for (int i = 1; i <= 7; i++) 
		for (int j = 0; j < 4; j++) {
			if (!b[i][y + j]) continue;
			if (f[i][y + j][0] || f[i][y + j][1]) continue;
			if ((!s && (c[num][i][j] != (a[id][i][y + j] == 'X'))) || (s && a[id][i][y + j] == 'X')) return 0;
		}
	return 1;
}

bool check(int t1, int t2) {
	for (int _ = 1; _ <= n; _++) {
		if (!check(1, t1 / 10, t1 / 10 == 0, _)) return 0;
		if (!check(6, t1 % 10, 0, _)) return 0;
		if (!check(13, t2 / 10, 0, _)) return 0;
		if (!check(18, t2 % 10, 0, _)) return 0;
		t2++;
		if (t2 == 60) t1++, t2 = 0;
		if (t1 == 24) t1 = 0;
	}
	return 1;
}

int g[8][25];

void work(int y, int num, int s, int id) {
	for (int i = 1; i <= 7; i++) 
		for (int j = 0; j < 4; j++) {
			if (!b[i][y + j]) continue;
			if ((c[num][i][j] != (a[id][i][y + j] == 'X') && !s) || (s && a[id][i][y + j] == 'X')) 
				g[i][y + j] = 0;
		}
}

void work(int t1, int t2) {
	for (int i = 1; i <= 7; i++) 
		for (int j = 1; j <= 21; j++) 
			if (b[i][j]) 
				g[i][j] = 1;
	for (int _ = 1; _ <= n; _++) {
		work(1, t1 / 10, t1 / 10 == 0, _);
		work(6, t1 % 10, 0, _);
		work(13, t2 / 10, 0, _);
		work(18, t2 % 10, 0, _);
		t2++;
		if (t2 == 60) t1++, t2 = 0;
		if (t1 == 24) t1 = 0;
	}
	for (int i = 1; i <= 7; i++) 
		for (int j = 1; j <= 21; j++) 
			if (b[i][j] && g[i][j]) 
				f[i][j][2] = 1;
}

int main() {
	init(1);
	init(6);
	init(13);
	init(18);
	scanf("%d", &n);
	for (int i = 1; i <= n; i++) 
		for (int j = 1; j <= 7; j++) 
			scanf("%s", a[i][j] + 1);
	for (int i = 2; i <= n; i++) 
		if (a[i][3][11] != a[i - 1][3][11] || a[i][5][11] != a[i - 1][5][11]) {
			printf("impossible\n");
			return 0;
		}
	if (a[1][3][11] == 'X') f[3][11][1] = f[3][11][2] = 1;
	else f[3][11][0] = 1;
	if (a[1][5][11] == 'X') f[5][11][1] = f[5][11][2] = 1;
	else f[5][11][0] = 1;
	for (int i = 0; i <= 9; i++) {
		if (i == 0 || i == 2 || i == 3 || i >= 5) c[i][1][1] = c[i][1][2] = 1;
		if (i == 0 || (i >= 4 && i != 7)) c[i][2][0] = c[i][3][0] = 1;
		if (i != 5 && i != 6) c[i][2][3] = c[i][3][3] = 1;
		if (i >= 2 && i != 7) c[i][4][1] = c[i][4][2] = 1;
		if ((i <= 2 && i != 1) || (i == 6 || i == 8)) c[i][5][0] = c[i][6][0] = 1;
		if (i != 2) c[i][5][3] = c[i][6][3] = 1;
		if (i != 1 && i != 4 && i != 7) c[i][7][1] = c[i][7][2] = 1;
	}
	for (int x = 1; x <= 7; x++) 
		for (int y = 1; y <= 21; y++) {
			if (!b[x][y]) continue;
			int ok = 0;
			for (int i = 2; i <= n && !ok; i++) 
				if (a[i][x][y] != a[i - 1][x][y]) {
					f[x][y][2] = 1;
					ok = 1;
				}
			if (ok) continue;
			if (a[1][x][y] == 'X') f[x][y][1] = 1;
			else f[x][y][0] = 1;
		}
	int ok = 0;
	for (int i = 0; i < 24; i++) 
		for (int j = 0; j < 60; j++) 
			if (check(i, j)) 
				ok = 1, work(i, j);
	if (!ok) printf("impossible\n");
	else {
		for (int i = 1; i <= 7; i++, printf("\n")) 
			for (int j = 1; j <= 21; j++) {
				if (f[i][j][0] + f[i][j][1] + f[i][j][2] >= 2) printf("?");
				else if (f[i][j][0]) printf("0");
				else if (f[i][j][1]) printf("1");
				else if (f[i][j][2]) printf("W");
				else printf(".");
			}
	}
	return 0;
}
```

字数统计：7777 字符。

代码我写了 1h，题解写了 0.5h，能不能点个赞再走 qwq，谢谢。
