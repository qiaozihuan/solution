非常好脑电波题，这使我的大脑旋转。

注意到题目本身是一个类背包形式，考虑直接 dp，设 $f_{i,j}$ 为只考虑第 $i$ 个子树内的 dfs 序，在消耗代价不超过 $j$ 的情况下最优的答案。

这个 dp 从各个意义上都很“大”，状态大而且存的信息大。

首先，我们发现，这个 dp 的在转移时需要比较左子树和右子树的 dfs 序字典序大小，而这两个子树内是不存在相同的字母的。这就说明只需要比较两个子树 dfs 序的第一位就能进行转移！因此我们每个状态压缩掉后面的信息，只保留第一位。

进一步发现这个 dp 答案维很小，而容量维很大，考虑交换两维。现在的状态就是 $f_{i,j}$ 表示 $i$ 子树内，排列第一位为 $j$ 时的最小花费（实际上这里改写为排列第一位不小于 $j$ 转移会更好写）。

由于一个子树内，第二维的取值只有 $\mathcal{O}(\text{size})$ 种，而题目中给出的树为完全二叉树，因此总的 dp 数组大小之和为 $\mathcal{O}(2^nn)$ 级别。

转移时，将两个子树的答案用归并排序的方法合并就可以做到 $\mathcal{O}(\text{size})$ 种，因此整个 dp 的总复杂度就是 $\mathcal{O}(2^nn)$ 的。

由于我们前面压缩了信息，现在我们得考虑如何输出方案。

考虑假设最优排列的第一位来自右子树，那么我们需要先将一笔钱暂时放在左子树上，这些钱用于将左子树的答案变的很劣，来起到强制钦定先走右子树的结果。从右子树走出来走到左子树时，再把这笔钱拿回来。

再考虑最优排列第一位来自左子树，这里我们除了存一笔钱在右子树上，还可以直接激活根节点。

不过这两点是有区别的，激活根节点这个钱就消失了，而放在右子树上的钱是可以在后续拿回来的。

我们设激活根节点的代价是 $x$，如果存右子树需要的钱是 $y$。

+ 如果 $x>y$，则显然直接将钱放在右子树上最优。
+ 如果 $x<y$，如果将钱放在右子树上会使后续更优，但可能导致走左子树的时候钱不够了导致答案变劣。此时我们可以假装先激活根节点走左子树，然后算出走完左子树后还剩多少，我们可以根据这个剩的钱来判断如果一开始将钱放在右子树上左子树能不能取到最优答案，如果能，我们就撤销激活根节点，转为将钱放在右子树上。否则激活根节点。

输出方案显然也只用最多 $\mathcal{O}(2^nn)$。

总时空复杂度均为 $\mathcal{O}(2^nn)$。

下为考场代码，其实挺好写，但是由于码风原因较于冗长。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int inf=2e12;
int t,n,m,a[200005],p[200005];
vector<pair<int,int> > f[200005];
void dfs(int x)
{
	f[x].clear();
	if(x>=(1<<n))
	{
		f[x].emplace_back(p[x-(1<<n)],0);
		return ;
	}
	int lc=x<<1,rc=x<<1|1;
	dfs(x<<1);
	dfs(x<<1|1);
	int i=0,j=0;
	while(i<f[lc].size()&&j<f[rc].size())
	{
		if(f[lc][i].first<f[rc][j].first)
		{
			f[x].emplace_back(f[lc][i].first,f[lc][i].second+min(a[x],f[rc][j].second));
			i++;
		}
		else
		{
			f[x].emplace_back(f[rc][j].first,f[rc][j].second+f[lc][i].second);
			j++;
		}
	}
	while(i<f[lc].size()) f[x].emplace_back(f[lc][i].first,f[lc][i].second+a[x]),i++;
	while(j<f[rc].size()) f[x].emplace_back(f[rc][j].first,inf),j++;
	for(int i=(int)f[x].size()-2;i>=0;i--)
	{
		f[x][i].second=min(f[x][i].second,f[x][i+1].second);
	}
}
int ddfs(int x,int y)
{
	// cerr<<x<<" "<<y<<"\n";
	if(x>=(1<<n))
	{
		cout<<p[x-(1<<n)]<<" ";
		return y;
	}
	int lc=x<<1,rc=x<<1|1;
	assert(f[x][0].second==0);
	for(int i=(int)f[x].size()-1;i>=0;i--)
	{
		if(f[x][i].second<=y)
		{
			// cerr<<"???"<<f[x][i].first<<" "<<f[x][i].second<<"\n";
			int fl=0,fr=0;
			while(fl<f[lc].size()&&f[lc][fl].first<f[x][i].first) fl++;
			while(fr<f[rc].size()&&f[rc][fr].first<f[x][i].first) fr++;
			// cerr<<"000\n";
			if(fl<f[lc].size()&&f[lc][fl].first==f[x][i].first)
			{
				// cerr<<"111\n";
				int z=a[x];
				if(fr!=f[rc].size())
				{
					if(f[rc][fr].second<z)
					{
						int rst=ddfs(lc,y-f[rc][fr].second);
						return ddfs(rc,f[rc][fr].second+rst);
					}
					else
					{
						int rst=ddfs(lc,y-z);
						if(rst>=f[rc][fr].second-z) return ddfs(rc,rst+z);
						else return ddfs(rc,rst);
					}
				}
				else
				{
					int rst=ddfs(lc,y-z);
					return ddfs(rc,rst);
				}
			}
			else
			{
				assert(fl!=f[lc].size());
				assert(fr!=f[rc].size());
				assert(f[rc][fr].first==f[x][i].first);
				// cerr<<"222"<<" "<<f[rc][fr].first<<"\n";
				int z=f[lc][fl].second;
				int rst=ddfs(rc,y-z);
				return ddfs(lc,rst+z);
			}
		}
	}
}
signed main()
{
	freopen("maze.in","r",stdin);
	freopen("maze.out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>t;
	while(t--)
	{
		cin>>n>>m;
		for(int i=1;i<(1<<n);i++)
		{
			cin>>a[i];
		}
		for(int i=0;i<(1<<n);i++)
		{
			cin>>p[i];
		}
		dfs(1);
		ddfs(1,m);
		cout<<"\n";
	}
}
```
