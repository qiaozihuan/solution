终于自己做出一个 slope trick 题了。

发现等价于给每个数赋正负号求和。而合法正负分配方法的充要条件是把正看成 $+1$，负看成 $-1$，所有后缀和都在 $[0,n]$ 之间。

于是翻转序列并设计 dp：$f_{i,j}$ 表示前 $i$ 个，和为 $j$ 的最大总和。

$$f_{i,j}=\max\{f_{i-1,j-1}+a_i,f_{i-1,j+1}-a_i\}$$

画画图发现其实 $f_i$ 是关于 $j$ 上凸的。

![](https://cdn.luogu.com.cn/upload/image_hosting/mtpemy9f.png)

并且结合图像发现其实对于 $j$ 的一段前缀是采取了后者的转移，而剩余的后缀是前者转移。

列出方程发现我们只需要在间距为 $2$ 的差分上二分出一个位置，前半部分 $\ge 2a_i$，后半部分 $\lt 2a_i$ 即可。然后可以选一个你喜欢的数据结构维护这个差分。

$\Theta(n\log n)$。~~纯口胡代码还没写。~~ 写完了，800B。

```cpp
void solve() {
	cin >> n >> m;
	rep(i, 1, m) cin >> a[i];
	reverse(a + 1, a + 1 + m);
	multiset<int> s; int now = 0;
	rep(i, 1, m) {
		if (i & 1) now += max(a[i], (s.size() ? *prev(s.end()) : (int) -1e18) - a[i]);
		else now -= a[i];
		int dc = min((n - (i - 1 & 1)) / 2, (i - 1) / 2), nc = min((n - (i & 1)) / 2, i / 2);
		s.insert(a[i] * 2);
		if (nc == dc) {
			if (i & 1) s.erase(prev(s.end()));
			else s.erase(s.begin());
		} else if (nc < dc) {
			s.erase(s.begin());
			s.erase(prev(s.end()));
		}
	}
	for (int i : s) if (i > 0) now += i; 
	cout << now << endl;
}
```
