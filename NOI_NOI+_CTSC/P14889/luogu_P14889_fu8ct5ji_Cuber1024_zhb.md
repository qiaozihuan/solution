大众异或哈希的方法。

## 解题分析

一个很显然的结论，如果 $k$ 是汇点，当且仅当除了 $k$ 之外其他点都只有 $1$ 的出度且 $k$ 没有出度。我们需要一个工具，来判断是否满足这样的条件。

用什么工具呢？考虑一下，因为一共只有 $n-1$ 条边，所以如果有一个点出度大于 $1$，则必然有点的度数为 $0$。因此考虑**异或哈希**。

那么，我们考虑给每个点赋一个随机权值 $w_i$，记 $d_i$ 为 $i$ 的出度，$sum = \bigoplus_{i = 1}^n w_i, val_i = w_i \times [2 \nmid d_i]$。如果 $sum \oplus w_k = \bigoplus_{i = 1}^n val_i$，则合法。

考虑怎么维护 $\bigoplus_{i = 1}^n val_i$，其实现在就比较简单了，有一个 trick 就是先固定一个根，将连向儿子和连向父亲的边信息分开，这样子改变一个点的信息只与其直接儿子和父亲有关，和其他点完全没有关系。按照题意模拟即可。

但是直接模拟时间复杂度会爆炸，考虑在父亲节点上打懒标记，表示儿子是否需要进行反转。

具体地，维护以下数组：

- 儿子节点的数量与异或和；
- 该节点所有的儿子边的方向，以及其是否与其父亲边的标准方向相同。换言之，一条边的方向是父亲节点的标准方向异或儿子边的偏移量，标准可以自己定；
- 有多少个儿子偏移了自己的标准方向，以及他们的异或和；
- 该节点作为父亲节点打的懒标记的版本号，以及作为儿子节点修改的版本号。若一个节点的修改版本号与父亲的懒标记号不同，表示需要从父亲处下传懒标记。

有点绕，但维护了这些数组整体就会比较简单了。

注意到 $n \le 10^6$ 有爆栈的可能，所以写的 bfs。

```cpp
#include<iostream>
#include<random>
#include<queue>
#include<time.h>
using namespace std;
const int N = 1e6+5;
vector<int> g[N];
pair<int,int> edg[N];
void add(int x, int y)
{
	g[x].push_back(y);
	g[y].push_back(x);
}
long long val[N], sum, res;
void init(int n)
{
	mt19937 gen(time(NULL));
	uniform_int_distribution<long long> dist(1e18, 2e18);
	for(int i = 1; i <= n; i++)
		val[i] = dist(gen);
}
long long sonval[N], soncnt[N], diffval[N], diffcnt[N];
int tagnum[N], tagself[N];
bool mode[N], diffedg[N];    // 0：fa -> son   1: son -> fa 
int fa[N];
void bfs()
{
	queue<int> q;
	q.push(1);
	int now;
	while(!q.empty())
	{
		now = q.front();
		q.pop();
		for(int to : g[now])
		{
			if(to == fa[now])
				continue;
			fa[to] = now;
			sonval[now] ^= val[to];
			soncnt[now]++;
			q.push(to);
		}
	}
}
void getans(int k)
{
	if(res == (sum ^ val[k]))
		cout << "YES\n";
	else
		cout << "NO\n";
}
void push_down(int x)
{
	if(tagnum[fa[x]] != tagself[x])
	{
		tagself[x] = tagnum[fa[x]];
		diffedg[x] = 0;
	}
}
int getfa(int x)
{
	push_down(x);
	return mode[fa[x]] ^ diffedg[x];
}
void change_fa(int x)
{
	push_down(x);
	res ^= val[x] ^ val[fa[x]];
	diffcnt[fa[x]] += (diffedg[x] ? -1 : 1);
	diffval[fa[x]] ^= val[x];
	diffedg[x] ^= 1;
}
void change_son(int x, int d)
{
	if(mode[x] == d)    // 反转 diff == 1 
	{
		res ^= diffval[x];
		if(diffcnt[x] & 1)
			res ^= val[x];
	}
	else
	{
		res ^= diffval[x] ^ sonval[x];
		if((soncnt[x] - diffcnt[x]) & 1)
			res ^= val[x];
	}
	mode[x] = d;
	diffcnt[x] = 0;
	diffval[x] = 0;
	tagnum[x]++;
}
int main()
{
	int n, q, k, i, j, op, x, y, temp;
	cin >> n >> k >> q;
	init(n);
	for(i = 1; i < n; i++)
	{
		cin >> x >> y;
		edg[i] = make_pair(x, y);
		add(x, y);
		res ^= val[x]; 
	}
	for(i = 1; i <= n; i++)
		sum ^= val[i];
	bfs();
	for(i = 1; i < n; i++)
	{
		if(fa[edg[i].first] == edg[i].second)    // son -> fa
		{
			diffedg[edg[i].first] = 1;
			diffcnt[edg[i].second]++;
			diffval[edg[i].second] ^= val[edg[i].first];
		}
		else                                 // fa -> son
		{
			diffedg[edg[i].second] = 0;
		}
	}
	getans(k);
	while(q--)
	{
		cin >> op;
		if(op == 1)
		{
			cin >> x >> y;
			if(fa[y] == x)
				swap(x, y);
			change_fa(x);
		}
		else if(op == 2)
		{
			cin >> x;
			change_son(x, 0);
			if(x != 1 && getfa(x) == 0)
				change_fa(x);
		}
		else if(op == 3)
		{
			cin >> x;
			change_son(x, 1);
			if(x != 1 && getfa(x) == 1)
				change_fa(x);
		}
		else if(op == 4)
		{
			cin >> x;
			if(x != 1)
				change_fa(x);
			res ^= sonval[x];
			if(soncnt[x] & 1)
				res ^= val[x];
			mode[x] ^= 1;
		}
		else if(op == 5)
		{
			cin >> k;
		}
		getans(k);
	}
	return 0;
}
```
