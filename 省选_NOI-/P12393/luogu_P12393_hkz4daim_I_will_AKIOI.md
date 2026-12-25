来个根号做法，代码不到 1k。

首先 dfs 求出 $i$ 在其子树内最深、次深可以走到哪里，分别记为 $f_i,g_i$。接着考虑暴力计算答案，第一种情况是在 $i$ 子树内走，答案是 $\min(f_i,t)$。或者也可以跳到父亲 $fa$ 上再走，此时在 $fa$ 子树内不能走到 $i$ 的子树，否则会算错距离。因此若 $f_i+1=f_{fa}$，那么父亲子树内最深可以走的距离应为 $g_{fa}$，否则为 $f_{fa}$。设父亲子树内最深可以走的距离为 $dis$，那么此时的答案是 $\min(dis,t)+1$。然后一直往父亲跳，和上述方法一样计算答案即可。

但是若某个点太深则会导致跳的次数过多。因此可以考虑贪心。**$dis$ 相同的时候我们肯定会选择深度最低的点来跳**，这样距离是最远的。由于路径互不相交，因此 $dis$ 之和是 $O(n)$ 级别的。因此 $dis$ 只有 $\sqrt n$ 种。对每个点预处理到达这个点的每一种 $dis$ 和出现这一种 $dis$ 最浅的点，查询的时候暴力计算。

时间复杂度 $O(n\sqrt n)$。

```cpp
#include<bits/stdc++.h>
#define N 200005
using namespace std;
int n,m,id,ans,dep[N],f[N],g[N],vis[N];
vector<int>v[N];
vector<pair<int,int> >tmp[N];
void dfs1(int k,int fa)
{
	dep[k]=dep[fa]+1;
	for(int now:v[k])
	{
		if(now==fa) continue;
		dfs1(now,k);
		int x=f[now]+1;
		if(x>=f[k]) g[k]=f[k],f[k]=x;
		else if(x>=g[k]) g[k]=x;
	}
	return;
}
void dfs2(int k,int fa)
{
	for(int now:v[k])
	{
		if(now==fa) continue;
		int x,check=0;
		if(f[now]+1==f[k]) x=g[k];
		else x=f[k];
		tmp[now]=tmp[k];
		if(vis[x]==0) check=1,vis[x]=k,tmp[now].push_back({k,x});
		dfs2(now,k);
		if(check) vis[x]=0;
	}
	return;
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m>>id;
	for(int i=1;i<n;i++)
	{
		int x,y;
		cin>>x>>y;
		v[x].push_back(y);
		v[y].push_back(x);
	}
	dfs1(1,0);
	dfs2(1,0);
	while(m--)
	{
		int x,y;
		cin>>x>>y;
		if(id) x^=ans,y^=ans;
		ans=min(y,f[x]);
		for(auto now:tmp[x]) ans=max(ans,min(now.second,y)+dep[x]-dep[now.first]);
		cout<<ans<<"\n";
	}
	return 0;
}
```
