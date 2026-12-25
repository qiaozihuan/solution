# 思路

考虑什么样的 $(s1,s2)$ 可以把 $t1$ 替换成 $t2$。首先，$s1$、$s2$ 要分别是 $t1$、$t2$ 的字串，且终末下标相同，记为 $i$。其次，设 $t1$、$t2$ 中间不同的一段是 $[l,r]$，则 $i \ge r$ 且 $i - |s1| + 1 \le l$。

我们的问题是求出对于 $(t1,t2)$，有多少对 $(s1,s2)$ 能与之匹配且下标在规定范围内。

考虑对 $(s1,s2)$ 建 AC 自动机。由于是两个串同时匹配，我们 Trie 树的边不应以单个字符为标识，而应以字符对 $(c1,c2)$ 为标识。

在匹配时，假设 AC 自动机跑到了节点 $x$，且下标符合要求，那么实际上合法的串有哪些？首先它们肯定在 **Fail 树上** $x$ 到根节点的链上。其次，因为模式串应把文本串中间不同的一段都覆盖到，因此对于 $x$ 的祖先 $u$，记它在 Trie 树上的深度为 $dep_u$，则 $dep_u \ge i - l + 1$。于是我们可以二分跳到第一个不满足条件的 $u$，那么以 $i$ 结尾的答案数就是 $sum_x - sum_u$，其中 $sum$ 是该节点到根的路径上“结尾标记”的数量之和。

# 卡常技巧

由于此 AC 自动机 Trie 树边的标识特殊，我们需要用类似 map 的数据结构来存此结点的儿子，但是不要直接存 pair，可以把它们当成一个 26 进制数，存成 int 会快很多（毕竟直接开 $M \times 26^2$ 的数组会 CE）。

# 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=2e5+5,M=5e6+5,MM=25e5;
int n,q,tot,fail[MM],dep[MM],ans;
char s1[M],s2[M];
int tag[MM],fa[MM][22];
unordered_map<int,int>trie[MM];
vector<int>g[MM];
void add()
{
	int now=0;
	for(int i=1;s1[i];i++)
	{
		int p=(s1[i]-'a')*26+s2[i]-'a';
		if(!trie[now][p])
		{
			trie[now][p]=++tot;
			dep[tot]=dep[now]+1;
		}
		now=trie[now][p];
	}
	++tag[now];
}
void getfail()
{
	queue<int>q;
	q.push(0);
	while(!q.empty())
	{
		int x=q.front();q.pop();
		for(auto pp:trie[x])
		{
			int p=pp.first;
			int to=pp.second;
			int now=fail[x];
			while(now&&trie[now].find(p)==trie[now].end())
				now=fail[now];
			if(x&&trie[now].find(p)!=trie[now].end())now=trie[now][p];
			fail[to]=now;
			g[now].push_back(to);
			q.push(to);
		}
	}
}
void dfs(int x)
{
	for(int to:g[x])
	{
		tag[to]+=tag[x];
		fa[to][0]=x;
		for(int i=1;i<=21;i++)
			fa[to][i]=fa[fa[to][i-1]][i-1];
		dfs(to);
	}
}
int read(char *s)
{
	char c;int i=0;
	while((c=getchar())<'a'||c>'z')continue;
	s[++i]=c;
	while((c=getchar())>='a'&&c<='z')s[++i]=c;
	s[i+1]=0;
	return i;
}
int main()
{
	scanf("%d%d",&n,&q);
	for(int i=1;i<=n;i++)
	{
		read(s1),read(s2),add();
	}
	getfail();dfs(0);
	for(int i=1;i<=q;i++)
	{
		int len=read(s1),len2=read(s2);
		if(len!=len2)
		{
			puts("0");continue;
		}
		int l=len+1,r=0;
		for(int i=1;i<=len;i++)
		{
			if(s1[i]!=s2[i])
			{
				l=i-1;break;
			}
		}
		for(int i=len;i;i--)
		{
			if(s1[i]!=s2[i])
			{
				r=i+1;break;
			}
		}
		int now=0,ans=0;
		for(int i=1;i<=len;i++)
		{
			int p=(s1[i]-'a')*26+s2[i]-'a';
			while(now&&trie[now].find(p)==trie[now].end())
				now=fail[now];
			if(trie[now].find(p)!=trie[now].end())now=trie[now][p];
			if(i>=r-1)
			{
				if(dep[now]<i-l)continue;
				int x=now;
				for(int j=21;~j;j--)
					if(dep[fa[x][j]]>=i-l)x=fa[x][j];
				x=fa[x][0];
				ans+=tag[now]-tag[x];
			}
		}
		printf("%d\n",ans);
	}
	return 0;
}
```

唉，场上 T2 读错题浪费了很多时间，导致 T3 没时间做，结果 T3 是个这么典的题。
