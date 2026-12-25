萌新的第一篇题解 qwq。

我们可以发现区间越大越容易满足条件。如果我们枚举左端点的话，它对应的最小右端点一定是一直向右跑的。所以，我们只要支持在区间的末尾插入一个数，在开头删去一个数，判断区间是否符合条件就可以啦。

那么怎么判断呢？可以发现每个要求是限制一个子树中的某一个深度的点必须被选中一个。那我们可以对于每个条件记录满足它的点的数量，修改时枚举所有可能的条件并更新就行了。不过这样是过不去的。但是我们可以发现如果对于某一个点有两个限制，那么它们必定有祖先后代关系。并且如果这两个限制中较深的那个被满足了，另一个也必定被满足。那么另一个限制是没用的。所以我们把限制按照深度分类，再去除无用的限制，之后每个点上的限制就只有一个，就可以做出这道题啦。

再说一下具体的实现方式。先搜索一遍得到每个点的 dfs 序和它的子树中的 dfs 序的最大值，并且把点按深度分类，深度相同的点按 dfs 序排序。那么这个点的子树在 dfs 序上是一段区间。我们记录一个数组 $last_i$ 表示最后遍历到的深度为 $i$ 的限制。在进行第二次搜索的时候，在开始搜索某个点时，先把这个点上的所有限制存进 $last$ 中，再遍历这个点的所有儿子，最后再枚举这个点上的所有限制，如果某个限制还是最后遍历的那个，那么说明这个点的子树中不存在一个深度与它相同的限制。二分找到对应深度中最左边和最右边的在这个点子树中的节点，标记它们受这个限制影响。由于每个点上只会有一个限制，所以这样做时间复杂度是 $O(n\log n)$ 的。再然后像上面说的那样尺取就可以啦。

完结撒花 awa。
```cpp
#include <bits/stdc++.h>
using namespace std;
vector<int> e[200005], xz[200005], dian[200005];
int dep[200005], dfn[200005], pos[200005], maxx[200005], tot=0;
int k[200005], last[2000005], col[200005], cnt[200005];
void dfs(int p)
{
	dfn[p]=++tot;
	pos[tot]=p;
	dian[dep[p]].push_back(dfn[p]);
	for(auto it:e[p])
	{
		dep[it]=dep[p]+1;
		dfs(it);
	}
	maxx[p]=tot;
}
void dfs2(int p)
{
	for(auto it:xz[p])
		last[k[it]]=it;
	for(auto it:e[p])
		dfs2(it);
	for(auto it:xz[p])
	{
		if(last[k[it]]!=it)
			continue;
		++tot;
		int lp=lower_bound(dian[k[it]].begin(), dian[k[it]].end(), dfn[p]) - dian[k[it]].begin();
		int rp=upper_bound(dian[k[it]].begin(), dian[k[it]].end(), maxx[p]) - dian[k[it]].begin() - 1;
		for(int i=lp; i<=rp; i++)
			col[pos[dian[k[it]][i]]]=tot;
	}
}
int main()
{
	int n;
	scanf("%d", &n);
	for(int i=2; i<=n; i++)
	{
		int fa;
		scanf("%d", &fa);
		e[fa].push_back(i);
	}
	dep[1]=1;
	dfs(1);
	int m;
	scanf("%d", &m);
	for(int i=1; i<=m; i++)
	{
		int p;
		scanf("%d%d", &p, &k[i]);
		k[i]+=dep[p];
		xz[p].push_back(i);
	}
	tot=0;
	dfs2(1);
	int lft=tot, rp=0, ansl=0, ansr=1e9;
	for(int i=1; i<=n; i++)
	{
		while(rp<=n&&lft!=0)
		{
			rp++;
			if(col[rp]!=0&&cnt[col[rp]]==0)
				lft--;
			cnt[col[rp]]++;
		}
		if(rp>n)
			break;
		if(ansr-ansl+1 > rp-i+1)
		{
			ansl=i;
			ansr=rp;
		}
		if(col[i]!=0)
		{
			cnt[col[i]]--;
			if(cnt[col[i]]==0) lft++;
		}
	}
	printf("%d %d", ansl, ansr);
	return 0;
}
```
