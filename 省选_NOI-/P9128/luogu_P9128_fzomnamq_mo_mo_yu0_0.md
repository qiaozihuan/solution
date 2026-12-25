就是朴素的树形 dp。

先做 $T=0$。

第一问的话考虑 $dp$，$t_i$ 表示 $i$ 子树的答案。我们发现对于 $u\to v$，进入一个时间点回来一个时间点，于是 $t_u=\displaystyle \sum_{v\in son_u}(t_v+2)$。

第二问，影响答案的只有遍历顺序。你发现对于一个点，需要等待 $t+2$ 的时间。那么考虑调整法，对于两个元素 $x,y$，比较 $sum_y\times (t_x+2)$ 和 $sum_x\times (t_y+2)$ 即可。其中 $sum_i$ 表示子树 $i$ 的 $a_x$ 之和。

于是写出代码。

```c++
bool cmp(int x,int y){return (t[x]+2)*sum[y]<(t[y]+2)*sum[x];}
```

以及 dp 代码。

```c++
for(int v:g[x])dfs(v),t[x]+=t[v]+2,sum[x]+=sum[v];
sort(g[x].begin(),g[x].end(),cmp);
int now=0;
for(int v:g[x])ans[x]+=ans[v]+(now+1)*sum[v],now+=t[v]+2;
sum[x]+=a[x];
```

接着考虑 $T=1$。

考虑第一问的变化，发现最后一个选的子树不需要回来。因此可以考虑选一条根节点的最长链。答案为 $t_1-\displaystyle \max_{i\in[1,n]}(dep_i)$。

这对第二问有着很大启发。

::::info[Hint]

这提醒我们变化在于最后一个位置。

于是我们只需考虑哪一个点到最后一个位置即可。

::::

维护变化量，记录一下后缀的 $\displaystyle \sum sum,\sum (t+2)$。

代码。

```c++
#include<bits/stdc++.h>
#define int long long
using namespace std;

namespace Firefly{

	int n,T;
	const int N=2e5+10;
	int t[N],ans[N],sum[N];
	int a[N],fa[N],f[N];
	vector<int>g[N];
	int dep[N],maxdep[N];
	bool cmp(int x,int y){
		return (t[x]+2)*sum[y]<(t[y]+2)*sum[x];
	}
	
	void dfs(int x){
		maxdep[x]=dep[x];
		if(g[x].empty()){
			sum[x]=a[x];
			return;
		}
		for(int v:g[x])dep[v]=dep[x]+1,dfs(v),maxdep[x]=max(maxdep[x],maxdep[v]),t[x]+=t[v]+2,sum[x]+=sum[v];
		sort(g[x].begin(),g[x].end(),cmp);
		int now=0;
		for(int v:g[x])ans[x]+=ans[v]+(now+1)*sum[v],now+=t[v]+2;
		sum[x]+=a[x];
		vector<int>sufsum(g[x].size()+1),suft(g[x].size()+1);
		int s=0;
		sufsum[g[x].size()]=suft[g[x].size()]=0;
		for(int i=g[x].size()-1;i>=0;i--)s+=sum[g[x][i]],sufsum[i]=s;
		s=0;
		for(int i=g[x].size()-1;i>=0;i--)s+=t[g[x][i]]+2,suft[i]=s;
		f[x]=0x3f3f3f3f3f3f3f3f;
		for(int i=0;i<(int)g[x].size();i++){
			int v=g[x][i];
			if(maxdep[x]!=maxdep[v])continue;
			f[x]=min(f[x],ans[x]+suft[i+1]*sum[v]-(t[v]+2)*sufsum[i+1]-ans[v]+f[v]);
		}
	}

	void main(){
		cin>>n>>T;
		for(int i=2;i<=n;i++)cin>>fa[i]>>a[i],g[fa[i]].push_back(i);
		dfs(1);
		if(T==0){
			cout<<t[1]<<' '<<ans[1]<<'\n';
			return;
		}
		cout<<t[1]-maxdep[1]<<' '<<f[1];
		
	}

}

signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);

	Firefly::main();
}
```
