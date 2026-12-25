来点不用 LCT 的 $O(n \log^2 n)$ 做法。  
完整的思维链可以 [看这里](https://www.cnblogs.com/-Houraisan-Kaguya/p/18326161)。  

---
### baka's trick

（好像是叫这个，不知道为什么）  

第一步处理略过，我们现在需要对于每个左端点 $l$ 求一个最小的右端点 $r$ 使得 $[l, r]$ 成环。  
维护连通性可以考虑并查集。  
由于需要加边、删边，那就考虑可撤销并查集。  

现在的问题在于，可撤销并查集类似于栈（只能删除最后加入的边），而我们需要维护的结构类似队列（每次删除最先加入的边）  
也即，我们需要某种用栈来维护队列的算法。  

我们来考虑在序列上建立线段树，树上每个节点存储其管辖区间内的所有的边。  
对于一个区间 $[l, r]$，将其在线段树上划分为 $O(\log n)$ 个节点，然后按照深度**从浅到深**的顺序依次加入到并查集中。  
每当 $r$ 变大或者 $l$ 变小的时候，对发生变化的节点进行暴力维护。  
接下来我们来证明这个算法的复杂度。  

先只考虑插入的部分，由于线段树上的每个节点至多被 `push` 进来一次（$r$ 刚好与该节点的右端点重合） `pop` 出去一次（使用了这个节点的祖先节点）。  
删除部分同理。因此整个过程每个节点至多被操作 $O(1)$ 次。  
我们知道线段树上所有子树大小之和为 $O(n \log n)$，所以总时间 $O(n \log^2 n)$。  

不难发现这个算法与二进制分组等价。  
直接维护两套二进制分组 $A, B$，$A$ 删除 $B$ 插入，当 $A$ 为空时取 $B$ 中最大的段放入 $A$。  
常数比 LCT 小很多，所以跑得很快。  

贴代码~

```cpp
#include <vector>
#include <stdio.h>
#include <algorithm>
using namespace std;
const int B = 1 << 20;
char buf[B], *st, *ed;
inline char gc()
{
	if (st == ed)
	{
		ed = buf + fread(buf, 1, B, stdin);
		st = buf;
	}
	return *(st++);
}
namespace mset
{
	const int sz1 = 400005, sz2 = 200005;
	int fa[sz1], siz[sz1];
	int sta[sz2];

	void init(int n)
	{
		for (int i = 1; i <= n; ++i)
			fa[i] = i;
		for (int i = 1; i <= n; ++i)
			siz[i] = 1;
	}
	
	int find(int a)
	{
		while (a != fa[a])
			a = fa[fa[a]];
		return a;
	}

	void net(int a, int b)
	{
		a = find(a); b = find(b);
		if (siz[a] < siz[b])
			swap(a, b);
		sta[++sta[0]] = b;
		fa[b] = a; siz[a] += siz[b];
	}

	void bak(int a)
	{
		while (a --> 0)
		{
			int x = sta[sta[0]--];
			siz[fa[x]] -= siz[x];
			fa[x] = x;
		}
	}
}

namespace quegraph
{
	const int B = 19;
	const int sz = 200005;
	struct node
	{
		int a, b;
	};
	int now, ano;
	node tmp[sz];
	node *rt = tmp, *lf = rt - 1;

	void init(int n)
	{
		mset::init(n);
	}

	void reinsertr(int i)
	{
		for (int j = now & ~((1 << i + 1) - 1), k = j ^ 1 << i; j < k; ++j)
			mset::net(rt[j].a, rt[j].b);
	}

	void reinsertl(int i)
	{
		for (int j = ano & ~((1 << i + 1) - 1), k = j ^ 1 << i; j < k; ++j)
			mset::net(lf[-j].a, lf[-j].b);
	}

	void insert(int a, int b)
	{
		int x = __builtin_ctz(now + 1);
		int sum = (1 << x) - 1 + (ano & (1 << x) - 1);
		mset::bak(sum);
		rt[now].a = a; rt[now].b = b; ++now;
		reinsertr(x);
		for (int i = x - 1; i >= 0; --i)
			if (ano & 1 << i)
				reinsertl(i);
	}

	void del()
	{
		if (ano == 0)
		{
			int x = __lg(now), y = 1 << x;
			now ^= y; ano = y;
			rt += y; lf += y;
		}
		int sum = 0, x = __builtin_ctz(ano);
		sum = (1 << x) + (now & (1 << x + 1) - 1);
		mset::bak(sum); --ano;
		if (now & 1 << x)
			reinsertr(x);
		for (int i = x - 1; i >= 0; --i)
		{
			reinsertl(i);
			if (now & 1 << i)
				reinsertr(i);
		}
	}
}

const int sz = 200005;
struct edg
{
	int a, b;
};
edg num[sz];
int m;
long long ans[sz], ano[sz];
int read();
int main()
{
	m = read();
	quegraph::init(m * 2);
	for (int i = 1; i <= m; ++i)
	{
		num[i].a = read();
		num[i].b = read();
	}
	for (int l = 1, r = 1; l <= m; ++l)
	{
		while (r <= m && mset::find(num[r].a) != mset::find(num[r].b))
		{
			quegraph::insert(num[r].a, num[r].b);
			++r;
		}
		if (r > m)
			break;
		++ano[m]; --ano[r];
		long long tmp = (m - r + 1ll);
		ans[l] += tmp; ans[r + 1] -= tmp;
		quegraph::del();
	}
	for (int i = m; i; --i)
		ano[i] += ano[i + 1];
	for (int i = 1; i <= m; ++i)
	{
		ans[i] += ans[i - 1];
		printf ("%lld ", ans[i] + ano[i] * (m - i + 1));
	}
	return 0;
}

int read()
{
	int x = 0;
	char c = gc();
	while (c < '0') c = gc();
	do {
		x = x * 10 + (c & 15);
		c = gc();
	}while (c >= '0');
	return x;
}
```
