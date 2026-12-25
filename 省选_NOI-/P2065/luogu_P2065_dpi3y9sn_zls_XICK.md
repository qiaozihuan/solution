## Preface

题解区基本全是网络流，此题解证明朴素的匈牙利算法是可过且优秀的。

## Sol

题意很清晰，就是求二分图最大匹配，$O(Tnm)$ 是一个正确但只允许小常数的复杂度。

在建图过程中使用 `__gcd` 或者手写的 gcd 都是带一个 log 的，所以瓶颈在这里。

我们考虑质因数分解，不少题解也提到这一点，把质数预处理之类的没必要，我们有更优秀的做法。

把 $b_i$ 质因数提出来（记得每提一个要**把这个质因数除干净**），把每个质因数向 $i$ 建边（也就是把 $i$ 存到这个质数的 map 里），这部分是 $O(m \sqrt{V})$ 的。

接下来对 $r_i$ 分解，与每个质因数存的 $b$ 数组下标连接，建边就完成了，这里可以多开一个数组防止 $r_i$ 对同一个 $b_j$ 连了多次（由于不同质因数都可能存了 $j$）：


::::info[建边的实现]
```cpp
for(int i=1;i<=n;i++){
	memset(ok,0,sizeof ok);
	for(int d=2;d*d<=r[i];d++)
		if(r[i]%d==0){
			if(mp.count(d))
				for(int u:mp[d]){
					if(ok[u])continue;//防止重复建边
					e[u].push_back(i); 
				}
			while(r[i]%d==0)r[i]/=d;
		}
	if(r[i]>1&&mp.count(r[i])){
		for(int u:mp[r[i]]){
			if(ok[u])continue;
			e[u].push_back(i);
		}
	}
}	
```
::::

这里是 $O(n \sqrt{V} + \lambda nm)$ 的。

由于 $2 \times 3 \times 5 \times 7 \times 11 \times 13 \times 17 \times 19 = 9699690$，$c_i \le 10^7$ 一个数最多 $8$ 个不同质因数，常数 $\lambda$ 最多就 $8$，而常数拉满的时候这个图是几乎完全匹配的，后面的匈牙利算法根本跑不到 $O(nm)$，前面的质因数分解也由于质数都很小很快就跑完了。

反之我们想让质因数分解跑满，所有数就都得是较大的质数，那么建图常数就几乎为 $1$ 了。

故决定复杂度的操作次数 $8Tmn \le 2 \times 10^8$ 或 $T\left(m+n\right)\sqrt{V} \le 3 \times 10^8$，由于 $b_i$、$r_i$ 的多样性根本跑不满，且这两者不会同时跑满。

总复杂度 $O(T\left(mn+\left(m+n\right)\sqrt{V}\right))$，这两部分一者跑满另一者就萎缩，所以是及其优秀的，不快读优化都能进最优解第一面（最大点 29ms）。



::::success[AC Code]
```cpp
#include <bits/stdc++.h>
#define zls rp++
#define ll long long
#define pii pair<ll,int>
using namespace std;
const int inf=0x3f3f3f3f;
const ll md=998244353;
const double eps=1e-7;
int m,n,T,b[505],r[505],pick[505],vis[505],ans;
int t=0,ok[505];
vector<int>e[505];
unordered_map<int,vector<int>>mp;
bool dfs(int x){
	for(int v:e[x]){
		if(vis[v])continue;
		vis[v]=1;
		if(!pick[v]||dfs(pick[v])){
			pick[v]=x;
			return 1;
		}
	}
	return 0;
}
void work(){
	mp.clear();
	cin>>m>>n;ans=0;
	for(int i=1;i<=m;i++)cin>>b[i],e[i].clear();
	for(int i=1;i<=n;i++)cin>>r[i],pick[i]=0;
	for(int i=1;i<=m;i++){
		for(int d=2;d*d<=b[i];d++)
			if(b[i]%d==0){
				mp[d].push_back(i);
				while(b[i]%d==0)b[i]/=d;
			}
		if(b[i]>1)mp[b[i]].push_back(i);
	}
	for(int i=1;i<=n;i++){
		memset(ok,0,sizeof ok);
		for(int d=2;d*d<=r[i];d++)
			if(r[i]%d==0){
				if(mp.count(d))
					for(int u:mp[d]){
						if(ok[u])continue;//防止重复建边
						e[u].push_back(i); 
					}
				while(r[i]%d==0)r[i]/=d;
			}
		if(r[i]>1&&mp.count(r[i])){
			for(int u:mp[r[i]]){
				if(ok[u])continue;
				e[u].push_back(i);
			}
		}
	}	
	for(int i=1;i<=m;i++){
		for(int j=1;j<=n;j++)vis[j]=0;
		if(dfs(i))ans++;	
	}
	cout<<ans<<'\n';
}
int main(){
	//freopen("ansin.in","r",stdin);
	//freopen("ansout.out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>T;
	while(T--)work();
	return 0;
}
```
::::
