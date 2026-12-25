# Solution

~~我们偷一张图：~~

![来自 tommymio 的 blog](https://cdn.luogu.com.cn/upload/image_hosting/g8zn09pr.png)

每一种蓝线都只会连接着三个点，形如图中的 3,1,2 与 3,5,6，也就是一个父亲和它的某两个儿子 或者 一个点与它的父亲和儿子。

不过，这两种其实可以转化成同一种，因为我们可以通过改变根节点，来使得原先的 父亲与两个儿子 变为 父亲自己和儿子。

所以，换根 dp。

$dp_{i,0/1}$ 表示 $i$ 点是否作为蓝线中点时的最大价值。

对于 $\forall j \in \operatorname{son_i}, w=\operatorname{dis}( i,j )$，有转移式：

+ $dp_{i,0}=\sum\max\{ dp_{j,0},dp_{j,1}+w \}$

第一种是 $i$ 与 $j$ 之间连红线，第二种是 $j$ 作为蓝线中点。

+ $dp_{i,1}=dp_{i,0}+\max\{ dp_{j,0}+w-\max\{ dp_{j,0},dp_{j,1}+w \} \}$

$j$ 作为蓝线下端，其余儿子和上面一样转移，~~为了偷懒，~~ 可使用 $dp_{i,0}$ 作为初值，然后减去之前的贡献并加上 $j$ 当前作为蓝线下端的贡献。

接下来写换根 dp。

$i$ 往 $j$ 换根时，如果 $j$ 的贡献正好是 $dp_{i,1}$ 中取到 $\max$ 的那个儿子，这个时候因为 $i$ 已经是 $j$ 的子节点了，所以 $dp_{i,1}$ 后面的那一坨要重新选个值来取。

套路，记录转移时的最大值和次大值，如果最大值在换根时寄了，就改用次大值计算 dp 值。

对于写换根的技巧，就是把 $i$ 当作 $j$ 的一个儿子，~~然后将前面的转移复制下来，调换 $i$ 与 $j$ 的位置，~~ 到处修修补补，把 $i$ 中 $j$ 存在的贡献消除掉就好了。

# Code
```cpp
//val[0/1]: 最大值 / 次大值
void dfs(const int& p, const int& dad) {
	val[p][0] = val[p][1] = 0xc0c0c0c0;
	for (const edge& i : v[p]) {
		if (i.to == dad)
			continue;
		dfs(i.to, p);
		dp[p][0] += std::max(dp[i.to][0], dp[i.to][1] + i.val);
		if (val[p][0] < dp[i.to][0] + i.val - std::max(dp[i.to][0], dp[i.to][1] + i.val))
			val[p][1] = val[p][0],
			val[p][0] = dp[i.to][0] + i.val - std::max(dp[i.to][0], dp[i.to][1] + i.val);
		else
			val[p][1] = std::max(val[p][1], dp[i.to][0] + i.val - std::max(dp[i.to][0], dp[i.to][1] + i.val));
	}
	dp[p][1] = dp[p][0] + val[p][0];
}
void change(const int& p, const int& dad) {
	for (const edge& i : v[p]) {
		if (i.to == dad)
			continue;
		int _dp[2];//dp[0/1] 除去当前儿子节点贡献后的权值
		_dp[0] = dp[p][0] - std::max(dp[i.to][0], dp[i.to][1] + i.val);
		if (val[p][0] != dp[i.to][0] + i.val - std::max(dp[i.to][0], dp[i.to][1] + i.val))//最大值与当前儿子节点无关
			_dp[1] = _dp[0] + val[p][0];//可以继续沿用最大值
		else
			_dp[1] = _dp[0] + val[p][1];//否则使用次大值更新
		dp[i.to][0] += std::max(_dp[0], _dp[1] + i.val);
		if (val[i.to][0] < _dp[0] + i.val - std::max(_dp[0], _dp[1] + i.val))
			val[i.to][1] = val[i.to][0], val[i.to][0] = _dp[0] + i.val - std::max(_dp[0], _dp[1] + i.val);
		else
			val[i.to][1] = std::max(val[i.to][1], _dp[0] + i.val - std::max(_dp[0], _dp[1] + i.val));
		//更新换根后当前儿子节点的 val
		dp[i.to][1] = dp[i.to][0] + val[i.to][0];
		change(i.to, p);
	}
}
```
