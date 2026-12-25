首先将问题上图：至多 $3$ 个点，有 $n$ 条有向边，A、B 轮流走一条边，其中 A 在最开始可以任选一条边，其后的操作只能选以当前位置为起点的边。

若只判断 A 是否必胜，则可以删去所有二元环，删去偶数个同一个点的自环。

::::info[证明]
考虑删去后的图。若删去后 A 有必胜策略，那原图上 B 肯定会在某次操作中尝试选择删去的边。若为自环，则 A 可以选择成对的另一个自环来消除该次操作的影响。二元环同理。
::::

在这个化简过的图上，每个点至多一个自环，且不存在二元环，可能存在三元环。这种图种类数是 $O(n^3)$ 的，但是因为有自环去干扰策略，所以有的时候搜到必胜策略就能剪掉后面的尝试了，直接暴搜每种局面是否必胜即可。还要加上记忆化。

时间复杂度比较神秘，反正不超过 $O(n^3)$。

::::success[代码]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
int n, all, vis[26], gg[26][26], ID[26];
char s[20];
vector<int> p;
struct node {// 存剩余可走的边
	int c[3][3];
	friend bool operator < (const node &a, const node &b)
	{
		for(int i = 0; i < 3; i++) for(int j = 0; j < 3; j++)
			if(a.c[i][j] != b.c[i][j]) return a.c[i][j] < b.c[i][j];
		return 0;
	}
};
node init()
{
	node G;
	for(int i : p) for(int j : p)
	{
		int a = ID[i], b = ID[j];
		if(a == b) G.c[a][a] = gg[i][i] & 1;
		else G.c[a][b] = gg[i][j] - min(gg[i][j], gg[j][i]);
	}
	return G;
}
map<node, bool> mem[3];// 记忆化
bool dfs(int now, node G)
{
	if(mem[now].count(G)) return mem[now][G];
	bool &ret = mem[now][G];
	for(int i = 0; i < all; i++) if(G.c[now][i])
	{
		--G.c[now][i];
		ret |= !dfs(i, G);
		++G.c[now][i];
		if(ret) return ret;
	}
	return ret;
}
int solve()
{
	for(int i = 0; i < 26; i++) if(vis[i])
		p.push_back(i), ID[i] = p.size() - 1;
	all = p.size();
	int ans = 0;
	for(int i : p) for(int j : p) if(gg[i][j])// 尝试第一步
	{
		--gg[i][j];
		auto t = init();
		++gg[i][j];
		if(!dfs(ID[j], t)) ans += gg[i][j];
	}
	return ans;
}
int main()
{
	scanf("%d", &n);
	for(int i = 1; i <= n; i++)
	{
		scanf("%s", s + 1);
		int a = s[1] - 'a', b = s[strlen(s + 1)] - 'a';
		++gg[a][b], vis[a] = vis[b] = 1;
	}
	printf("%d\n", solve());
	return 0;
}
```
::::
