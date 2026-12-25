## 分析

这是一道模板题，对于一道包含欧拉回路的有向图，有 BEST 定理：

$$
cnt=T \prod_{i=1}^n(ot_i-1)!
$$

其中 $ot_i$ 表示第 $i$ 个点的出度，$T$ 表示这幅图的内向生成树的个数（取任何一个节点为根都可以，答案都相等，这是包含欧拉回路的有向图的性质）。

**注意：这是把循环同构的欧拉回路去除掉的答案！**

而这道题要求从 $1$ 开始，从 $1$ 结束，所以我们需要乘上 $ot_1$，证明在下面。

## 证明

偏感性。

首先考虑对于任意一条欧拉回路保留除去起始点 $s$ 剩下点的最后一条出边，那么这些出边一定构成一个以 $s$ 为根的内向树。

如果成环，那就说明形成了一个 $\rho$ 形，交点处因为入度等于出度，一定还会有一条出边，于是不可能成环。

接下来考虑反向构造，如果固定了起点和终点为 $s$，那么从 $s$ 到外面走有 $ot_s!$ 种走法，对于每个点，因为固定了一条出边，所以都有 $(ot_i-1)!$ 种走法，乘起来即可。

如果不固定起点，在上面的方案中，每种欧拉回路都因为 $s$ 的最后一条出边是任意选择的，所以除掉 $ot_s$ 就变成了文章一开始的形式。（也可以理解为 $s$ 把任何路径划分成了 $ot_s$ 段，但是对于整幅图来说这 $ot_s$ 段循环同构，所以需要除一下 $ot_s$）

## 实现

首先需要判断这个有向图有没有欧拉回路，判定条件为去掉独立点之后从 $1$ 开始能不能遍历到所有点，并且不是独立点的点的入度必须等于出度。

如果含有欧拉回路，用矩阵树定理求 $T$ 的值即可。

注意，这里求 $T$ 如果选第 $i$ 行和第 $i$ 列删掉，一定要保证 $i$ 不是独立点，代码选的是 $i=1$，当然你也可以选择以 $3$ 为根的内向树，但是要判断 $3$ 是不是独立点。

## 代码

代码如下：

```cpp
#include<bits/stdc++.h>
#define ll long long
#define N 105
#define M 200005
#define mod 1000003
using namespace std;
vector<ll> op[N];
ll T,n,m,i,j,x,y,a[N][N],ans,jc[M],in[N],ot[N],vis[N],vit;
ll qmi(ll a,ll b,ll p){
	ll res = 1%p,t=a;
	while(b){
		if(b&1) res=res*t%p;
		t=t*t%p;
		b>>=1;
	}
	return res;
}
void dfs(ll x){
	vis[x] = 1;
	for(ll i=0;i<op[x].size();i++){
		vit++;
		if(vis[op[x][i]]) continue;
		dfs(op[x][i]);
	}
}
bool check(){
	dfs(1);
	if(vit!=m) return 0;
	for(ll i=1;i<=n;i++) if(in[i]!=ot[i]) return 0;
	return 1;
}
ll solve(){
	ll ans=1,has=0;
	for(ll i=1;i<=n;i++){
		if(i==1||!vis[i]) continue;
		for(ll j=i+1;j<=n;j++){
			if(j==1||!vis[j]) continue;
			if(!a[i][i]) swap(a[i],a[j]),has^=1;
			ll res = a[j][i]*qmi(a[i][i],mod-2,mod)%mod;
			for(ll k=i;k<=n;k++){
				if(k==1||!vis[k]) continue;
				a[j][k] = (a[j][k]-a[i][k]*res%mod+mod)%mod;
			}
		}
	}
	for(ll i=1;i<=n;i++) if(i!=1&&vis[i]) ans=ans*a[i][i]%mod;
	if(has) ans=(mod-ans)%mod;
	return ans;
}
int main(){
	ios::sync_with_stdio(false);
	jc[0] = 1;
	for(i=1;i<=2e5;i++) jc[i]=jc[i-1]*i%mod;
	cin>>T;
	while(T--){
		vit=0,m=0;
		cin>>n;
		for(i=1;i<=n;i++){
			cin>>x;
			while(x--) cin>>y,op[i].push_back(y),a[y][i]--,a[i][i]++,in[y]++,ot[i]++,m++;
		}
		if(check()){
			ans = solve();
			for(i=1;i<=n;i++){
				if(!vis[i]) continue;
				if(i==1) ans=ans*jc[ot[i]]%mod;
				else ans=ans*jc[ot[i]-1]%mod;
			}
			cout<<ans<<endl;
		}
		else cout<<0<<endl;
		for(i=1;i<=n;i++) op[i].clear(),in[i]=0,ot[i]=0,vis[i]=0;
		for(i=1;i<=n;i++) for(j=1;j<=n;j++) a[i][j]=0;
	}
	return 0;
}
```
