**题意**：在文本编辑器中，有 $N$ 行字符串，第 $i$ 行长度为 $l_i$，现在你要将光标从 $(s_l, s_c)$ 到 $(e_l, e_c)$，求最小的操作次数。

如果按下左键，使得光标行数改变，则称之为特殊操作。若没有特殊操作，答案是显而易见的，先上下移动至目标行，在左右调整。

考虑特殊操作，能够证明最多只会有两次特殊操作，否则不优。如有两次向左的特殊操作，则可以省略第一次。

那么，我们尝试刻画特殊操作。每一次特殊操作都只会在第一行、最后一行发生，因此考虑维护 $L_i, R_i$ 表示到达第 $i$ 行的左端点和右端点的操作次数，转移两次即可。

这样，时间复杂度为 $O(n \log n)$，其中 $\log$ 为区间求最小值。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

const int N = 1e6 + 10;
int n, sx, sc, ex, ec, a[N], st[N][22], l[N], r[N];

int Query(int l, int r){
	if(l > r) swap(l, r);
	int k = log2(r - l + 1);
	return min(st[l][k], st[r - (1 << k) + 1][k]);
}

int dis(int sx, int sc, int ex, int ec){
	return abs(sx - ex) + abs(min(sc, Query(sx, ex)) - ec);
}

signed main(){
	cin >> n;
	cin >> sx >> sc;
	cin >> ex >> ec;
	for(int i = 1; i <= n; i++)
		cin >> a[i], st[i][0] = ++a[i];
	
	for(int i = 1; i <= 20; i++)
		for(int j = 1; j + (1 << i) <= n + 1; j++)
			st[j][i] = min(st[j][i - 1], st[j + (1 << (i - 1))][i - 1]);
	
	for(int i = sx, j = sc; i >= 1; j = min(j, a[--i])){
		l[i] = sx - i + j - 1;
		r[i] = sx - i + a[i] - j;
	}
	for(int i = sx, j = sc; i <= n; j = min(j, a[++i])){
		l[i] = i - sx + j - 1;
		r[i] = i - sx + a[i] - j;
	}

	for(int cont = 0; cont < 2; cont++){
		for(int i = 2; i <= n; i++)
			l[i] = min(l[i], min(l[i - 1], r[i - 1]) + 1);
		for(int i = n - 1; i; i--)
			l[i] = min(l[i], l[i + 1] + 1),
			r[i] = min(r[i], l[i + 1] + 1);
	}

	int ans = dis(sx, sc, ex, ec);
	for(int i = 1; i <= n; i++)
		ans = min(ans, l[i] + dis(i, 1, ex, ec));
	for(int i = 1; i <= n; i++)
		ans = min(ans, r[i] + dis(i, a[i], ex, ec));
	cout << ans;
	return 0;
}
```
