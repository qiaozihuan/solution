根据 Burnside 定理：
$$|G|^{-1}\sum_{g\in G}|H^g|$$
置换群显然可以直接暴力枚举元素，然后置换一下看下边存不存在。\
对于合法的置换，找不动点，显然找置换环，设找到 $t$ 个，那么 $|H^g|=k^t$。\
这题数据范围小的离谱，直接 $O(n!n^2)$ 求即可，注意最后除掉的是合法的置换数，而不是 $n!$。
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int p=10007;
int qpow(int x,int y){
	int res=1;
	while(y){
		if(y&1)res=res*x%p;
		x=x*x%p,y/=2;
	}
	return res;
}
int n,m,k,ans,cnt;
bool g[50][50];
int a[20];
bool used[20],vis[20];
void tag(int x){
	vis[x]=true;
	if(!vis[a[x]])tag(a[x]);
}
void solve(){
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			if(!g[i][j])continue;
			if(!g[a[i]][a[j]])return;
		}
	}
	cnt++;
	int res=0;
	memset(vis,false,sizeof vis);
	for(int i=1;i<=n;i++){
		if(vis[i])continue;
		tag(i),res++;
	}
	ans=(ans+qpow(k,res))%p;
}
void dfs(int x){
	if(x==n+1){
		solve();
		return;
	}
	for(int i=1;i<=n;i++){
		if(used[i])continue;
		used[i]=true,a[x]=i;
		dfs(x+1);
		used[i]=false;
	}
}
signed main(){
	cin>>n>>m>>k;
	for(int i=1,a,b;i<=m;i++){
		cin>>a>>b;
		g[a][b]=g[b][a]=true;
	}
	dfs(1);
	cout<<ans*qpow(cnt,p-2)%p;
}
```
