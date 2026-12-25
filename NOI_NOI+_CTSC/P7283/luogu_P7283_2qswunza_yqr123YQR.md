### 分析
点分治板板。

其他都是板板，只考虑子树信息合并的部分。

设将已经求出的，子树内每点 $i$ 至当前分治重心 $rt$ 的路径信息记录在 `dist` 中。

因为最大值不好处理，故将 `dist` 按题面的 $w$ 递增排序，扫一遍，最大值即为当前路径的 $w$。此时考虑 $l$ 的限制，易知贡献为此前 $l'\leqslant w-k-l$ 的路径数量，以树状数组维护。

上面的方法会算重，同理减去各儿子子树内的贡献即可。
### 代码
```cpp
//......
std::vector<edge> g[maxn];
struct BIT {/*......*/}bit;//树状数组
void devide(int k)
{
	// printf("%d\n", k);
	del[k] = true;
	int lastcnt = 0;
	for(edge i : g[k])
	{
		int to = i.to;
		if(del[to]) continue;
		calcdist(to, -1, i.value, 1);
		std::sort(dist + lastcnt + 1, dist + cnt + 1);
		for(int j = lastcnt + 1; j <= cnt; j++)//减去子树内部的贡献
		{
			ans -= bit.query(dist[j].value - m - dist[j].to);
			bit.modify(dist[j].to, 1);
		}
		for(int j = lastcnt + 1; j <= cnt; j++) bit.modify(dist[j].to, -1);
		lastcnt = cnt;
	}
	std::sort(dist + 1, dist + 1 + cnt);
	for(int i = 1; i <= cnt; i++)//加上整体的贡献
	{
		if(dist[i].value - dist[i].to >= m) ans++;//考虑单条路径合法的情况
		ans += bit.query(dist[i].value - m - dist[i].to);
		bit.modify(dist[i].to, 1);
	}
	for(int i = 1; i <= cnt; i++) bit.modify(dist[i].to, -1);
	cnt = 0;
	for(edge i : g[k])
	{
		int to = i.to;
		if(del[to]) continue;
		rtmx = nown = sz[to];
		calcsize(to, -1, 1);
		calcsize(rt, -1, 0);
		devide(rt);
	}
}
int main()
{
	//init......
	printf("%lld\n", ans << 1);//因为为有序数对，故需 ×2
	return 0;
}
```
