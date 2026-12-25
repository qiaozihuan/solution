面积并，尝试扫描线。

考虑一根以圆心为端点绕着原转的扫描线，讲所有扫过的半径加入一个数据结构，那么被至少 $k$ 个扇形覆盖的面积就是当前第 $k$ 大的半径覆盖的面积。

这一块的面积就是 $\frac{r^2\pi}{2m}\times\frac{2m}{\pi}=r^2$。随便维护一下即可。

我比较懒所以用的 pbds。

:::success[代码]{open}
```cpp line-numbers
#include<bits/stdc++.h>
#include<bits/extc++.h>
using namespace std;
using namespace __gnu_pbds;
typedef long long ll;
typedef tree<pair<int, int>, null_type, less<pair<int, int>>, rb_tree_tag, tree_order_statistics_node_update> Tree;
const int N = 1e5 + 5;
Tree tr;
int n, m, k;
struct edge
{
	int x, type, r, id;
};
vector<edge> edges;
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	// freopen(".in", "r", stdin);
	// freopen(".out", "w", stdout);
	cin >> n >> m >> k;
	for(int i = 1; i <= n; i++)
	{
		int r, a1, a2;
		cin >> r >> a1 >> a2;
		if(a1 < a2)
		{
			edges.push_back({a1, 1, r, i});
			edges.push_back({a2, -1, r, i});
		}
		else if(a1 > a2)
		{
			tr.insert({r, i});
			edges.push_back({a2, -1, r, i});
			edges.push_back({a1, 1, r, i});
		}
	}
	edges.push_back({-m, 0, 0, 0});
	edges.push_back({m, 0, 0, 0});
	sort(edges.begin(), edges.end(), [](edge x, edge y)
	{
		return x.x < y.x;
	});
	ll ans = 0;
	for(int i = 0; i < edges.size(); )
	{
		int j = i;
		while(j < edges.size() && edges[j].x == edges[i].x)
		{
			if(edges[j].type == 1) tr.insert({edges[j].r, edges[j].id});
			else if(edges[j].type == -1) tr.erase({edges[j].r, edges[j].id});
			j++;
		}
		if(j < edges.size() && tr.size() >= k)
		{
			ll r = tr.find_by_order(tr.size() - k) -> first;
			ans += r * r * (edges[j].x - edges[i].x);
		}
		i = j;
	}
	cout << ans;
	return 0;
}
```
:::
