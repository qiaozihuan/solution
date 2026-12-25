## 题目大意
给你 $n$ 个字符串，然后让你在每个字符串后增加字符，使得任意字符串的前缀不与其他字符串相同，每增加一个字符代价为 $1$。

问最小的代价是多少。

## 分析

其实这道题目并没有想象中的那么难。

第一眼看到题目，根据感觉，先建一棵字典树。

然后，我们手玩一下样例，就会发现，这是很明显的贪心。因为想要让其前缀不同，就要保证从根到叶子结点的路径上只有一个结尾的标记，假设在这个路径上有多余的叶子结点，它的必会选择往下延伸成一个叶子结点。

有以下几种情况：
1. 当前多余的结尾标记处为叶子结点，则它需要左右分叉以保证不同，其贡献为二。
2. 当前多余的结尾标记处只有一个儿子，则可以向没有儿子处延伸，其贡献为一。
3. 当前多余的结尾标记处有两个儿子，则其贡献为左右儿子处的最小贡献加一。

发现如上贪心，发现可以进行转移，转移显而易见，直接按贪心来即可。从叶子结点往根处理，每遇到一个标记就处理一次，同时延伸字典树。

最后的时间复杂度为 $O(nV)$，其中 $v$ 为字符串长度。

## Code
```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 2e6 + 100;
const int M = 1e6 + 100;

int n, f[N], ans;
char s[M];

//f[i]表示Trie上节点i处如果要延伸的最小代价

struct Trie
{
	int tr[N][2], end[N], len;
	
	void insert(int l)
	{
		int op = 0;
		for(int i = 1; i <= l; ++i)
		{
			int c = s[i] - '0';
			if(!tr[op][c])
				tr[op][c] = ++len;
			op = tr[op][c];
		}
		++end[op];
		return ;
	}

	void get(int x)
	{
		if(!tr[x][0] and !tr[x][1])
			f[x] = 2;
		else if((!tr[x][0] and tr[x][1]) or (!tr[x][1] and tr[x][0]))
			f[x] = 1;
		else
			f[x] = min(f[tr[x][0]], f[tr[x][1]]) + 1;
		return ;
	}

	void update(int x)
	{
		if(!tr[x][0] and !tr[x][1])
		{
			tr[x][0] = ++len;
			tr[x][1] = ++len;
			f[tr[x][0]] = f[tr[x][1]] = 2;
		}
		else if(!tr[x][0])
		{
			tr[x][0] = ++len;
			f[tr[x][0]] = 2;
		}
		else if(!tr[x][1])
		{
			tr[x][1] = ++len;
			f[tr[x][1]] = 2;
		}
		else
		{
			if(f[tr[x][0]] > f[tr[x][1]])
				update(tr[x][1]);
			else 
				update(tr[x][0]);
		}
		get(x);
//每次更新一次f[x]
		return ;
	}

	void dfs(int x)
	{
		if(tr[x][0])
			dfs(tr[x][0]);
		if(tr[x][1])
			dfs(tr[x][1]);
		if(end[x] and !tr[x][0] and !tr[x][1])
		{
//对原来的叶子结点特殊处理，不然会统计上其贡献
			f[x] = 2;
			--end[x];
		}
		else
			get(x);
		while(end[x])
		{
			ans += f[x];
			update(x);
			--end[x];
		}
		return ;
	}
}t;

int main()
{
	
	scanf("%d", &n);

	char ch = getchar();

	for(int i = 1; i <= n; ++i)
	{
		int l = 0;
		while(ch < '0' or ch > '1') ch = getchar();
		while(ch == '0' or ch == '1')
		{
			s[++l] = ch;
			ch = getchar();
		}
		t.insert(l);
	}
	t.dfs(0);
	printf("%d", ans);
	return 0;
}
```
谢谢观看
