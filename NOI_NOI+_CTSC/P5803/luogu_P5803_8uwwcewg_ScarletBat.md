# 前言
$O(n\log n)$，但是瓶颈在于排序，而且很好写。
# 做法
首先考虑刻画 $1$ 到 $n$ 的路径（下文记为 $\operatorname{path}(1,n)$）。把 $a$ 从小到大排一遍序，发现这个路径就是序列 $a$ 中的一个严格上升子序列。  
因为要求 $\operatorname{path}(1,n)$ 的边权最大，那么就相当于要把所有节点的父节点尽量往小了选。所以 $\operatorname{path}(1,n)$ 中每个点的父亲每次贪心地选小的，其它不在路径上的点，父亲肯定选剩下 $a$ 中最小的 $a_i$。判断完无解后，答案就是剩下 $a$ 中前 $k$ 大的 $a_i$ 之和。  
剩下的问题就只剩下判断无解了，接下来是几个要用的性质以及证明。  

性质一：若存在 $a_i>i$ 则全都无解。
:::info[证明]
题面要求 $p_i<i$，所以当 $a_i>i$ 时无法为节点 $i$ 找到合法的父亲，因此无解。
:::
性质二：若存在 $a_i=i$ 则节点 $i$ 必然在 $\operatorname{path}(1,n)$ 上。
:::info[证明]
$a_i=i$ 即只有前 $i-1$ 个 $a$ 比 $i$ 要小，所以第 $i$ 个点及以后的所有父亲节点后会大于等于 $i$。所以节点 $n$ 必然有一个父亲是 $i$。
:::
性质三：$n$ 的深度不会超过序列 $a$ 中的最长严格上升子序列长度。
:::info[证明]
不难发现吧。（
:::
根据以上三条性质，容易求出有解时 $k$ 的范围，然后就做完了。
:::info[代码]
```cpp
const int N = 2e5 + 5; // 记得开 long long

int n ;
int a[N] ;
bool vis[N] ;

signed main ()
{
	n = read ();
	fro (i , 1 , 2 * (n - 1)) a[i] = read ();
	std :: sort (a + 1 , a + 2 * n - 2 + 1);
	int lst = 0 , now = 1 , res = 0 , x = 2 * n - 2 , st = 0;
	fro (i , 1 , n - 1) (a[i] > i ? st = n : st += a[i] == i);
	fro (k , 1 , n - 1)
	{
		while (now <= 2 * n - 2 && lst >= a[now]) now++;
		if (now > 2 * n - 2) { std :: cout << -1 << " "; continue; }
		vis[now] = 1 , lst = a[now];
		if (now > x)
		{
			while (vis[x]) x--;
			res += a[x--] - a[now];
		}

		while (vis[x]) x--;
		res += a[x--];

		if (k < st) { std :: cout << -1 << " "; continue; }
		std :: cout << res << " ";
	}
	return 0;
}
```
:::
