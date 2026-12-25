**简要题意：**

给一些 $01$ 字符串，要在每个字符串末尾添加字符，使得每个字符串都不是其他串的子串，求最少添加的字符数量。

**分析：**

对于多个字符串，考虑先放到Trie上做，那么原题意就是要求每个字符串的对应路径结尾都是一个叶子节点。于是考虑从下到上做，进行调整。

定义 $f_u$ 表示当前情况下，在点 $u$ 处插入一个字符串所需要添加的字符总数。

当 $u$ 为叶子节点时，根据之前的转化，这个叶子节点上已经有一个字符串了，那么现在要添加一个，我们将原来的字符串末尾添加$0$，当前这个字符串末尾添加$1$，将其分配到不同叶子中即可，于是 $f_u=2$。

当 $u$ 一端为空时，我们可以将这个字符串末尾添加空的那个字符，这样就满足了，于是 $f_u=1$。

当 $u$ 两端都非空时，可以选择在一端添加，我们选择代价更小的一端即可，于是 $f_u=\min\set{f_{lc},f_{rc}}+1$。

那么我们从下到上做，对于一个点 $u$，如果其上有字符串且未被分配到叶子节点，那么就将其向下递归插入，插入时按照上述方法更新 $f$，那么每次代价就是 $f_u$，累加就是总共需要添加的字符总数。

```cpp
#include <iostream>
#include <cstring>
#include <algorithm>

using namespace std;

typedef long long ll;
int n;

namespace Trie
{
	const int N=3000010;
	int son[N][2],idx=1;
	int ed[N];
	
	void Insert(string str)
	{
		int p=1;
		for (int i=0;i<str.length();i++)
		{
			int v=str[i]-'0';
			if (!son[p][v]) son[p][v]=++idx;
			p=son[p][v];
		}
		ed[p]++;
	}
	
	int f[N]; //点u处下放一个字符串需要增加的长度
	ll ans=0;
	
	void upd(int u)
	{
		int &lc=son[u][0],&rc=son[u][1];
		if (!lc && !rc) f[u]=2;
		else if (!lc || !rc) { f[u]=1; }
		else { f[u]=min(f[lc],f[rc])+1; }
	}
	
	void put(int &u) { u=++idx,f[u]=2; }
	
	void ins(int u)
	{
		int &lc=son[u][0],&rc=son[u][1];
		if (!lc && !rc)
		{
			put(lc),put(rc);
			upd(u);
			return;
		}
		if (lc && !rc) 
		{
			put(rc);
			upd(u);
			return;
		}
		if (!lc && rc)
		{
			put(lc);
			upd(u);
			return;
		}
		if (f[lc]<=f[rc]) ins(lc);
		else ins(rc);
		upd(u);
	}
	void work(int u)
	{
		int &lc=son[u][0],&rc=son[u][1];
		if (lc) work(lc);
		if (rc) work(rc);
		
		if (!lc && !rc && ed[u]) 
		{
			f[u]=2;
			ed[u]--;
		}
		else upd(u);
		
		while (ed[u]--) 
		{
			ans+=f[u];
			ins(u);
		}
	}
}

int main()
{
	cin >> n;
	for (int i=1;i<=n;i++)
	{
		string s;
		cin >> s;
		Trie::Insert(s);
	}
	Trie::work(1);
	cout << Trie::ans << "\n";
	
	return 0;
}
```
