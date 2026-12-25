看到题面，直接模拟肯定超时，但是注意到 $ D_k\leq 40 $。考虑从这里下手。

我们设 $ f_{i,j} $ 表示以 $i$ 为根节点，深度为 $j$ 这一层的乘积（取余 $mod$ 的情况下），这样子操作直接暴力乘起来就可以了。

可是，怎么乘呢？

用 $fa_x$ 表示 $x$ 的父亲，

每次操作跳到 $fa_x$，将 $D$ 减去一（减一是因为往上跳一个距离，以 $fa_x$ 为根只能更新到距离 $D-1$ 的位置）。每次跳的时候更新当前层和上一层，转移式子 $f_{x,d}=f_{x,d} \times W$ 和 $f_{x,d-1}=f_{x,d-1} \times W$。

注意遍历到根时需要暴力全修完。

这样子，我们的更新是不重不漏的。

输出的话直接暴力跳距离 $x$ 不超过 $40$ 的祖先，乘起来就是答案。

### Code
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N=2e5+10;
int n,mod,q,u,v,fa[N],f[N][50],x,d,w,op,h[N];
vector <int> ve[N];
void dfs(int u,int father){
	fa[u]=father;
	for(auto v:ve[u]){
		if(v!=father) dfs(v,u);
	}
	return;
}
void solve(){
	cin>>op;
	if(op==1){
		cin>>x>>d>>w;
		while(d>=0&&x){
			f[x][d]=f[x][d]*w%mod;
			if(d>=1) f[x][d-1]=f[x][d-1]*w%mod;
			if(x==1){
				for(int i=0;i<=d-2;i++) f[x][i]=f[x][i]*w%mod;
				break;
			}
			x=fa[x],d-=1;
		}
	}else{
		cin>>x;
		int ans=h[x],d=0;
		while(d<=40&&x){
			ans=ans*f[x][d]%mod;
			x=fa[x],d+=1;
		}
		cout<<ans<<"\n";
	}
	return;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>mod;
	for(int i=1;i<=n;i++){
		for(int j=0;j<=45;j++) f[i][j]=1;
	}
	for(int i=1;i<n;i++){
		cin>>u>>v;
		ve[u].push_back(v);
		ve[v].push_back(u);
	}
	for(int i=1;i<=n;i++) cin>>h[i];
	dfs(1,0);
	cin>>q;
	while(q--) solve();
	return 0;
}
```
