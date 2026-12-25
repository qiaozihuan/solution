中模拟。写了半个多小时。

思维有一些细节。

考虑什么情况下会出现黑块。显然只有两种：

```plain
0 1
1 0
```

或者

```plain
1 0
0 1
```

两种是对称的，不妨只考虑前一种。要达成这个，需要怎么样的 $3 \times 3$ 格子呢？不妨优先处理掉 $1$，一种可能是：

```plain
* 1 0
1 0 1
0 1 *
```

然后发现 `*` 处只能填 $0$，容易发现 $01$ 翻转得到的结果相同，对称就得到上面 $2 \times 2$ 的第二种结果。

继续考虑 $4 \times 4$ 怎么填，不考虑对称和颜色 $01$ 翻转之类的东西，可以得到：

```plain
* 0 0 1
0 0 1 0
0 1 0 0
1 0 0 *
```

`*` 可以任意填。至此，就可以开始讨论一般情况：

+ 不妨称上面 $0$ 和 $1$ 所在的斜线为中间五条线。
+ 显然，中间五条线往上堆一层只会把这五条线同时缩短 $1$，如果外面是 $1$ 里面是 $0$ 会颜色翻转。
+ 外面 `*` 的部分永远不会进入中间五条线内（因为中间五条线上不会存在一个格子可以从超过 $2$ 个 `*` 的部分更新过来）。

那既然如此，外面 `*` 的部分是不必要管的，只要中间五条线是这个状态，最后就会变成一个 $1$。证明可以直接归纳。

所以只需要对两个方向的斜线进行前缀和，判断的时候直接作差就可以了。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n, q;
bool mp[5005][5005];
short qz[5005][5005][2];
inline bool check1(int h, int x, int y){
	if (qz[x + h][y + h][0] - qz[x - 1][y - 1][0] == h + 1){
		if (h < 1 || qz[x + h - 1][y + h][0] - qz[x - 1][y][0] == 0)
			if (h < 1 || qz[x + h][y + h - 1][0] - qz[x][y - 1][0] == 0)
				if (h < 2 || qz[x + h - 2][y + h][0] - qz[x - 1][y + 1][0] == 0)
					if (h < 2 || qz[x + h][y + h - 2][0] - qz[x + 1][y - 1][0] == 0)
						return 1;
	}
	return 0;
}
inline bool check2(int h, int x, int y){
	if (qz[x + h][y + h][0] - qz[x - 1][y - 1][0] == 0){
		if (h < 1 || qz[x + h - 1][y + h][0] - qz[x - 1][y][0] == h)
			if (h < 1 || qz[x + h][y + h - 1][0] - qz[x][y - 1][0] == h)
				if (h < 2 || qz[x + h - 2][y + h][0] - qz[x - 1][y + 1][0] == h - 1)
					if (h < 2 || qz[x + h][y + h - 2][0] - qz[x + 1][y - 1][0] == h - 1)
						return 1;
	}
	return 0;
}
inline bool check3(int h, int x, int y){
	if (qz[x + h][y][1] - qz[x - 1][y + h + 1][1] == h + 1){
		if (h < 1 || qz[x + h - 1][y][1] - qz[x - 1][y + h][1] == 0)
			if (h < 1 || qz[x + h][y + 1][1] - qz[x][y + h + 1][1] == 0)
				if (h < 2 || qz[x + h - 2][y][1] - qz[x - 1][y + h - 1][1] == 0)
					if (h < 2 || qz[x + h][y + 2][1] - qz[x + 1][y + h + 1][1] == 0)
						return 1;
	}
	return 0;
}
inline bool check4(int h, int x, int y){
	if (qz[x + h][y][1] - qz[x - 1][y + h + 1][1] == 0){
		if (h < 1 || qz[x + h - 1][y][1] - qz[x - 1][y + h][1] == h)
			if (h < 1 || qz[x + h][y + 1][1] - qz[x][y + h + 1][1] == h)
				if (h < 2 || qz[x + h - 2][y][1] - qz[x - 1][y + h - 1][1] == h - 1)
					if (h < 2 || qz[x + h][y + 2][1] - qz[x + 1][y + h + 1][1] == h - 1)
						return 1;
	}
	return 0;
}
void init(int n, vector<string> M){
	for (int i = 1; i <= n; i++)
		for (int j = 1; j <= n; j++){
			mp[i][j] = M[i - 1][j - 1] - '0';
		}
	for (int i = 1; i <= n; i++)
		for (int j = 1; j <= n; j++){
			qz[i][j][0] = qz[i - 1][j - 1][0] + mp[i][j];
		}
	for (int i = 1; i <= n; i++)
		for (int j = 1; j <= n; j++){
			qz[i][j][1] = qz[i - 1][j + 1][1] + mp[i][j];
		}
}
bool query(int h, int x, int y){
    ++x;
    ++y;
	return (check1(h, x, y) || check2(h, x, y) || check3(h, x, y) || check4(h, x, y));
}
```
