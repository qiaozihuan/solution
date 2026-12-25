紫题？说是绿我都信。

看到最小连边，一般就是最小生成树了。接下来就会面临两个问题。

## 如何连边

由于是无向边，其实只用枚举每个数的倍数连边就可以了。那么这样会连多少条边呢？

对于数 $i$，在 $n$ 以内它的倍数个数为 $\lfloor \frac{n}{i} \rfloor$，而所有数都需要进行连边，故总连边数为

$$
\sum_{i=1}^n \lfloor \frac{n}{i} \rfloor
$$

可以反应过来这是[调和级数](https://www.cnblogs.com/zengziquan/p/18306405)，值约等于 $\log n$。故连边的复杂度是可接受的。

## 如何排序

要让连通块最多，可以尽量让每条边连接不同色的两个点。故连边时将边权设为是否不同色，排序时优先连接不同色（对于生成连通块有贡献的优先）。其他就按照题目中的排序方式。

用这种排序方式跑 Kruskal 即可。

## 代码

```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;

const int N = 5e5 + 5, M = 1e7 + 5;

int n, cnt, sum, c[N], fa[N];

struct edge{
	int u, v, w;
	bool operator<(edge a) const{
		if(w != a.w) return w < a.w;
		if(u + v != a.u + a.v) return u + v < a.u + a.v;
		return min(u, v) < min(a.u, a.v);
	}
} e[M];

int find(int x){
	return fa[x] == x ? x : fa[x] = find(fa[x]);
}

signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	
	cin >> n;
	for(int i = 1; i <= n; ++ i)
		cin >> c[i], fa[i] = i;
	
	for(int i = 1; i <= n; ++ i)
		for(int j = i * 2; j <= n; j += i)
			e[++ cnt] = {i, j, c[i] == c[j]};
	
	sort(e + 1, e + cnt + 1);
	for(int i = 1; i <= cnt; ++ i){
		int u = find(e[i].u), v = find(e[i].v);
		if(u != v){
			fa[u] = v;
			++ sum;
			cout << e[i].u << " " << e[i].v << "\n";
		}
		if(sum == n - 1)
			break;
	}
	
	return 0;
}
```
