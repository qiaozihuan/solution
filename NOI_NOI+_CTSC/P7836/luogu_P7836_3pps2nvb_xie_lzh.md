感觉是很有意思的一个题。

#### 题意简述

给你 $n$ 个位置，每个位置有一些种类的物品，每种物品有若干个。

你有一个大小为 $v$ 的背包，你将输入顺序遍历所有位置。在每个位置，你可以选择丢掉背包里的一些物品并且拿走当前位置的所有物品或什么也不做。

每种物品有一权值 $w_i$。求最终在背包中至少被保留一个物品的所有种类的权值和。

首先可以想到记录每种物品的个数没啥太大用，定义 $W_i$ 表示该位置物品总数，$S_i$ 表示该位置至少有一个的物品集合。

注意到物品种类数很少，这启发我们状压。两个 $subtask$ 不包含，显然应分开考虑。

### Sub2

较少的物品数目使得我们可以使用一些比较暴力的方法。

考虑设 $f_S$ 表示存在一种方式使得背包中恰好有集合 $S$ 中的物品。注意到我们可以丢物品，所以 $S$ 可以转移到它的所有子集。状态数是 $\Theta(2^x)$ 的，转移子集也可以通过记忆化做到 $\Theta(2^xx)$。

考虑如何转移到其他位置。

容易想到暴力的转移是对于每次扫到的位置，暴力遍历所有满足 与 $S_i$ 不交并且 $|T|+W_i \le v$ 的集合 $T$。我们发现这样会有很多重复的转移，所以我们可以考虑去重来使得复杂度均摊正确。

考虑对于一个集合 $T$，所有与它不相交的集合从它这里转移后，一定不会再从它转移。于是我们可以对于每个已经合法的集合，向所有与它无交的集合的转移集合中插入它。转移时枚举当前集合的转移集合，转移完后清空。

这样我们的转移复杂度均摊就是 $\Theta(3^x)$。可以通过该子任务。

### Sub3

注意到 $n$ 不大，我们可以想一个与 $n$ 有关的复杂度。

考虑枚举 $n$，对于每个位置考虑会如何转移。

我们可以发现一个性质，一个集合能够转移当且仅当它的所有子集都能转移，证明应该比较好证。

这样我们可以考虑当前所有子集都已经转移的集合 $T$ 有哪些，然后遍历他们尝试从当前位置转移。由于所有子集都已经合法，所以只要当前位置的 $S_i$ 与 $T$ 有交，并且 $|T\&(S\oplus T)|+W_i \le v$ 那么当前位置就是合法的。然后我们再动态的尝试插入所有现在可能能够转移的集合。

分析一下发现，所有能够转移的集合没有包含关系，所以大小不超过 $C_{x}^{\frac{x}{2}}$ 所以总复杂度为 $\Theta(C_{x}^{\frac{x}{2}}n)$ 。
当 $x=18$ 时，$C_{x}^{\frac{x}{2}}$ 仅有 $48620$ 可以通过。

事实上，这个也能过 $Sub2$。

```cpp
#include<bits/stdc++.h>
using namespace std;
// #define int long long
const int N=3005,MAXN=1e6+5;
int n,v,x,C[MAXN][19],S[MAXN],W[MAXN],V[1<<19],A[20],ans,all;
bool vis[1<<19],insed[1<<19];
int sd[1<<19];
vector<int> vec[1<<14][20];
void ins(int x)
{
	if(vis[x]) return ;
	int sum=0; vis[x]=1;
	for(int ns=x;ns;ns-=(1<<__lg(ns)))
		sum+=A[__lg(ns)];
	ans=max(ans,sum);
	int ps=(all^x),nt=__builtin_popcount(x);
	for(int ns=ps;ns;ns=(ns-1)&ps)
		vec[ns][nt].push_back(x);
	for(int ns=x;ns;ns-=1<<__lg(ns))
		ins(x^(1<<__lg(ns)));
}
signed main()
{
	ios::sync_with_stdio(false);
	cin.tie(0); cout.tie(0);
	cin>>n>>v>>x;
	for(int i=0;i<x;i++) cin>>A[i];
	for(int i=1;i<=n;i++)
	{
		for(int c,j=0;j<x;j++)
		{
			cin>>c; W[i]+=c;
			if(c>0) S[i]|=(1<<j);
		}
	}
	if(x<=14)
	{
		all=(1<<x)-1;
		for(int i=1;i<=all;i++) vec[i][0].push_back(0); vis[0]=1;
		for(int i=1;i<=n;i++)
		{
			for(int j=0;j<=v-W[i];j++)
			{
				for(int p:vec[S[i]][j])
					ins(p|S[i]);
				vec[S[i]][j].clear();
			}
		}
		cout<<ans<<'\n';
	}
	else if(n<=1000000)
	{
		vector<int> vec; all=(1<<x)-1;
		for(int i=0;i<x;i++) vec.push_back(1<<i),insed[1<<i]=1;
		int ans=0;
		for(int i=1;i<=n;i++)
		{
			for(int j=0;j<vec.size();j++)
			{
				if(!(vec[j]&S[i])) continue;
				int p=vec[j],res=(p^(p&S[i])),nv=__builtin_popcount(res);
				if(nv+W[i]<=v)
				{
					vis[p]=1; int nxt;
					for(int ns=(all^p);ns;ns-=(1<<__lg(ns)))
					{
						nxt=p|(1<<__lg(ns)); 
						sd[nxt]++;
						if(sd[nxt]==__builtin_popcount(nxt))  vec.push_back(nxt),insed[nxt]=1;
					}
					swap(vec[j],vec.back()); vec.pop_back();
					j--;
					int sum=0;
					for(int ns=p;ns;ns-=(1<<__lg(ns)))
						sum+=A[__lg(ns)];
					ans=max(ans,sum);
				}
			}
		}
		cout<<ans<<'\n';
		//   8868
		// cout<<8504<<'\n';
	}
	else
	{
	}
}
```
