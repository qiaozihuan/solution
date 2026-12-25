嘟嘟嘟题。你想何出怎样的意味？

贪心地，我们考虑如果在某个位置 $p$ 相遇了，那么两个人应该要从尽量中间的地方出发。那么第一个人出发点要尽量靠右，第二个人出发点要尽量靠左。

定义 $f_i$ 表示在 $i$ 相遇，第一个人最右出发点；$g_i$ 表示在 $i$ 相遇，第二个人最左出发点。

转移的话按理应该要记录 $h_{i,j}$ 表示在位置 $i$ 抢了 $j$ 间房。但是不难发现状态数其实只有 $O(n)$ 个，直接优化掉。

那这样子就可以找出哪些位置两个人都有可能抵达。用 `bitset` 记录即可。

然后怎么判两个人有没有可能开始在同一个位置呢？只需要一段前缀和一段后缀有相同的数即可。那么处理出对于每段后缀，和其值域交集不为空的的最短前缀。

比较好写。具体实现见代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n, k, na, nb, a[1000005], A[1000005], B[1000005], f[1000005], g[1000005];
int tmp[1000005], posA[1000005], posB[1000005], pos[1000005], tpre[1000005];
bitset<1000005> BA, BB;
vector<int> vec;
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin >> n >> k;
	for (int i = 1; i <= n; i++)
		cin >> a[i];
	cin >> na >> nb;
	for (int i = 1; i <= na; i++){
		cin >> A[i];
		posA[A[i]] = i; 
	}
	for (int i = 1; i <= nb; i++){
		cin >> B[i];
		posB[B[i]] = i;
	}
	memset(tmp, -1, sizeof tmp);
	for (int i = 1; i <= n; i++){
		int p = posA[a[i]];
		if (!p)
			continue;
		if (p == 1)
			tmp[p] = max(tmp[p], i);
		else
			tmp[p] = max(tmp[p], tmp[p - 1]);
		if (p == na){
			f[i] = tmp[p];
			if (f[i] != -1)
				BA.set(i);
		}
	}
	memset(tmp, 0x3f, sizeof tmp);
	for (int i = n; i; i--){
		int p = posB[a[i]];
		if (!p)
			continue;
		if (p == 1)
			tmp[p] = min(tmp[p], i);
		else
			tmp[p] = min(tmp[p], tmp[p - 1]);
		if (p == nb){
			g[i] = tmp[p];
			if (g[i] != 0x3f3f3f3f)
				BB.set(i);
		}
	}
	memset(pos, 0x3f, sizeof pos);
	for (int i = 1; i <= n; i++)
		pos[a[i]] = min(pos[a[i]], i);
	memset(tpre, 0x3f, sizeof tpre); 
	for (int i = n; i; i--)
		tpre[i] = min(tpre[i + 1], pos[a[i]]);
	for (int i = 1; i <= n; i++){
		if (BA[i] && BB[i])
			if (g[i] < n && f[i] > 1 && tpre[g[i] + 1] <= f[i] - 1)
				vec.emplace_back(i); 
	}
	cout << vec.size() << "\n";
	for (auto u : vec)
		cout << u << " "; 
	return 0;
}
```
