## Analysis

这种双方互相最大化最小化的题，不难想到先二分。设当前二分值为 $x$，把小于等于 $x$ 的叶子都写上 $-1$，大于的都写上 $1$。规定若最终游戏结束时剩的是 $1$ 则先手胜，否则后手胜。则答案为最小的 $x$ 使得先手能获胜。

考虑双方会用什么策略。以先手为例，对于一个点，如果它的某个儿子里面 $-1$ 比 $1$ 多，如果最后只剩这个儿子了，先手来不及移完所有 $-1$。因此先手肯定会先删掉这样的一个儿子的子树。同理后手会优先删除 $1$ 比 $-1$ 多的那些。那么还会剩下 $-1$ 和 $1$ 一样多的，此时进入该儿子玩的时候谁是先手谁就赢了。

但是有一个问题，先手还是有可能通过删除某个儿子的后代使得该儿子变成 $1$ 多于 $-1$。不过上述的半假做法已经提示我们，答案和 $1$ 与 $-1$ 的关系有关。于是我们令考虑一种特殊的子树和：令 $d_u=\sum_{v\in \operatorname{subtree}_u}\operatorname{sgn}(d_v)$，其中 $\operatorname{sgn}(x)$ 表示 $x$ 的符号，即 $x$ 为正数，$0$，负数时 $\operatorname{sgn}(x)$ 分别为 $1,0,-1$。这样，先手的策略就变成先删掉 $d_v<0$ 的那些，因为 $d_v<0$ 的所有儿子对于先手是没有区别的，而删别的显然不优。所以决定一个节点 $u$ 是否能获胜的就是 $d_v>0$ 的儿子和 $d_v<0$ 的儿子哪个多，也即 $\operatorname{sgn} (d_u)$。于是我们归纳证明出了当 $d_u>0$ 时先手胜，$d_u<0$ 时先手负，$d_u=0$ 时该轮次的“先手”胜。

然后我们直接单次 $O(n)$ 地计算 $d$，最后如果 $d_1\ge 0$ 就是先手胜（因为先手是 $u=1$ 时的“先手”）。加上二分，总复杂度 $O(n\log n)$。

## AC Code
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=5e5+10;
vector<int> G[N];
int s[N],d[N],n;
void dfs(int u)
{
	for(auto v:G[u])
	{
		dfs(v);
		s[u]+=s[v];
	}
	s[u]=(s[u]>0)-(s[u]<0);
}
int check(int mid)
{
	for(int i=1;i<=n;i++)
	{
		if(d[i]) s[i]=0;
		else s[i]=(i<=mid)-(i>mid);
	}
	dfs(1);
	return s[1]>=0;
}
int main()
{
	cin>>n;
	for(int i=2;i<=n;i++)
	{
		int f;
		cin>>f;
		G[f].push_back(i);
		d[f]=1;
	}
	int l=1,r=n,mid,res;
	while(l<=r)
	{
		mid=l+r>>1;
		if(check(mid)) res=mid,r=mid-1;
		else l=mid+1;
	}
	cout<<res;
}
