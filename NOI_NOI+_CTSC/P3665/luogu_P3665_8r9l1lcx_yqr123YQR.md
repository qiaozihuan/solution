### 分析
我们可得以下二结论：
+ 答案必为一条边的边权

  若为一条路径，利用反证，可知必有路径上一边满足条件，其长度一定比路径总长短。
+ 答案所在边必为最小生成树树边

  若为非树边，则树上连接两端点的路径同样合题。由上条，其中又必有一条合法边。再由最小生成树性质，这条树边一定不比此非树边长，自然选该树边不劣。

综上，我们只需单独拎出最小生成树，在树上维护父子不同色的最短边。这个很容易想到单次修改 $O(\log n)$、查询 $O(1)$ 的实现：

对于每个点 $i$，以 $mn_{i,j}$ 维护颜色为 $j$ 的子节点中，与 $i$ 的距离所构成的可重集；以 $len_i$ 维护 $i$ 与其每种颜色的子节点形成的最短合法边的可重集。再以 $ans$ 维护每个点与其子节点形成的最短合法边的可重集合。

~~至于怎么实操就不说了~~
### 代码
```cpp
//......
int n, m, K, q, f[maxn + 5], v[maxn + 5], d[maxn + 5];//v：点权 d：与父节点连边的边权
struct edge {
	int st, to, value;
	friend bool operator < (const edge &a, const edge &b) {return a.value < b.value;}
}s[maxm + 5];
std::vector<edge> g[maxn + 5];
std::multiset<int> len[maxn + 5], ans;
std::unordered_map<int, std::multiset<int> > mn[maxn + 5];//定义同上文
void solve(int a, int b)
{
	if(f[a])
	{
		if(len[f[a]].size()) ans.erase(ans.find(*len[f[a]].begin()));
		if(v[a] != v[f[a]]) len[f[a]].erase(len[f[a]].find(*mn[f[a]][v[a]].begin()));
		mn[f[a]][v[a]].erase(mn[f[a]][v[a]].find(d[a]));
		if(v[a] != v[f[a]] && mn[f[a]][v[a]].size()) len[f[a]].insert(*mn[f[a]][v[a]].begin());
	}
	if(len[a].size()) ans.erase(ans.find(*len[a].begin()));
	if(mn[a][v[a]].size()) len[a].insert(*mn[a][v[a]].begin());
	int last = v[a];
	v[a] = b;
	if(f[a])
	{
		if(v[a] != v[f[a]] && mn[f[a]][v[a]].size()) len[f[a]].erase(len[f[a]].find(*mn[f[a]][v[a]].begin()));
		mn[f[a]][v[a]].insert(d[a]);
		if(v[a] != v[f[a]]) len[f[a]].insert(*mn[f[a]][v[a]].begin());
		if(len[f[a]].size()) ans.insert(*len[f[a]].begin());
	}
	if(mn[a][v[a]].size()) len[a].erase(len[a].find(*mn[a][v[a]].begin()));
	if(len[a].size()) ans.insert(*len[a].begin());
	printf("%d\n", *ans.begin());
}
int main()
{
  //init & kruscal & build......
	for(int i = 1, a, b; i <= q; i++) a = read(), b = read(), solve(a, b);
	return 0;
}
```
