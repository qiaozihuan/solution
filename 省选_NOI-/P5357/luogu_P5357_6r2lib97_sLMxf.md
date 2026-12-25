### 0. 前置
你需要保证你学过 Trie，并保证了解 kmp 的思想。不需要深入。

这是 Trie 的代码：
:::success[Trie]
```cpp
struct Trie{
	int trie[MAXN][27];
	int ans[MAXN*27],id[MAXN*27],Id[MAXN*27],tot=0;
	void insert(string s,int x)
	{
		int u=0;
		int len=s.size();
		int res=0;
		for(int i=0;i<len;i++)
		{
			int z=s[i]-'a'+1;
			if(trie[u][z]==0)
				tot++,trie[u][z]=tot,Id[tot]=0;
			u=trie[u][z];
		}
		id[x]=u;
		if(!Id[u]) Id[u]=x;
	}
};
```
:::
### 1. 建立 $fail$ 指针
我们先将所有的模式串存到 trie 里。

AC 自动机有一个类似于 $nxt$ 的数组——$fail$。

$fail$ 的定义是：如果当前无法匹配，我们应该往哪里跳。比如这张图：

![](https://cdn.luogu.com.cn/upload/image_hosting/h91s69io.png)

我们遍历 `cab`，肯定会先往左边走，但 `ca` 之后没有了，我们需要考虑如何再次跳转。这个时候往 $fail$ 跳就可以了。

接下来给出 $fail$ 的定义：
- 如果 $i\to j$ 有一条 $fail$ 边，那么 $root\to j$ 的路径组成的字符串是 $root\to i$ 的路径组成的字符串的后缀。

考虑 $fail$ 的性质：
- 如果存在 $i\to j$ 的 $fail$ 边，那么 $son_{i,x}\to son_{j,x}$ 也是一条 $fail$ 边。

这个比较类似 kmp：如果 $s_i$ 和 $s_j$ 相等，那么 $nxt_i$ 可以转移到 $nxt_j$。到了这里就是因为 $i\to j$ 有 $fail$，然后我们都是往 $x$ 这个字符跳的，必然可以直接转移。

这里给出 $fail$ 建立的代码。
```cpp
void build()
{
  queue<int>q;
  for(int i=1;i<=26;i++)
    if(a.trie[0][i]) q.push(a.trie[0][i]);
  while(!q.empty())
  {
    int u=q.front();q.pop();
    for(int i=1;i<=26;i++)
      if(a.trie[u][i])
      {
        fail[a.trie[u][i]]=a.trie[fail[u]][i];
        du[a.trie[fail[u]][i]]++; // 统计入度,待会再说
        q.push(a.trie[u][i]);
      }
    else
      a.trie[u][i]=a.trie[fail[u]][i];
  }
}
```
我们其实可以直接将边连向 $fail$（如果它没有孩子的话），这样可以简化。很显然这样本质是没有问题，甚至可以简化代码。
### 2. 查询文本串 $S$
首先我们枚举 $S$ 的每一位。然后将这一位上所有的 $fail$ 都跳一遍，因为这些都是 $S$ 可以匹配的。代码如下：
```cpp
void query(string s)
{
  int u=0;
  for(int i=0;i<s.size();i++)
  {
    u=a.trie[u][s[i]-'a'+1];
    for(int j=u;j;j=fail[j])
    {
      if(a.Id[j]) a.e[j]++;
    }
  }
}
```
### 3. 拓扑优化
如果直接交这份代码，会获得 $76\text{pts}$ 的好成绩。必须优化。

不难发现，`build` 的代码已经很优秀了，不可能再优化了。但是 `query` 代码每次需要将 $fail$ 全部跳一遍，考虑优化。

如果我们优化的话，那么就不可能去跳 $fail$，只能在当前节点标记一下：

```cpp
void query(string s)
{
  int u=0;
  for(int i=0;i<s.size();i++)
  {
    u=a.trie[u][s[i]-'a'+1];
    A[u]++;
  }
}
```

根据我们刚刚的得到的性质，一个节点的答案会传给它的 `fail` 们，所以我们进行一次 topo，将这个加一下就可以了。
```cpp
void topo()
{
  queue<int>q;
  int S=a.tot;
  for(int i=0;i<=S;i++)
    if(!du[i]) q.push(i);
  while(!q.empty())
  {
    int u=q.front();q.pop();
    ans[a.Id[u]]=A[u];
    int v=fail[u];
    A[v]+=A[u];
    if(!--du[v]) q.push(v);
  }
}
```

你也可以知道 `build` 的那个神秘一行是什么了。
### 4. 完整代码与时间复杂度
:::success[AC code]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int MAXN=200005;
int n;
struct Trie{
	int trie[MAXN][27];
	int ans[MAXN*27],id[MAXN*27],Id[MAXN*27],tot=0;
	void insert(string s,int x)
	{
		int u=0;
		int len=s.size();
		int res=0;
		for(int i=0;i<len;i++)
		{
			int z=s[i]-'a'+1;
			if(trie[u][z]==0)
				tot++,trie[u][z]=tot,Id[tot]=0;
			u=trie[u][z];
		}
		id[x]=u;
		if(!Id[u]) Id[u]=x;
	}
};
struct AC{
	Trie a;
	int fail[MAXN*27],du[MAXN*27],ans[MAXN],A[MAXN*27];
	void build()
	{
		queue<int>q;
		for(int i=1;i<=26;i++)
			if(a.trie[0][i]) q.push(a.trie[0][i]);
		while(!q.empty())
		{
			int u=q.front();q.pop();
			for(int i=1;i<=26;i++)
				if(a.trie[u][i])
				{
					fail[a.trie[u][i]]=a.trie[fail[u]][i];
					du[a.trie[fail[u]][i]]++;
					q.push(a.trie[u][i]);
				}
			else
				a.trie[u][i]=a.trie[fail[u]][i];
		}
	}
	void query(string s)
	{
		int u=0;
		for(int i=0;i<s.size();i++)
		{
			u=a.trie[u][s[i]-'a'+1];
			A[u]++;
		}
	}
	void topo()
	{
		queue<int>q;
		int S=a.tot;
		for(int i=0;i<=S;i++)
			if(!du[i]) q.push(i);
		while(!q.empty())
		{
			int u=q.front();q.pop();
			ans[a.Id[u]]=A[u];
			int v=fail[u];
			A[v]+=A[u];
			if(!--du[v]) q.push(v);
		}
	}
}tree;
int miao[MAXN],tot=0;
string s[MAXN];
int solve()
{
	for(int i=1;i<=n;i++)
		cin>>s[i],tree.a.insert(s[i],i);
	tree.build();
	string S;
	cin>>S;
	tree.query(S);
	tree.topo();
	for(int i=1;i<=n;i++) cout<<tree.A[tree.a.id[i]]<<endl;
	return 0;
}
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
	cin>>n;
	solve();
}
```
:::
时间复杂度 $O(|\Sigma|n)$。
