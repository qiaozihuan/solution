状压 dp。

定义 $dp_{L,state}$ 表示当前已经找完了深度为 $L$ 的点，此时状态为 $state$。

$state$ 定义如下：

- $0$：没有找到过。

- $1$：找到过且深度为 $L$。

- $2$：找到过且深度小于 $L$。

我们用二进制把为 $0$ 的状态提取出来枚举子集。

子集中的每一个都至少有一个 $1$ 向它连边，非自己不能有 $1$ 向它连边，这些都是可以 $O(n4^n)$ 初始化好的。

两个部分时间复杂度都是 $O(n4^n)$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod=998244353;
int n,k,res1[1<<12][1<<12],res2[1<<12][1<<12],w[12][12],upd[1<<12],p[12],dp[12][531441];
int qpow(int a,int b){
	int s=1;
	while(b){
		if(b&1) s=s*a%mod;
		a=a*a%mod,b>>=1;
	}
	return s;
}
bool check(int state){
	for(int i=1;i<=n;++i){
		if(!(state%3)) return 0;
		state/=3;
	}
	return 1;
}
int dfs(int state,int lenth){
    if(check(state)) return 1;
    if(lenth==k) return 0;
	if(~dp[lenth][state]) return dp[lenth][state];
	dp[lenth][state]=0;
	int s1=0,s2=0,t=state;
	for(int i=0;i<n;++i){
		if(!(t%3)) s1|=(1<<i);
		if(t%3==1) s2|=(1<<i);
		t/=3;
	}
	t=s1;
	while(t){
		dp[lenth][state]=(dp[lenth][state]+dfs(state+upd[s2]+upd[t],lenth+1)*res1[s2][t]%mod*res2[s2][t^s1])%mod;
		t=(t-1)&s1;
	}
	return dp[lenth][state];
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n>>k;
	for(int i=1,u,v,x,y;i<=n*(n-1);++i){
		cin>>u>>v>>x>>y,--u,--v;
		w[u][v]=x*qpow(y,mod-2)%mod;
	}
	p[0]=1;
	for(int i=1;i<n;++i) p[i]=p[i-1]*3%mod;
	for(int i=0;i<(1<<n);++i) for(int j=0;j<(1<<n);++j){
		if(i&j) continue;
		res1[i][j]=1;
		for(int y=0;y<n;++y){
			if(!((j>>y)&1)) continue;
			int s=1;
			for(int x=0;x<n;++x){
				if(!((i>>x)&1)) continue;
				s=s*(1-w[x][y]+mod)%mod;
			}
			res1[i][j]=res1[i][j]*(1-s+mod)%mod;
		}
	}
	for(int i=0;i<(1<<n);++i) for(int j=0;j<(1<<n);++j){
		if(i&j) continue;
		res2[i][j]=1;
		for(int x=0;x<n;++x){
			if(!((i>>x)&1)) continue;
			for(int y=0;y<n;++y){
				if(!((j>>y)&1)) continue;
				res2[i][j]=res2[i][j]*(1-w[x][y]+mod)%mod;
			}
		}
	}
	for(int i=0;i<(1<<n);++i) for(int j=0;j<n;++j) if((i>>j)&1) upd[i]+=p[j];
	memset(dp,-1,sizeof(dp));
	cout<<dfs(1,0)<<endl;
	return 0;
}
```
