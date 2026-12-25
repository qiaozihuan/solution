## Analysis

不难观察到 $p$ 之间独立，所以题目本质是求每一个 $i$ 之前有多少个 $j$ 使得 $\operatorname{popcount}(s_i\oplus s_j)\le k$。

一个比较显然的暴力是，我们把每一个数和之前的所有数直接暴力比较，可以做到 $O(n^3)$。观察这个暴力，每次比较大多数位置都是无效的，它们并不对 $\operatorname{popcount}$ 起贡献。实际上，有效的位置至多只有 $k+1$ 个，又因为每一个 $i$，它和某个合法的 $p_i$ 之间的修改位置只有 $k$ 个，可以想到从已知状态推未知状态。具体地，我们维护其中一组合法的 $p$ 值，把它当做一棵树，由于从父亲到儿子变化的位置不超过 $k$ 个，我们 dfs 整棵树时，递归和回溯复杂度都是 $O(k)$ 的，只需要一开始算出 $i$ 和 $1$ 的区别位置即可。于是整体做下来就是 $O(n^2k+nm)$ 的，可以做到 $O(n^2k+\frac{nm}w)$ 但是没必要。

## AC Code
```cpp
#include <bits/stdc++.h>
using namespace std;
vector<int> G[5010],dif[5010];
int n,m,k;
int a[5010],now[5010],fa[5010],cnt=0,dcnt=0;
bitset<15010> b;
void dfs(int u,int id)
{
	if(dcnt<=k)
	{
		if(!fa[id])
		{
			fa[id]=u;
			for(int i=b._Find_first();i<=m;i=b._Find_next(i)) dif[id].push_back(i);
		}
		cnt++;
	}
	for(auto v:G[u])
	{
		for(auto t:dif[v])
		{
			if(b[t]) b[t]=0,dcnt--;
			else b[t]=1,dcnt++;
		}
		dfs(v,id);
		for(auto t:dif[v])
		{
			if(b[t]) b[t]=0,dcnt--;
			else b[t]=1,dcnt++;
		}
	}
}
int main()
{
	cin>>n>>m>>k;
	int ans=1;
	for(int i=1;i<=n;i++)
	{
		getchar();
		for(int j=0;j<m/4;j++)
		{
			char c=getchar();
			if(isdigit(c)) now[j]=c-'0';
			else now[j]=c-'A'+10;
		}
		if(i==1)
		{
			memcpy(a,now,sizeof now);
			continue;
		}
		b.reset();
		for(int j=0;j<m/4;j++)
		{
			if(now[j]^a[j])
			{
				int x=now[j]^a[j];
				for(int t=0;t<4;t++) if(x>>t&1) b[3-t+(j<<2)]=1;
			}
		}
		dcnt=b.count();
		cnt=0;
		dfs(1,i);
		if(!fa[i])
		{
			cout<<0;
			return 0;
		}
		G[fa[i]].push_back(i);
		ans=1ll*ans*cnt%998244353;
	}
	cout<<ans;
}
