### 题目大意

$N$ 个串，多次询问，求前缀和后缀为 $P,Q$ 的字符串数量。

### 题目分析

多个串前后缀匹配，于是想到可以用字典树维护，想到对于前缀满足条件的串在字典树中一定是一颗子树，即一定是 dfs 序中连续的一段，所以可以考虑把询问离线下来，对于每个后缀，将其在前缀 dfs 序上做区间修改，然后按照深度优先搜索的顺序遍历，则对于一个询问，遍历子树后前缀子树中标记个数和遍历前的差即为这个询问的答案。

然后实现就是字典树和树状数组（也可以用线段树）即可，时间复杂度是 $\mathcal O(M \log N)$。

### code

```cpp
#include <iostream>
#include <cstdio>
#include <vector>
#define lowbit(x) (x&-x)

using namespace std;

const int N = 4e6 + 5;
int n, q, ch[3][N][30], len[3], beg[N], lst[N], dfsid, a[N], out[N], t[N];
struct node{
	int id, ls, rs;
};
string s;
vector <int> ed[3][N];
vector <node> ans[N];

void update(int x){while(x <= n){t[x]++, x += lowbit(x);}}
int query(int x)
{
	int res = 0;
	while(x > 0)
	{
		res += t[x];
		x -= lowbit(x);
	}
	return res;
}

void dfs(int x)
{
	beg[x] = dfsid;
	for(int i = 0;i < ed[1][x].size();i++)	a[ed[1][x][i]] = ++dfsid;
	for(int i = 0;i < 26;i++)
		if(ch[1][x][i])	dfs(ch[1][x][i]);
	lst[x] = dfsid;
}

void add(string s, int id, int xth)
{
	int now = 0;
	for(int i = 1;i < s.size();i++)
	{
		if(!ch[xth][now][s[i]-'A'])	ch[xth][now][s[i]-'A'] = ++len[xth];
		now = ch[xth][now][s[i]-'A'];
	}
	ed[xth][now].push_back(id);
}
int get(string s, int xth)
{
	int now = 0;
	for(int i = 1;i < s.size();i++)
	{
		if(!ch[xth][now][s[i]-'A'])	return -1;
		now = ch[xth][now][s[i]-'A'];
	}
	return now;
}

void solve(int x)
{
	for(int i = 0;i < ans[x].size();i++)
		out[ans[x][i].id] -= query(ans[x][i].rs) - query(ans[x][i].ls);
	for(int i = 0;i < ed[2][x].size();i++)	update(a[ed[2][x][i]]);
	for(int i = 0;i < 26;i++)
		if(ch[2][x][i])	solve(ch[2][x][i]); 
	for(int i = 0;i < ans[x].size();i++)	//算delta 
		out[ans[x][i].id] += query(ans[x][i].rs) - query(ans[x][i].ls);
}

int main()
{
	scanf("%d %d", &n, &q);
	for(int i = 1;i <= n;i++)
	{
		cin >> s;s = "#" + s;
		add(s, i, 1);
		for(int j = 1;j + j < s.size();j++)	swap(s[j], s[s.size()-j]);
		add(s, i, 2);
	}
	dfs(0);
	for(int i = 1;i <= q;i++)
	{
		cin >> s;s = "#" + s;
		int val = get(s, 1);
        cin >> s;s = "#" + s;
		for(int j = 1;j + j < s.size();j++)	swap(s[j], s[s.size()-j]);
		if(val != -1 && get(s, 2) != -1)
			ans[get(s, 2)].push_back((node){i, beg[val], lst[val]});
	}
	solve(0);
	for(int i = 1;i <= q;i++)
		printf("%d\n", out[i]);
	return 0;
}
```
