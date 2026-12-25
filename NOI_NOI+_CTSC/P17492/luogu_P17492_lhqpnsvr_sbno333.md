考虑动态规划。

然而似乎题面给的东西没办法直接动态规划，我们可以先简单刻画一下。

每个水果形如从 $u$ 购买沿着简单路径到 $v$ 售卖。

考虑如果需要 DP，那么我们设状态时 $dp_{i,j}$ 表示 $i$ 为根的子树，$i$ 节点初始有 $j$ 个水果（$j<0$ 表示需要给 $i$ 节点水果来还债）。

那么这个 DP 需要什么？

我们不能让两个路线有交的水果在某个公共边上走的方向不同。

我们猜测这是对的。

证明发现也很简单，假设存在不合法，不妨分别是 $x$ 到 $y$ 和 $u$ 到 $v$，发现改成 $x$ 到 $v$ 和 $u$ 到 $y$ 不仅钱没少赚，而且还让原本有交的边不被经过省下运水果名额，所以不劣。

于是就能 DP 了。

但是这个 DP 是平方复杂度的，考虑优化。

考虑只能只能售卖的时候如果硬要 DP 会发生什么？

发现 $dp_i$ 关于 $j$ 是凸的，可以闵可夫斯基和合并树上凸包。

我们猜测可以购买也是凸的。

证明考虑 DP 转移是什么？

形如每个儿子节点的 $dp_i$ 做 $\max +$ 卷积，然后卷上当前节点的贡献。

当前节点贡献是两段直线拼接而成，表示当前节点售卖 $i$ 时能得到的钱数，$i<0$ 表示购买 $-i$ 需要花费的钱的相反数。

我们尝试归纳，假设子树都满足，那么合并后必然满足，考虑当前节点也必须是凸的。

然而不幸的是 $b_i$ 可能比 $a_i$ 大，然后就完了。

别的时候都是对的。

然而我们发现这个情况发生时，我们可以在当前节点反复购买售卖无限赚钱，输出 $-1$ 即可。

于是我们就可以做了。

树上闵可夫斯基和 `multiset` 维护每个直线长度和斜率以及左下端点以及启发式合并做到两只 $\log$。

不过如果你手写线段树，维护每个斜率直线的长度，线段树合并可以做到一只 $\log$，即 $O(n\log n)$。但是常数很大，并且显然没有前者容易实现。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,k;
struct st{
	multiset<pair<int,int> > q;
	int sum;
	int x,y;
	inline void cl(int k){
		while(sum+x>k){
			int cc;
			int g;
			g=(*q.begin()).first;
			cc=(*q.begin()).second;
			sum-=cc;
			q.erase(q.begin());
			if(sum+x<k){
				cc=k-sum-x;
				sum=k-x;
				q.insert({g,cc});
				break;
			}
		}
		while(x<-k){
			int cc;
			int g;
			auto it=q.end();
			it--;
			g=(*it).first;
			cc=(*it).second;
			sum-=cc;
			x+=cc;
			y+=cc*g;
			q.erase(it);
			if(x>-k){
				cc=x-(-k);
				sum+=cc;
				x-=cc;
				y-=cc*g;
				q.insert({g,cc});
				break;
			}
		}
	}
}f[1000009];
int inn;
inline void merge(st &a1,st &a2){
	a1.x+=a2.x,a1.y+=a2.y;
	a1.sum+=a2.sum;
	while(a2.q.size()){
		a1.q.insert(*a2.q.begin());
		a2.q.erase(a2.q.begin());
	}
	a2.sum=0;
}
int a[500009];
int b[500009]; 
vector<int> s[500009];
vector<int> w[500009];
int sonn[500009];
int www[500009];
int sz[500009];
inline void fs(int t,int fa){
	sz[t]=1;
	for(int j=0;j<s[t].size();j++){
		int v,ws;
		v=s[t][j],ws=w[t][j];
		if(v!=fa){
			fs(v,t);
			sz[t]+=sz[v];
			if(sz[sonn[t]]<sz[v]){
				sonn[t]=v;
				www[t]=ws;
			}
			
		}
	}
}
inline void dfs(int t,int fa,int k){
	if(s[t].size()-(t!=1)==0){
		++inn;
		f[inn].q.clear();
		f[inn].sum=0;
		f[inn].q.insert({a[t],k});
		f[inn].q.insert({b[t],k});
		f[inn].sum=2*k;
		f[inn].x=-k,f[inn].y=-(k*b[t]);
		return;
	}
	int son,ww;
	son=sonn[t];
	ww=www[t];
	if(son==fa){
		son=s[t][1];
		ww=w[t][1];
	}
	dfs(son,t,ww);
	for(int j=0;j<s[t].size();j++){
		if(s[t][j]!=son&&s[t][j]!=fa){
			dfs(s[t][j],t,w[t][j]);
			merge(f[inn-1],f[inn]);
			--inn;
		}
		
	}
	st o;
	o.q.clear();
	o.sum=0;
	o.q.insert({a[t],(int)1e12});
	o.q.insert({b[t],(int)1e12});
	o.sum=(int)2e12;
	o.x=-(int)1e12,o.y=-((int)1e12*b[t]);
	merge(f[inn],o);
	f[inn].cl(k);
}
signed main(){
	std::ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>k;
	for(int i=1;i<=n;i++){
		cin>>b[i];
	
	}
	for(int i=1;i<=n;i++){
		cin>>a[i];	if(b[i]==-1){
			b[i]=1e6+7;
		}
		if(b[i]<a[i]){
			cout<<-1<<endl;
			return 0;
		}
	}
	for(int i=1;i<n;i++){
		int u,v,ww;
		cin>>u>>v>>ww;
		s[u].push_back(v);
		w[u].push_back(ww);
		s[v].push_back(u);
		w[v].push_back(ww);
	}
	fs(1,0);
	dfs(1,0,k);
	int ans;
	ans=f[1].y;
	int sum;
	sum=f[1].x;
	while(f[1].q.size()){
		auto it=f[1].q.end();
		it--;
		if(sum+(*it).second<k){
			ans+=(*it).first*(*it).second;
			sum+=(*it).second;
			f[1].q.erase(it);
		}else{
			ans+=(*it).first*(k-sum);
			break;
		}
		
	}
	cout<<ans;
	return 0;
}
```
