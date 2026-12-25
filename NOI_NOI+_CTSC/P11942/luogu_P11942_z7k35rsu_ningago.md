类似的条件：[CF1214G](https://www.luogu.com.cn/problem/CF1214G)。

根据上面这个题，我们得到的结论是：将每一行 $i$ 看作一个 $n$ 位的二进制数 $S_i$，那么两两之间是包含关系，即对于 $i<j$，要么 $S_i\subseteq S_j$，要么 $S_j\subseteq S_i$。也就是说，当我们把行 $|S_i|$ 排序后，每一行都是在上一行的基础上把一些 $0$ 变成了 $1$（这也表明题目中交互库的行列 shuffle 没什么用）。

该结论在列上也同样成立。由此可以推导出一个性质：该矩阵要么存在一个全 $0$ 的行，要么存在一个全 $1$ 的列。**并且不会同时存在**（下记作 0-行 和 1-列）。

考虑一个用 $\leq 2n-1$ 次操作刻画整个矩阵的方式：每次选择一个 0-行或 1-列，将这一整行/一整列删去。直到矩阵被删空。

对于 Alice，我们对上述过程进行模拟。根据上面的结论，一个 1-列 只在删去了某个 0-行 后产生（或一开始就产生），那么若在删去 0-行 $x$ 后产生了 1-列 $y$，则将 $(x,y)$ 位置保留，这样 Bob 就能判定 $y$ 这一列在什么时刻变为 1-列。产生 0-行 的过程同理。

对于 Bob，我们将上述的模拟过程进行修改：每次选择一个**不存在 $1$ 的行**或**不存在 $0$ 的列**，将这一整行/一整列删去，并将删去的元素赋值位对应的 $0$ 或 $1$。根据 Alice 保留下来的位置，Bob 得到的矩阵仍然会满足上面的结论。

这样就解决了这个问题。一个细节是注意全 $0$ 的矩阵 Bob 可能会得到这样的信息：

```
-1 -1 -1
-1 -1 -1
 0  0  0
```

那么不妨在 Bob 的模拟过程中，先尝试填所有 0-行，再尝试填所有 1-列，以此循环即可。

```cpp
#define N 510
int n, a[N][N];
bool visx[N], visy[N];
int cntx[N], cnty[N];

void send(std::vector<std::vector<int>> _mp)
{
	n = _mp.size();
	for(int i = 0; i < n; i++) for(int j = 0; j < n; j++) a[i][j] = _mp[i][j];
	int nowx = n, nowy = n;
	for(int i = 0; i < n; i++) visx[i] = visy[i] = 0;
	while(nowx && nowy)
	{
		for(int i = 0; i < n; i++) cntx[i] = cnty[i] = 0;
		for(int i = 0; i < n; i++) if(!visx[i]) for(int j = 0; j < n; j++) if(!visy[j]) cntx[i] += (a[i][j] == 0), cnty[j] += (a[i][j] == 1);
		for(int i = 0; i < n; i++) if(!visx[i] && cntx[i] == nowy)
		{
			visx[i] = 1; --nowx;
			for(int j = 0; j < n; j++) if(!visy[j] && cnty[j] == nowx) select(i, j);
		}
		if(!nowx) break;
		for(int i = 0; i < n; i++) cntx[i] = cnty[i] = 0;
		for(int i = 0; i < n; i++) if(!visx[i]) for(int j = 0; j < n; j++) if(!visy[j]) cntx[i] += (a[i][j] == 0), cnty[j] += (a[i][j] == 1);
		for(int i = 0; i < n; i++) if(!visy[i] && cnty[i] == nowx)
		{
			visy[i] = 1; --nowy;
			for(int j = 0; j < n; j++) if(!visx[j] && cntx[j] == nowy) select(j, i);
		}
	}
}

std::vector<std::vector<int>> reconstruct(std::vector<std::vector<int>> _mp)
{
	n = _mp.size();
	for(int i = 0; i < n; i++) for(int j = 0; j < n; j++) a[i][j] = _mp[i][j];
	int nowx = n, nowy = n;
	for(int i = 0; i < n; i++) visx[i] = visy[i] = 0;
	while(nowx && nowy)
	{
		for(int i = 0; i < n; i++) cntx[i] = cnty[i] = 0;
		for(int i = 0; i < n; i++) if(!visx[i]) for(int j = 0; j < n; j++) if(!visy[j]) cntx[i] += (a[i][j] != 1), cnty[j] += (a[i][j] != 0);
		for(int i = 0; i < n; i++) if(!visx[i] && cntx[i] == nowy)
		{
			visx[i] = 1; --nowx;
			for(int j = 0; j < n; j++) if(!visy[j]) a[i][j] = 0;
		}
		if(!nowx) break;
		for(int i = 0; i < n; i++) cntx[i] = cnty[i] = 0;
		for(int i = 0; i < n; i++) if(!visx[i]) for(int j = 0; j < n; j++) if(!visy[j]) cntx[i] += (a[i][j] != 1), cnty[j] += (a[i][j] != 0);
		for(int i = 0; i < n; i++) if(!visy[i] && cnty[i] == nowx)
		{
			visy[i] = 1; --nowy;
			for(int j = 0; j < n; j++) if(!visx[j]) a[j][i] = 1;
		}
	}
	std::vector<std::vector <int> > ret;
	for(int i = 0; i < n; i++)
	{
		std::vector <int> now;
		for(int j = 0; j < n; j++) now.push_back(a[i][j]);
		ret.push_back(now);
	}
	return ret;
}
```
