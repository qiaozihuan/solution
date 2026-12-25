$(i_1,i_2,\ldots,i_k)$ 走到 $(j_1,j_2,\ldots,j_k)$ 的最小步数即最小的 $x$ 满足在每个图 $G_y$ 中，$i_y\rightarrow j_y$ 都有一条长度为 $x$ 的路径。那么考虑两个点 $(u,v)$ 之间的路径长度可能是哪些数，注意到走过去再走回来会使得长度 $+2$，所以求出 $u$ 到 $v$ 路径长度为奇数的路径最小长度 $f_i$，和长度为偶数的路径最小长度 $g_i$，那么路径长度就可能是 $\ge f_i$ 的全部奇数和 $\ge g_i$ 的全部偶数。那么对于 $G$ 中 $(1,1,\ldots,1)$ 走到 $(i_1,i_2,\ldots,i_k)$，最小步数即 $\min(\max(f_{i_1},f_{i_2},\ldots,f_{i_k}),\max(g_{i_1},g_{i_2},\ldots,g_{i_k}))$。
  
考虑如何计算这个式子，对于两个式子取 $\min$，一个常见的套路是求出这个式子 $\ge x$ 的方案数，然后做个差分，但是这里这样做之后不好处理里面的 $\max$，所以不妨反过来，求出这个式子 $\le x$ 的方案数，后面还是做个差分。对于这个式子 $\le x$ 的方案数，我们容斥成 $\max(f_{i_1},f_{i_2},\ldots,f_{i_k})\le x$ 的方案数加 $\max(g_{i_1},g_{i_2},\ldots,g_{i_k})\le x$ 的方案数减去 $\max(f_{i_1},f_{i_2},\ldots,f_{i_k},g_{i_1},g_{i_2},\ldots,g_{i_k})\le x$ 的方案数。这三种是类似的，我们仅考虑第一种。显然这个 $\max$ 可以直接去掉，答案其实就是 $\displaystyle\prod_{i=1}^{k}(\sum_{j=1}^{n_i}[f_j\le x])$，从小到大枚举 $x$，要进行的操作就是单点 $+1$，维护全局乘积，这是简单的。对于乘 $0$ 直接在第一次全非 $0$ 时暴力求一遍全局乘积即可。时间复杂度 $\mathcal O(\sum n+\sum m)$。

```cpp
#include<bits/stdc++.h>
#define mod 1000000007
#define int long long
using namespace std;
int k,n[100005],m[100005],u,v,dis[100005][2],ans[100005],mx,res,a[100005],b[100005],c[100005],c1,c2,c3,x,y,z,inv[100005];
vector<int>f[100005],g[100005],ve[100005],ve1[100005],ve2[100005],ve3[100005];
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>k,inv[0]=inv[1]=1;
	for(int i=2;i<=1e5;i++)inv[i]=(mod-mod/i)*inv[mod%i]%mod;
	for(int i=1;i<=k;i++){
		cin>>n[i]>>m[i];
		for(int j=1;j<=n[i];j++)ve[j].clear(),dis[j][0]=dis[j][1]=1e18;
		for(int j=1;j<=m[i];j++)cin>>u>>v,ve[u].emplace_back(v),ve[v].emplace_back(u);
		queue<pair<int,int>>q;dis[1][0]=0,q.push({1,0});
		while(!q.empty()){
			int u=q.front().first,op=q.front().second;q.pop(),mx=max(mx,dis[u][op]);
			for(int v:ve[u])if(dis[v][op^1]==1e18)dis[v][op^1]=dis[u][op]+1,q.push({v,op^1});
		}
		f[i].resize(n[i]+1),g[i].resize(n[i]+1);
		for(int j=1;j<=n[i];j++){
			f[i][j]=dis[j][0],g[i][j]=dis[j][1];
			if(f[i][j]<1e18)ve1[f[i][j]].emplace_back(i);
			if(g[i][j]<1e18)ve2[g[i][j]].emplace_back(i);
			if(f[i][j]<1e18&&g[i][j]<1e18)ve3[max(f[i][j],g[i][j])].emplace_back(i);
		}
	}
	c1=c2=c3=k;
	for(int i=0;i<=mx;i++){
		for(int v:ve1[i]){
			a[v]++;
			if(a[v]==1){c1--;if(c1==0){x=1;for(int j=1;j<=k;j++)x=x*a[j]%mod;}}
			else if(!c1)x=x*inv[a[v]-1]%mod*a[v]%mod;
		}
		for(int v:ve2[i]){
			b[v]++;
			if(b[v]==1){c2--;if(c2==0){y=1;for(int j=1;j<=k;j++)y=y*b[j]%mod;}}
			else if(!c2)y=y*inv[b[v]-1]%mod*b[v]%mod;
		}
		for(int v:ve3[i]){
			c[v]++;
			if(c[v]==1){c3--;if(c3==0){z=1;for(int j=1;j<=k;j++)z=z*c[j]%mod;}}
			else if(!c3)z=z*inv[c[v]-1]%mod*c[v]%mod;
		}
		ans[i]=(x+y+mod-z)%mod;
	}
	for(int i=1;i<=mx;i++)res=(res+(ans[i]+mod-ans[i-1])*i)%mod;
	cout<<res;
  }
```
