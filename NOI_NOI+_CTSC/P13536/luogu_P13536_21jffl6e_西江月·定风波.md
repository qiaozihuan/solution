这个题能写挂调半天，太不牛了。

刚拿到题肯定是没有什么头绪的，但是仔细一看可以发现子任务 $4$ 的性质很优美。然后就可以写出这样的代码（为了排版的美观，把其他部分分也放进来了）：

```cpp
long long count_triples(std::vector<int> H){
	long long res = 0;
	int n = H.size();
	int ch1 = 0;
	for (int i = 0; i < n; i++)
		ch1 = max(ch1, H[i]);
	if (n <= 100){
		for (int i = 0; i < n; i++)
			for (int j = i + 1; j < n; j++)
				for (int k = j + 1; k < n; k++){
					int a[3] = {H[i], H[j], H[k]};
					sort(a, a + 3);
					int b[3] = {k - i, k - j, j - i};
					sort(b, b + 3);
					if (a[0] == b[0] && a[1] == b[1] && a[2] == b[2])
						++res;
				}
	}else if (ch1 <= 10){
		for (int i = 0; i < n; i++)
			for (int j = i + 1; j < i + 11; j++)
				for (int k = j + 1; k < i + 11; k++){
					int a[3] = {H[i], H[j], H[k]};
					sort(a, a + 3);
					int b[3] = {k - i, k - j, j - i};
					sort(b, b + 3);
					if (a[0] == b[0] && a[1] == b[1] && a[2] == b[2])
						++res;
				}
	}else{
		for (int i = n - 1; ~i; i--){
			if (i - H[i] < 0)
				continue;
			int k = i - H[i];
			int j = k + H[k];
			if (k >= 0 && j >= 0 && H[j] == i - j)
				++res;
			if (i - H[k] == k + H[k])
				continue;
			j = i - H[k];
			if (k >= 0 && j >= 0 && k != j && H[j] == j - k)
				++res;
		}
	}
	return res;
}
```

单调的时候，假设我们选出的是三座山 $i<j<k$。单调的时候一定有 $H_k$ 最大，只需要讨论 $H_i$ 和 $H_j$ 分别覆盖掉 $j-i$ 和 $k-j$ 的情况就可以了。

但是不单调显然是不对的。可以发现还有几种情况：

第一种是 $H_i$ 最大，这只需要用和上面对称的写法就可以了，非常容易。

第二种是 $H_j$ 最大。$H_i=j-i$ 且 $H_k=k-j$ 的情况自然是好处理的，枚举 $i$ 就可以求出 $j$ 和 $k$。

然后思考最后一种情况。枚举 $i$ 和 $k$ 可以做到 $O(n^2)$，结合前面的分可以获得 $51$ 分，但是这个思路好像很难扩展。

下面是最难的一步。

不妨先把式子写出来：$H_i=k-j,H_k=j-i,H_j=k-i$。

移项有 $j+H_i=k,i+H_j=k$。

加减一下得到 $k+H_k=j+H_j$，$k-H_k=i+H_i$。

再移项得到 $j=k-H_i,j=i+H_k$。

加减一下得到 $j-H_j=i-H_i$，$j+H_j=k+H_k$。

$i$ 同理。其实很容易发现推 $i$ 推出来的式子和上面是重复的。

于是对于每个 $0 < p < n$，在 $p-H_p$ 和 $p+H_p$ 之间连一条无向边，跑无向图三元环计数即可。

值得注意的是，代码实现还是细节较多的。注意以下两点：

1. 一定要把求出来 $i,j,k$ 是否合法分析清楚！推荐把具体边界写在纸上。

2. 当 $H$ 相等时，有可能算重，一定要避免掉！由于三元环避免算重不好写，在 $H_j$ 最大的另一种情况去掉。我就因为这个问题调了半天。

具体代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
int Hn[200005], u[400005], v[400005], deg[400005], cnt;
bool blo[400005];
map<int, int> mp;
vector<int> vec[400005];
void add(int u, int v){vec[u].push_back(v);}
long long count_triples(std::vector<int> H){
	long long res = 0;
	int n = H.size(); 
	for (int i = n - 1; ~i; i--){
		if (i - H[i] < 0)
			continue;
		int k = i - H[i];
		if (H[i] <= H[k])
			continue;
		int j = k + H[k];
		if (k < n && j < n && k >= 0 && j >= 0 && H[j] == i - j)
			++res;
		if (i - H[k] == k + H[k])
			continue;
		j = i - H[k];
		if (k < n && j < n && k >= 0 && j >= 0 && k != j && H[j] == j - k)
			++res;
	}
	//	cerr << res << "\n";
	for (int i = 0; i < n; i++){
		if (i + H[i] >= n)
			continue;
		int k = i + H[i];
		if (H[i] <= H[k])
			continue;
		int j = k - H[k];
		if (k >= 0 && j >= 0 && k < n && j < n && H[j] == j - i)
			++res;
		if (i + H[k] == k - H[k])
			continue;
		j = i + H[k];
		if (k >= 0 && j >= 0 && k < n && j < n && H[j] == k - j)
			++res;
	}
	//	cerr << res << "\n";
	for (int i = 0; i < n; i++){
		if (i + H[i] >= n)
			continue;
		int j = i + H[i];
		if (H[j] == H[i] + H[i])
			continue;
		if (H[j] <= H[i])
			continue;
		int k = i + H[j];
		if (k >= 0 && j >= 0 && k < n && j < n && H[k] == k - j)
			++res;
	}
	for (int i = 0; i < n; i++){
		if (!mp[i - H[i]])
			mp[i - H[i]] = ++cnt;
		if (!mp[i + H[i]])
			mp[i + H[i]] = ++cnt;
	} 
	for (int i = 1; i <= cnt; i++){
		vec[i].clear();
		deg[i] = 0;
		blo[i] = 0;
	}
	//	cerr << res << "\n";
	for (int i = 0; i < n; i++)
		u[i] = mp[i - H[i]], v[i] = mp[i + H[i]];
	for (int i = 0; i < n; i++){
	//	cerr << u[i] << " " << v[i] << "\n";
		if (deg[u[i]] < deg[v[i]]) add(u[i], v[i]);
		else if (deg[v[i]] < deg[u[i]]) add(v[i], u[i]);
		else if (u[i] < v[i]) add(u[i], v[i]);
		else add(v[i], u[i]);
	}
	for (int i = 0; i < cnt; i++){
		for (auto u : vec[i]) blo[u] = 1;
		for (auto u : vec[i]) for (auto v : vec[u]) res += blo[v];
		for (auto u : vec[i]) blo[u] = 0;
	}
	return res;
}
```
