先搭一个传送门：[[CEOI2002] Royal guards](https://www.luogu.com.cn/problem/P1263)

如果去掉墙和陷阱的限制，这就是一道最基础的二分图的题目（每一行与每一列连边，求最大匹配）。但这道题有陷阱和墙，陷阱很好处理，方法就是它所在行和列不连边，而墙将行和列都隔开了，这意味着被墙隔开的**区域**与**区域**之间不会互相影响。

于是我们将行和列分成这种**区域**：

![](https://cdn.luogu.com.cn/upload/image_hosting/a9yrgjde.png)

这样，若某**横区域**与某**竖区域**有相交的空格子，就将它们连边，然后跑匈牙利就能完美通过了。

Code：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
bitset<6000005>vis;
ll l[6000005],n,m,ans,cnt,cnt1,cnt2,a[80005],aa[80005],mp[6005][6005],mp2[6005][6005],head[6000005],nxt[6000005],v[6000005];
char k;
bool dfs(ll u){
	for(ll i=head[u];i;i=nxt[i]){
		if(!vis[v[i]]){
			vis[v[i]]=1;
			if(!l[v[i]]||dfs(l[v[i]])){
				l[v[i]]=u;
				return 1;
			}
		}
	}return 0;
}void add(ll u,ll vv){
	nxt[++cnt]=head[u];
	head[u]=cnt;
	v[cnt]=vv;
}int main(){
	scanf("%lld%lld",&n,&m);
	for(ll i=1;i<=n;i++){
		for(ll j=1;j<=m;j++){
			scanf("%lld",&k);
			if(k==2)continue;
			if(!mp[i][j-1])mp[i][j]=++cnt1;
			else mp[i][j]=mp[i][j-1];
			if(!mp2[i-1][j])mp2[i][j]=++cnt2;
			else mp2[i][j]=mp2[i-1][j];
			a[mp[i][j]]=i;
			aa[mp2[i][j]]=j;
			if(!k)add(mp[i][j],mp2[i][j]);
		}
	}cnt=0;
	for(ll i=1;i<=cnt1;i++){
		vis=0;
		if(dfs(i))ans++;
	}printf("%lld",ans);
	for(ll i=1;i<=cnt2;i++)if(l[i])printf("\n%lld %lld",a[l[i]],aa[i]);
}
```
