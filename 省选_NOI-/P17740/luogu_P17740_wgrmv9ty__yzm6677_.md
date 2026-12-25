非常有趣的构造。

不难往递归构造的方向去想，假设我们现在考虑 $n$ 个点，那么我们把第 $n$ 个点剥离出来，恰好有 $n-1$ 条边和它是相邻的，于是我们想到用那条长度为 $n-1$ 的路径串起来这些边。

但是这显然是不可能的，因为我们从 $n$ 走到外面一个点之后，我们还需要一个点作为桥梁绕回来。于是我们进一步考虑拿 $n-1,n$ 两个点出来，这样还没用的边就是 $n-1,n$ 各自与 $1\leq u\leq n-2$ 的所有 $u$ 的边和 $(n-1,n)$，而这些边恰好够我们连出最长的这两条长度分别为 $n-1,n-2$ 的路径。

这是可以做到的，容易发现我们只需要用场上每个点作为中转，在这两个点之间反复横跳就可以了，而 $n-1,n-2$ 又恰好会有一个奇数，我们就把 $(n-1,n)$ 给那条奇数长度的路径。

这里放两个图直观一点。

![](https://cdn.luogu.com.cn/upload/image_hosting/u5uv2t1y.webp)

![](https://cdn.luogu.com.cn/upload/image_hosting/c3z7840f.webp)

递归求解 $n-2$ 的情况即可。

```cpp
void sol(int n) {
	if(n == 1) return;
	else if(n == 2) {
		cout << "1 2\n";
		return;
	}
	sol(n - 2);
	if(n & 1) {
		cout << n << ' ';
		int i;
		for(i = 1; i <= n / 2 - 1; i++) cout << i << ' ' << n - (i & 1) << ' ';
		cout << n - (i & 1) << '\n' << n - (~i & 1) << ' ';
		for(; i <= n - 2; i++) cout << i << ' ' << n - (i & 1) << ' ';
		cout << '\n';
	} else {
		cout << n << ' ';
		int i;
		for(i = 1; i <= n / 2 - 1; i++) cout << i << ' ' << n - (i & 1) << ' ';
		cout << '\n' << n - (~i & 1) << ' ';
		for(; i <= n - 2; i++) cout << i << ' ' << n - (i & 1) << ' ';
		cout << n - (i & 1) << '\n';
	}
}
```
