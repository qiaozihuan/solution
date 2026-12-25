## 前言
作为一道串串题，我会认为这道题目的创新点是调和级数。（虽然估计也不少见了，可能是我见识短浅了吧）
# Solution

假设对于完整的 $S$（暂时不考虑前缀），某个子串 $A$ 是符合条件的答案，观察可得，由于 $A$ 在 $S$ 开头结尾都出现了一次，说明 $A$ 是 $S$ 的一个 border。

而不重叠地出现 $k$ 次的条件则是使用贪心的方案，每次寻找不重叠且满足条件中最靠前的一个。

考虑到符合条件的 $A$ 只能是 $S$ 的 $n$ 个前缀，设 $f_{i,j}$ 表示长为 $i$ 的前缀第 $j$ 次**不重叠**出现的最靠前位置，这个状态数是调和级数，居然是 $n\ln n$ 的。

第一层枚举前缀长度，也就是说我们只要控制寻找下一个满足条件的位置的速度尽量快，就可以较快预处理这个玩意了。

### 较快查找下一个

我不懂各位为什么都用 KMP……照理来说这种限制开头位置（而不是结尾）的问题更近似于 LCP 啊……

现在出现两个选择：Z 函数、后缀数组，但是由于我们不需要求任意两个后缀的 LCP，而是只需要查询某个后缀和开头的 LCP，故使用前者即可。

现在假设枚举的 $|A|=i$ 找到下一个满足条件的位置，也就是求 $z_x\ge i$ 的集合中关于某个数的后继，显然可以使用主席树，不过由于查询是有顺序的，从大到小枚举，一轮一轮加入 `set` 找后继，或者从小到大枚举，使用并查集模拟链表删除和找后继，前两者复杂度 $n\log^2n$，最后一个复杂度更优秀。

那么现在预处理的部分结束后，我们就可以 $O(1)$ 判断某串 $A$ 能否成为 $(i,k)$ 询问的答案了，但是这仍然不够。

### 树上倍增

因为对于某个前缀，只有所有 border 可能成为答案，所以建立出失配树，只需要检测失配树上该点的所有祖先。

但是我们又发现一旦某个串能作为答案了，它的所有 border 都是它的子串，也是合法答案，体现到失配树上就是从询问走到跟，前面一部分不符合条件，后面一部分全部符合条件，具有单调性。

显然可以使用树上倍增跳出分界点，然后分界点的深度就是答案。

细节有一点点多，不过代码意外地不长。

## AC Code
```cpp
#include<bits/stdc++.h>
#define N 208555
using namespace std;
int n,m,l,r,i,j,z[N],fail[N],q;
string s;
vector<int> p[N],zs[N],e[N];
set<int> ava;
int d[N],f[N][20];
void dfs(int u)
{
	for(int i=1;(1<<i)<=d[u];i++) f[u][i]=f[f[u][i-1]][i-1];
	for(auto v:e[u])
	{
		d[v]=d[u]+1;f[v][0]=u;
		dfs(v);
	}
}
int ask(int x,int k)
{
	int xx=x;
	if(k==1) return 1;
	for(i=19;i>=0;i--)
	{
		int v=f[x][i];
		if(v&&(p[v].size()<k||p[v][k-1]>=xx)) x=v; 
	}
	return d[x]-1;
}
signed main()
{
	cin>>n>>s>>q;
	for(i=1;i<s.length();i++)
	{
		if(i>r)
		{
			for(j=i;j<s.length()&&s[j]==s[j-i];j++);
			z[i]=j-i;
			if(z[i]) l=i,r=j-1;
		}
		else
		{
			if(z[i-l]+i<=r) z[i]=z[i-l];
			else
			{
				for(j=r;j<s.length()&&s[j]==s[j-i];j++);
				z[i]=j-i;
				l=i,r=j-1;
			}
		}
		zs[z[i]].push_back(i);
		int f=fail[i-1];
		while(s[i]!=s[f]&&f>0) f=fail[f-1];
		if(s[i]==s[f]) fail[i]=f+1;
		e[fail[i]].push_back(i+1);
	}
	e[0].push_back(1);
	for(i=n;i>=1;i--)
	{
		p[i].push_back(i-1);
		for(auto x:zs[i]) ava.insert(x);
		while(ava.upper_bound(*(--p[i].end()))!=ava.end()) p[i].push_back(*ava.upper_bound(*(--p[i].end()))+i-1);
	}
	dfs(0);
	while(q--)
	{
		cin>>l>>r;
		cout<<ask(l,r)<<endl;
	}
	return 0;
}
```
# The End.
