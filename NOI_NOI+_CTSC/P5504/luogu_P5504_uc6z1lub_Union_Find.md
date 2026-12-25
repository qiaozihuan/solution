首先我们可以发现这是一个 dp，我们定义 $f_i$ 表示前 $i$ 个数权值之和最大值。我们可以枚举 $j$，就有

$$f_i = \max\{f_{j-1} + val(j,i)\}$$

其中 $val(j,i)$ 表示区间 $[j,i]$ 的权值。我们似乎没有什么好的去表示 $val(j, i)$ 的方法，所以这个式子是 $O(n^3)$ 的，可以倒着枚举 $j$ 做到 $O(n^2)$，这都不是关键，因为我们无法进一步优化。

但是我们可以注意到，我们划分的区间 $[l,r]$ 要满足 $a_l = a_r$，否则我们可以把 $r$ 单独分成一段，权值和会变大。于是我们仍然用上面的转移，但是枚举的 $j$ 必须满足 $a_j=a_i$。

我们对于每个颜色开 `vector` 存位置，同时记录 $num_i$ 表示第 $i$ 个数是第几个出现的 $a_i$。

那么我们就有

$$f_i = \max_{a_j=a_i}\{f_{j-1}+a_i(num_i-num_j+1)^2\}$$

这个式子暴力做是 $O(n^2)$ 的，但是在原数据下可以通过，现在不行了。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define il inline
#define N 100005
il int rd(){
	int s = 0, w = 1;
	char ch = getchar();
	for (;ch < '0' || ch > '9'; ch = getchar()) if (ch == '-') w = -1;
	for (;ch >= '0' && ch <= '9'; ch = getchar()) s = ((s << 1) + (s << 3) + ch - '0');
	return s * w;
}
int n, a[N], num[N];
ll f[N];
vector <int> pos[N];
signed main(){
	n = rd();
	for (int i = 1; i <= n; i++) a[i] = rd(), num[i] = pos[a[i]].size(), pos[a[i]].push_back(i);
	for (int i = 1; i <= n; i++){
		for (int j = 0; j <= num[i]; j++) f[i] = max(f[i], f[pos[a[i]][j] - 1] + 1ll * a[i] * (num[i] - j + 1) * (num[i] - j + 1));
	}
	printf ("%lld\n", f[n]);
	return 0;
}
```

现在我们考虑优化。先拆开平方的式子，然后分离出与 $j$ 无关的项。

$$f_i = a_i(num_i+1)^2 + \max_{a_j=a_i}\{f_{j-1}+a_inum_j^2-2a_i(num_i+1)num_j\}$$

我们后文为了方便表示，用 $p$ 代表枚举的 $i$，用 $i$ 表示 $a_p$，$j$ 表示 $num_p$，转移的 $j$ 用 $k$ 表示，用 $c_i$ 表示 $num_i$。式子可以写成下面的样子。

$$f_p = i(j+1)^2 + \max_{a_k=i}\{f_{k-1}+ic_k^2-2i(j+1)c_k\}$$

注意到这是一个斜率优化的式子，我们可以套一下公式。

设 $t_1 < t_2 < i$ 且 $a_{t_1} = a_{t_2} = i$，考虑从 $t_2$ 转移优于从 $t_1$ 转移的条件。

$$\begin{equation}\begin{matrix}\begin{aligned}
f_{t_2-1}+ic_{t_2}^2-2i(j+1)c_{t_2} &> f_{t_1-1}+ic_{t_1}^2-2i(j+1)c_{t_1}\\
\frac{(f_{t_2-1}+ic_{t_2}^2)-(f_{t_1-1}+ic_{t_1}^2)}{c_{t_2}-c_{t_1}} &> 2i(j+1)
\end{aligned}\end{matrix}\end{equation}$$

于是我们就有 $X_k = c_k,Y_k = f_{k-1}+ic_k^2,k = 2i(j+1)$。

这题是求最大值，所以维护上凸包。因为斜率递增，所以我们要用单调栈而非单调队列。

注意细节即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define il inline
#define N 100005
il int rd(){
	int s = 0, w = 1;
	char ch = getchar();
	for (;ch < '0' || ch > '9'; ch = getchar()) if (ch == '-') w = -1;
	for (;ch >= '0' && ch <= '9'; ch = getchar()) s = ((s << 1) + (s << 3) + ch - '0');
	return s * w;
}
int n, a[N], num[N], c[N], f[N];
il int subX(int i, int j){return num[i] - num[j];}
il int subY(int i, int j){return f[i - 1] + a[i] * num[i] * num[i] - f[j - 1] - a[j] * num[j] * num[j];}
il void calc(int i, int j){f[i] = f[j - 1] + a[i] * (num[i] - num[j] + 1) * (num[i] - num[j] + 1);}
struct Stack{
	vector <int> stk;
	il int size(){return stk.size();}
	il void pop(){stk.pop_back();}
	il void push(int x){stk.push_back(x);}
	auto& operator [](const int &x){return stk[size() - x - 1];}
}stk[N];
signed main(){
	n = rd();
	for (int i = 1; i <= n; i++) a[i] = rd(), num[i] = (c[a[i]]++);
	for (int p = 1; p <= n; p++){
		int i = a[p], j = num[p];
		while (stk[i].size() >= 2 && subY(p, stk[i][0]) * subX(stk[i][0], stk[i][1]) >= subY(stk[i][0], stk[i][1]) * subX(p, stk[i][0])) stk[i].pop();
		stk[i].push(p);
		while (stk[i].size() >= 2 && subY(stk[i][0], stk[i][1]) <= 2 * i * (j + 1) * subX(stk[i][0], stk[i][1])) stk[i].pop();
		calc(p, stk[i][0]);
	}
	printf ("%lld\n", f[n]);
	return 0;
}

```
