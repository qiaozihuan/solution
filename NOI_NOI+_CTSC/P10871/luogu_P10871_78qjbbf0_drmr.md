赛时写挂了，写一发题解。

在 $N \times N$ 的网格上，第 $i$ 行 $j$ 列为 $(i, j)$。考虑如何将 $N$ 缩小到 $N - 2$ 是原问题的等价问题。

当 $N$ 为偶数，先考虑构造一个 $2 \times N$ 的条形。在最右侧按照顺序进行：

```chess
... 6 4 5 1
... 7 2 8 3
```

接下来填充省略号的部分：

```chess
A D ...
C B ...
```

接下来向下构造：

```chess
? ? ? ? ...
? ? ? ? ...
1 2
A C
D B
A C
D B
. .
. .
. .
A B
```

这样就构造完成了。给出 $N = 10$ 的构造顺序：

```chess
17 20 13 16 09 12 06 04 05 01
19 18 15 14 11 10 07 02 08 03
21 22
23 25
26 24
27 29
30 28
31 33
34 32
35 36
```

对于 $N$ 是奇数的情况基本相同，给出 $N = 11$ 时的构造：

```chess
22 17 20 13 16 09 12 06 04 05 01
24 19 18 15 14 11 10 07 02 08 03
21 26
23 25
30 28
27 29
34 32
31 33
38 36
35 37
40 39
```

对于 $N \le 4$ 直接特判即可。

代码写得很难看。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 2e6;
int n, tot, B;
pair<int, int> ans[N];

void f(int x, int y){
	ans[++tot] = make_pair(x + B, y + B);
	return ;
}

void solve(int n){
	if(n == 4){
		f(1, 2);
		f(3, 1);
		f(1, 3);
		f(2, 1);
		f(2, 4);
		f(4, 3);
		f(4, 2);
		f(3, 4);
		f(1, 1);
		f(2, 3);
		f(1, 4);
		f(4, 4);
		f(3, 2);
		f(2, 2);
		return ;
	}
	f(1, n);
	f(2, n - 2);
	f(2, n);
	f(1, n - 2);
	f(1, n - 1);
	f(1, n - 3);
	f(2, n - 3);
	f(2, n - 1);
	for(int i = n - 5; i >= 1; i -= 2){
		f(1, i);
		f(2, i + 1);
		f(2, i);
		f(1, i + 1);
	}
	f(3, 1);
	f(3, 2);
	for(int i = 4; i < n; i += 2){
		f(i, 1);
		f(i + 1, 2);
		f(i, 2);
		f(i + 1, 1);
	}
	f(n, 1);
	f(n, 2);
	B += 2;
	solve(n - 2);
	return ;
}

void solve2(int n){
	if(n == 3){
		f(2, 3);
		f(3, 1);
		f(2, 2);
		f(1, 1);
		f(3, 3);
		f(3, 2);
		f(1, 2);
		f(1, 3);
		f(2, 1);
		return ;
	}
	f(1, n);
	f(2, n - 2);
	f(2, n);
	f(1, n - 2);
	f(1, n - 1);
	f(1, n - 3);
	f(2, n - 3);
	f(2, n - 1);
	for(int i = n - 5; i >= 1; i -= 2){
		f(1, i);
		f(2, i + 1);
		f(2, i);
		f(1, i + 1);
	}
	f(3, 1);
	f(1, 1);
	f(4, 1);
	f(2, 1);
	f(4, 2);
	f(3, 2);
	for(int i = 5; i < n; i += 2){
		f(i + 1, 1);
		f(i, 2);
		f(i + 1, 2);
		f(i, 1);
	}
	f(n, 2);
	f(n, 1);
	B += 2;
	solve2(n - 2);
	return ;
}

signed main(){
	cin >> n;
	if(n == 2 || n == 1){
		cout << "1\n";
		cout << "1 1\n";
		return 0;
	}
	if(n % 2 == 0){
		solve(n);
		cout << tot << "\n";
		for(int i = 1; i <= tot; i++)
			cout << ans[i].first << " " << ans[i].second << "\n";
		return 0;
	}
	else{
		solve2(n);
		cout << tot << "\n";
		for(int i = 1; i <= tot; i++)
			cout << ans[i].first << " " << ans[i].second << "\n";
		return 0;
	}
	return 0;
}
```
