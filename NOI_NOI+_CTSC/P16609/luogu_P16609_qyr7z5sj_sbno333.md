本题不是正解，是暴力卡常。

这题好难啊，完全不会分块虚树咋办。

观察数据范围 $n,q\le5\times10^4$，注意到时限很宽松。

不过暂时没用，先分析。

考虑就是一条路径上最小边权。

直接算是并查集计算。

多次问可以考虑 kruscal 重构树，把边权排序，每次找到没用的最小边，如果两点不在一个集合，则把它们的父亲连到一个点权为这条边边权的虚点上。

这样答案就是两个点的最近公共祖先权值。

但是要求每个对都算一遍，单次询问直接做是平方。

考虑怎么单次做。

考虑对于所有 lca 和问题，可以差分后变成链自增权值和链求和，但是 $O(n\log^2 n)$，很不好。

但是差分是好的，我们考虑差分后统计每个点的贡献，设子树内点的个数 $x$，那么贡献就是 $\frac{x(x-1)}{2}$。

太棒了！

我们可以遍历整颗树，然后线性算。

我们猜想复杂度是位集合或者根号，但是前者很难，后者我们不会。

考虑暴力能不能直接过。

搜索好慢啊，能不能让访问连续一些？

能的能的兄弟，能的，我们把每个点扔到序列上，然后记录父亲，扫的时候把总点数给到父亲，这样就是数组上做，访问连续的！

于是复杂度 $O(nq)$，一遍过。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,m;
pair<int,pair<int,int> > c[200009];
int fa[300009];
inline int getfa(int t){
	return fa[t]==t?t:fa[t]=getfa(fa[t]);
}
int fath[300009];
int w[300009];
int a[100009];
signed main(){
	std::ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		cin>>c[i].second.first>>c[i].second.second>>c[i].first;
	}
	for(int i=1;i<=n+m;i++){
		fa[i]=i;
	}
	sort(c+1,c+1+m);
	int inn;
	inn=n;
	for(int i=1;i<=m;i++){
		int u,v;
		u=c[i].second.first,v=c[i].second.second;
		u=getfa(u),v=getfa(v);
		if(u!=v){
			++inn;
			fath[u]=inn,fath[v]=inn;
			w[inn]=c[i].first;
			w[u]-=w[inn],w[v]-=w[inn];
			fa[u]=fa[v]=inn;
		}
	}
	int g;
	g=0;
	int q;
	cin>>q;
	while(q--){
		int ans;
		ans=0;
		int l,r;
		cin>>l>>r;
		l^=g,r^=g;
		memset(a,0,sizeof(a));
		for(int i=l;i<=r;i++){
			a[fath[i]]++;
		}
		for(int i=n+1;i<=inn;i++){
			ans+=w[i]*a[i]*(a[i]-1);
			a[fath[i]]+=a[i];
		}
		ans/=2;
		g=ans;
		cout<<ans<<endl;
	}
	return 0;
}
```
