首先注意到 $d\le40$ 这说明我们暴力打标记是可行的！具体的，我们记 $tag_{i,j}$ 表示 $i$ 子树中和 $i$ 的距离恰为 $j$ 的点的标记。接着考虑树上和一个点 $x$ 的距离小于等于 $d$ 的点在哪里，我们发现它们在 $x$ 以及 $x$ 的祖先的子树中，那么就有打标记和查询的方法了：记当前走到了 $x$ 的 $i$ 级祖先 $father_{x,i}$，我们更新 $tag_{father_{x,i},d-i}$ 和 $tag_{father_{x,i},d-i-1}$，至于 $father_{x,i}$ 子树中的其他点会在跳到其他的祖先时被打上标记，查询时将它和它祖先对应的标记乘起来即可。

注意跳祖先跳到 $1$ 时有一些细节。
#### AC Code
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll N=2e5+5;
ll n,l,f[N],h[N],q,tag[N][45];
vector<ll>e[N];
void dfs(ll x,ll fa){
	f[x]=fa;
	for(ll i:e[x]){
		if(i!=fa)dfs(i,x);
	}
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>l;
	for(ll i=1;i<n;i++){
		ll u,v;
		cin>>u>>v;
		e[u].push_back(v);
		e[v].push_back(u);
	}
	dfs(1,1);
	for(ll i=1;i<=n;i++){
		cin>>h[i];
		for(ll j=0;j<45;j++)tag[i][j]=1;
	}
	cin>>q;
	while(q--){
		ll op;
		cin>>op;
		if(op==1){
			ll x,d,w;
			cin>>x>>d>>w;
			for(ll i=0;i<=d;i++){
				tag[x][d-i]=tag[x][d-i]*w%l;
				if(d==i)break;
				tag[x][d-i-1]=tag[x][d-i-1]*w%l;
				if(x==1)i++;
				x=f[x];
			}
		}
		else{
			ll x,ans;
			cin>>x;
			ans=h[x];
			for(ll i=0;i<=40;i++){
				ans=ans*tag[x][i]%l;
				if(x==1)break;
				x=f[x];
			}
			cout<<ans<<'\n';
		}
	}
	return 0;
}
```
