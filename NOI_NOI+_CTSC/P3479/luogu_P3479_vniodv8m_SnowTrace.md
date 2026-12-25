我们考虑这种在树上的限制。

遍历一棵树，一般我们都是在已经到达边界情况，不得不取的情况下才去做一步操作。

-----

在这道题里面，就是，如果我们选了点 $i$ 当灭火器，那么我们尽量是让它满足和它距离是 $k$ 的点。

这是一个最基本的想法。

我们优先满足子树内的点，再考虑子树外的点，因为这样才能使得以 1 为根的这个树的结构得到最大利用。

什么情况下会需要满足子树外的点？

实际上就是子树里面的灭火器出现了剩余，子树里面距离为 $k$ 的点已经全部消除的情况。

我们记录 $g_{i,j}$ 表示以 $i$ 为根的子树中距离 $i$ 为 $j$ 的灭火器还有多少个点剩余下来可以进行匹配。

每次我们以当前根为 lca，满足当前距离为 $k-1$ 和 $k$ 的所有点。$k-1$ 是因为，再往上一格路径就变成 $k+1$ 了，所以 $k-1$ 的时候也必须匹配。

然后我们对根节点特殊处理一下即可，在根节点所有的点都应该被匹配了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
vector<int>p[200005];
int f[200005][21],g[200005][21];
// f表示需要分配的  g表示多余的
int n,k,s; int ans = 0;
void dfs(int now,int fa){
	f[now][0] = 1;	
	for(int x:p[now]){
		if(x == fa)continue;
		dfs(x,now);
		for(int i = 0;i<=k-1;i++){
			f[now][i+1]+=f[x][i],g[now][i+1]+=g[x][i];
		}
	}int need = (f[now][k]+s-1)/s;ans+=need;
	int l = s*need-f[now][k];f[now][k] = 0;
	g[now][0]+=l;
	for(int i = 0;i<=k;i++){
		int j = k-i;
		int d = min(f[now][i],g[now][j]);
		f[now][i]-=d,g[now][j]-=d; 
	}
	for(int i = 0;i<=k-1;i++){
		int j = k-1-i;
		int d = min(f[now][i],g[now][j]);
		g[now][j]-=d,f[now][i]-=d;
	}
}
signed main(){
	cin >> n >> s >> k; 
	for(int i = 1;i<n;i++){
		int a,b;cin >> a >> b;
		p[a].push_back(b),p[b].push_back(a);
	}dfs(1,1);
	for(int i =0;i<=k;i++){
		for(int j =0;j<=k;j++){
			if(i+j<=k){
				int d = min(f[1][i],g[1][j]);
				f[1][i]-=d,g[1][j]-=d;
			}
		}
	}int tot =0 ;
	for(int i =0;i<=k;i++)tot+=f[1][i];
	ans+=(tot+s-1)/s;
	cout << ans << endl;
	return 0;
}
```
