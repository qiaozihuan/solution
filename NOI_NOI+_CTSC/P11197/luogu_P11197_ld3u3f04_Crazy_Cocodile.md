首先我们可以发现 T 的限制是没用的，因为当 $(a,b)$ 在后面限制中合法但是 $a > b$，那么我们直接把 $a,b$ 交换即可，那么问题就转换为：

我们设 $pos1[i],pos2[i],pos3[i]$ 表示 $i$ 在三个序列中的位置，所以我们要求 $pos1[a] < pos1[b],pos2[a] < pos2[b],pos3[a] < pos3[b]$ 或者反过来的数量。

那么可以三维偏序解决，但需要卡常，我们考虑优化：

1. 二项式反演

> 我们定义 $f(i)$ 表示恰好有 $i$ 个维度是符合偏序要求的点对数。
> 
> 定义 $g(i)$ 表示固定有 $i$ 个维度是符合偏序要求的，其余为度随意的点对数。
> 
> 答案就为 $f(3)$，公式可以自己搜一下。

2. 容斥

> 我们先算出三个限制之间两两的满足条件的数量 $sum$，那么我们思考重复算的部分
>
> 如果这对数本来就满足三个维度的限制，那么他就会计算三遍。
>
> 如果这对数不满足三个维度的限制，那么他就会计算一遍。
>
> 那么我们的答案就是 $\frac{sum - n \cdot (n - 1) / 2}{2}$。

:::info[代码]
```cpp
#include<bits/stdc++.h>
#define int long long

using namespace std;

const int MAXX = 1e6 + 5, INF = 1e6 + 2;

struct pp{
	int x, y;
} a[MAXX];

int n, id[MAXX], a1[MAXX], a2[MAXX], a3[MAXX], t[MAXX], ans, x;

bool cmp(pp a, pp b){
	return a.x < b.x;
}

void add(int x, int w){
	for(int i = x; i <= INF; i += (i & -i)) t[i] += w;
}

int answer(int x){
	int res = 0;
	for(int i = x; i; i -= (i & -i)) res += t[i];
	return res;
}

void solve(){
	sort(a + 1, a + 1 + n, cmp);
	for(int i = 1; i <= n; i++) ans += answer(a[i].y), add(a[i].y, 1);
	for(int i = 1; i <= n; i++) add(a[i].y, -1);
}

signed main(){
	cin >> n;
	for(int i = 1; i <= n; i++) cin >> x, id[x] = i;
	for(int i = 1; i <= n; i++) cin >> x, a1[x] = i;
	for(int i = 1; i <= n; i++) cin >> x, a2[x] = i;
	for(int i = 1; i <= n; i++) cin >> x, a3[x] = i;
	for(int i = 1; i <= n; i++) a[i] = {a1[i], a2[i]}; solve();
	for(int i = 1; i <= n; i++) a[i] = {a1[i], a3[i]}; solve();
	for(int i = 1; i <= n; i++) a[i] = {a2[i], a3[i]}; solve();
	cout << (ans - n * (n - 1) / 2) / 2;
	return 0;
}
```
:::
