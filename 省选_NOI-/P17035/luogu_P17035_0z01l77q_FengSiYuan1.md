#### 简化题意：

你需要给出一条简单路径 $P$ 集合将 $A$ 集合与 $B$ 集合分开（不存在一条边的两个端点分别属于 $A$ 和 $B$）。而 $P$ 集合与 $A$ 集合与 $B$ 集合将所有的点一分为三，同时需要保证 $\left | A \right | = \left | B \right |$。

#### 思路

注意到一个关键的性质：$B$ 集合与 $A$ 集合之间没有边。  
前情提要：初始时先将所有的顶点放入 $A$ 集合中，DFS 过程中将遍历到的点放入集合 $P$。就会发现一个很重要的地方，在 DFS 过程中，当任一点 $u$ 从栈中弹出时，一定与 $A$ 集合没有连边。当点 $u$ 退出 DFS 过程，与它相邻的点一定已经被遍历过了。那么我们从 $P$ 集合中抢一些顶点给 $B$，遍历过程中 $\left | A \right |$ 大小一直在减小，$\left | B \right |$ 大小一直在增加，故总有一个时间 $\left | A \right | = \left | B \right |$。

#### 那么这个地方又要如何证明呢？

- 对于 $x$ 的任意相邻节点 $y$，若 $y$ 尚未被访问且位于 $A$ 集合中，这显然是不可能的，DFS 会优先访问其他的节点。
- 所以 $y$ 要么在栈中属于 $P$ 集合，要么被 $B$ 集合抢走，所以 $x$ 一定不会与 $A$ 集合相邻。  
  时间复杂度 $O(c)$ 轻松通过。

#### code

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+10;
vector<int> e[N];
int c,t;
int opt[N],vis[N],an,bn,pn;
int st[N],topp;
void check()
{
	if(an==bn)
	{
		cout<<topp<<' '<<an<<endl;
		for(int i=1;i<=topp;i++)
		{
			cout<<st[i]<<' ';
		}
		cout<<endl;
		for(int i=1;i<=c;i++)
		{
			if(opt[i]==1)
			{
				cout<<i<<' ';
			}
		}
		cout<<endl;
		for(int i=1;i<=c;i++)
		{
			if(opt[i]==2)
			{
				cout<<i<<' ';
			}
		}
		cout<<endl;
	}
}
void lian(int u)
{
	an--;
	vis[u]=1;
	opt[u]=0;
	st[++topp]=u;
	check();
	for(int v:e[u])
	{
		if(!vis[v])
		{
			lian(v);
		}
	}
	
	bn++;
	opt[u]=2;
	topp--;
	check();
}
int main()
{
	cin>>c>>t;
	for(int i=1;i<=c;i++)
	{
		opt[i]=1;
	}
	an=c;
	for(int i=1;i<=t;i++)
	{
		int u,v;
		cin>>u>>v;
		e[u].push_back(v);
		e[v].push_back(u);
	}
	lian(c);
	return 0;
}
```
