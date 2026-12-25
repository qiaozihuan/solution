这是点分治模板。

---

首先，$O(n^2)$ 的暴力不可通过，枚举路径的一个端点又很难向建出来的树的父节点方向查询，于是考虑用点分治。

点分治是一种巧妙的划分路径的算法。大体流程是找出树的重心、统计经过树重心的路径数量、删掉重心并向分裂出的每一棵树递归。这样每个合法路径恰好被统计一遍。每次找出重心问题规模至少减半，所以是 $O(n \log n)$ 的。

问题就转化成如何 $O(n)$ 统计一棵树中经过一个点的路径数量。显然有两种情况：
![](https://cdn.luogu.com.cn/upload/image_hosting/8c7lttuf.png)
于是我们遍历子树时，可以对每个节点判断它到根的路径是否是合法的下行路径或上行路径（模式串的后缀或前缀），如果是，答案加上其另一半的数量。

判断合法性可以用 hash 和 $dep$ 数组，精细实现一下即可。

---

慢着，如何精细实现？你会发现代码参数容易写错，所以给出一份码风还行的代码供参考。
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=1e6+7,mod=998244353,inf=1e9+7;
const ll base=13331;
int T,n,m,head[N],to[N*2],last[N*2],u,v,idx;
int mn,sz[N],pos,dep[N],mx;
ll f[N],f_[N],dp[N],dp_[N],ans,mi[N];
char ch[N];
stack<pair<int,int> > cnt;
bool vis[N];
string s;
inline void add(int u,int v){
	++idx;
	to[idx]=v,last[idx]=head[u],head[u]=idx;
}
inline void get_rt(int u,int fa,int k){
	sz[u]=1;
	int mx=0;
	for(int i=head[u];i;i=last[i]){
		if(to[i]==fa||vis[to[i]]) continue;
		get_rt(to[i],u,k),mx=max(mx,sz[to[i]]);
		sz[u]+=sz[to[i]];
	}
	mx=max(mx,k-sz[u]);
	if(mx<mn) mn=mx,pos=u;
}
inline void func(int u,int fa,ll ha){
	dep[u]=dep[fa]+1,mx=max(mx,dep[u]);
	ha=(base*ha+ch[u])%mod;
	if(ha==f[dep[u]]){
		int k=m-dep[u]%m;
		if(s[m-k]==ch[pos]) ans+=dp_[k-1],ans%=mod;
		cnt.push({0,dep[u]%m});
	}
	if(ha==f_[dep[u]]){
		int k=m-dep[u]%m;
		if(s[k-1]==ch[pos]) ans+=dp[k-1],ans%=mod;
		cnt.push({1,dep[u]%m});
	}
	for(int i=head[u];i;i=last[i]){
		if(to[i]!=fa&&!vis[to[i]]) func(to[i],u,ha);
	}
}
inline void dfs(int u,int k){
	mn=inf,get_rt(u,0,k),u=pos;
	dep[u]=0,mx=0,dp[0]=dp_[0]=1,vis[u]=1;
	for(int i=head[u];i;i=last[i]){
		if(vis[to[i]]) continue;
		func(to[i],u,0);
		while(!cnt.empty()){
			if(!cnt.top().first) dp[cnt.top().second]++;
			else dp_[cnt.top().second]++;
			cnt.pop();
		}
	}
	for(int i=0;i<=mx;i++) dp[i]=dp_[i]=0;
	for(int i=head[u];i;i=last[i]){
		if(!vis[to[i]]) dfs(to[i],sz[to[i]]);
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	mi[0]=1;
	for(int i=1;i<N;i++) mi[i]=(mi[i-1]*base)%mod;
	cin>>T;
	while(T--){
		cin>>n>>m;
		for(int i=1;i<=n;i++) cin>>ch[i];
		for(int i=1;i<n;i++){
			cin>>u>>v,add(u,v),add(v,u);
		}
		cin>>s;
		for(int i=1;i<=n;i++){
			f[i]=(f[i-1]+mi[i-1]*s[(i-1)%m])%mod;
		}
		for(int i=1;i<=n;i++){
			f_[i]=(f_[i-1]+mi[i-1]*s[((m-i)%m+m)%m])%mod;
		}
		dfs(1,n);
		cout<<ans<<'\n',ans=0;
		for(int i=1;i<=n;i++) vis[i]=f[i]=f_[i]=head[i]=0;
		for(int i=1;i<=idx;i++) to[i]=last[i]=0;
		idx=0;
	}
	return 0;
}
```
