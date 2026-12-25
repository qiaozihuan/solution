简单题做了三个半小时。

考虑看到中位数，可以考虑二分答案。不过你可能会说这个是要求和啊，二分答案真的可以么？不过也可以试试！

假设你二分的是 $m$。

你设 $f(x)=x-m$，$f(x)\ge 0$ 就会产生 $1$ 贡献，否则是 $-1$ 贡献。你希望每个连通块贡献和 $>0$。

考虑树上 DP，设 $dp_t$ 表示 $t$ 子树的最优结果。

为了转移，我们每个子树需要知道当前连通块的和以及此时累积的贡献，我们 $dp_t$ 需要记录这样的数对。

容易看出一些数对是没用的，比如一个数对被另一个数对二维偏序了。

此外我们发现如果此时累积的贡献如果比另一个小 $2$ 以上，那么也是没用的。

于是我们状态记录最大贡献，以及当前贡献下当前连通块最大和以及贡献减一时能做到的最大和。

注意当前连通块是空十分特殊，所以等连通块确定不向下后再统计贡献，我们强制不结算当前连通块。

转移就是考虑当前连通块的和，然后枚举儿子子树决策是否断边加入贡献即可。

时间复杂度 $O(n\log V)$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define endl "\n"
using namespace std;
int m;
vector<int> s[1000009];
pair<int,pair<int,int> > dp[1000009];
int js(pair<int,pair<int,int> > t){
	return max(t.first+(t.second.second>=0)-(t.second.second<0),t.first-1+(t.second.first>=0)-(t.second.first<0));
}
pair<int,pair<int,int> > upd(pair<int,pair<int,int> > t){
	if(t.second.second>=0){
		t.first++;
		t.second.first=t.second.second;
		t.second.second=0;
		return t;
	}
	if(t.second.first>=0){
		t.second.second=max(t.second.second,0ll);
	}
	t.second.first=max(t.second.second,t.second.first);
	return t;
}
int n;
int w[1000009];
void dfs(int t,int fa){
	dp[t]={0,{w[t]-m,w[t]-m}};
	for(auto v:s[t]){
		if(v==fa){
			continue;
		}
		dfs(v,t);
		pair<int,pair<int,int> > a,b;
		a=b=dp[t];
		a.first+=js(dp[v]);
		b.first+=dp[v].first;
		b.second.first=max(dp[v].second.first+b.second.second+m,dp[v].second.second+m+b.second.first);
		b.second.second+=dp[v].second.second+m;
		if(a>b){
			swap(a,b);
		}
		if(a.first==b.first){
			dp[t].first=b.first;
			dp[t].second.first=max(a.second.first,b.second.first);
			dp[t].second.second=max(a.second.second,b.second.second);
		}else if(a.first==b.first-1){
			dp[t]=b;
			dp[t].second.first=max(dp[t].second.first,a.second.second);
		}else{
			dp[t]=b;
		}
	}
}
void _main(){
	cin>>n;
	for(int i=1;i<=n;i++){
		s[i].clear();
		cin>>w[i];
	}
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		s[u].push_back(v),s[v].push_back(u);
	}
	int l,r;
	l=-1e13-1,r=1e18+1;
	while(l<r){
		int mid;
		mid=l+r+1;
		mid>>=1;
		m=mid;
		dfs(1,0);
		int g;
		g=js(dp[1]);
		if(g>0){
			l=mid;
		}else{
			r=mid-1;
		}
	}
	cout<<l<<endl;
}
signed main(){
	std::ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	int c,t;
	cin>>c>>t;
	while(t--){
		_main();
	}
	return 0;
} 
```
