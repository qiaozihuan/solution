# Solution
题目要求从 $B$ 树中删一个节点，使其与 $A$ 树一样，求此节点编号最小值。

要求删一个点后两棵树同构，使用树哈希。若从暴力思路想，枚举 $B$ 的叶节点，再从中计算删一个节点后 $B$ 树的哈希值，若与 $A$ 的哈希值一样，则输出。

但其实可以进行优化，可以把求删点后 $B$ 树哈希值挪到外面，先算整棵树哈希值，再减掉叶子节点的哈希值，即剩下的哈希值。

具体的细节就是先计算在原树中以每个点为根其子树的哈希值，再算出以当前节点为根时整棵树的哈希值，哈希用质数表就行了，具体看代码。
# AC Code
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int maxn = 2 * 1e6 + 5; 
const int maxm = 2e6 + 5;
const int mod = 1e9 + 7;//这里使用mod 
struct nd{
	int to, nxt;
}e[maxn];
int head[maxn], tot = 0, n, siz[maxn], ppap[maxm], in[maxn] = {0}, father[maxn], f[maxn], g[maxn];
//f[u]为以1为根时u往下的哈希值 ，g[u]为以u为根时整棵树的哈希值 
set<int> s;//用来查找A与B是否相同（find） 
bool v[maxm] = {0};
void add(int u, int v)
{
	e[++tot].to = v;
	e[tot].nxt = head[u];
	head[u] = tot;
}//链式前向星 
void prime(int x)  
{
	int cnt = 0;
	for(long long i = 2;i <= x; i++)
	{
		if(!v[i]) ppap[++cnt] = i;
		for(long long j = 1; j <= cnt && i * ppap[j] <= x; j++)
		{
			v[i * ppap[j]] = 1;
			if(!(i % ppap[j]))break;
		}
	}
}//质数 
void dfs1(int u, int fa)
{
	f[u] = siz[u] = 1;//初值为1 
	for (int i = head[u]; i; i = e[i].nxt)
	{
		int v = e[i].to;
		if (v == fa) continue;
		dfs1(v, u);
		siz[u] += siz[v]; 
		f[u] = (f[u] + f[v] * ppap[siz[v]] % mod) % mod;//哈希 
	}
}
void dfs2(int u, int fa, int ff)
{
	//ff为以u为根时的右子树的大小，左子树的哈希值为f[u] 
	g[u] = (f[u] + ff * (ppap[n - siz[u]]) % mod) %mod;
	for (int i = head[u]; i; i = e[i].nxt)
	{
		int v = e[i].to;
		if (v == fa) continue;
		//右子树的哈希值为整棵树减去左子树的哈希值 
		dfs2(v, u, (g[u] - f[v] * ppap[siz[v]] % mod + mod) % mod);
	}
}
main()
{
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	prime(2e6);//预处理 
	cin >> n;
	int a, b;
	for (int i = 1; i < n; i++)
	{
		cin >> a >> b;
		add(a, b), add(b, a);
	}
	dfs1(1, 0);
	dfs2(1, 0, 0);//对A树跑树哈希 
	for (int i = 1; i <= n; i++) s.insert(g[i]);//丢进set里 
	//init---------------
	memset(head, 0, sizeof(head));
	tot = 0;
	memset(siz, 0, sizeof(siz));
	memset(g, 0, sizeof(g));
	memset(f, 0, sizeof(f));
	for (int i = 1; i <= n; i++) e[i].to = 0;
	//init---------------
	n++;//后面的树多个点，一定要加！（惨痛的教训） 
	for (int i = 1; i < n; i++)
	{
		cin >> a >> b;
		add(a, b), add(b, a);
		in[a]++, in[b]++;//入度 
		father[a] = b, father[b] = a;//父亲 
	} 
	dfs1(1, 0);
	dfs2(1, 0, 0);//对B树跑树哈希 
	for (int i = 1; i <= n; i++)
	{
		if (in[i] > 1) continue;//判叶节点 
		int x = (g[father[i]] - 2 + mod) % mod;//从B树中去掉其中一个叶节点 
		if (s.find(x) != s.end())//查找 
		{
			cout << i;
			return 0;
		}
	}
}
```
希望本题解能给大家带来帮助！
