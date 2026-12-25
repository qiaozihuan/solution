容易发现是二分图博弈。([模板](https://www.luogu.com.cn/problem/P4617))

按 $\operatorname{popcount}$ 奇偶分两半建二分图，根据二分图博弈结论，若初始差异模式对应点是最大匹配必选点，则 Alice 必胜。

可以先跑一次最大匹配，再断开初始差异模式对应点跑一次，若结果不等则说明必选。也可再次搜索交错树判断。时间复杂度 $O(T\,4^n)$。

Code：
```cpp
/*

		2025.9.3

  * Happy Zenith Noises *

*/
#include<bits/stdc++.h>
#define fi first
#define se second
#define pb push_back
#define RG register
using namespace std;
typedef pair<int,int>P;
const int MAXN=2005,inf=0x3f3f3f3f;
int n,m,a[MAXN],b[MAXN],S,match[MAXN];
bool ban[MAXN],vis[MAXN],ch[MAXN],ans[MAXN];
vector<int>g[MAXN];
bool dfs(int x){
	for(int i:g[x]){
		if(!vis[i]){
			vis[i]=1;
			if(!match[i]||dfs(match[i])){
				match[i]=x;
				return 1;
			}
		}
	}
	return 0;
}
void dfs2(int x){
	ans[x]=1;
	for(int i:g[x])if(match[i]&&!ans[match[i]])dfs2(match[i]);
}
void solve(){
	cin>>n>>m;S=0;memset(ban,0,sizeof(ban));memset(ch,0,sizeof(ch));memset(ans,0,sizeof(ans));memset(match,0,sizeof(match));
	for(int i=0;i<MAXN;i++)g[i].clear();
	string a,b;cin>>a>>b;
	for(int i=0;i<n;i++)S+=(1<<i)*(a[i]!=b[i]);
	int ts=__builtin_popcount(S);
	while(m--){
		string t;cin>>t;int tmp=0;
		for(int i=0;i<n;i++)tmp+=(1<<i)*(t[i]=='.');
		ban[tmp]=1;
	}
	for(int i=0;i<(1<<n);i++){
		if(ban[i]||__builtin_popcount(i)%2!=ts%2)continue;
		for(int j=0;j<(1<<n);j++){
			if(ban[j])continue;int s=0;
			for(int t=0;t<n;t++)if(((i>>t)&1)!=((j>>t)&1))s++;
			if(s!=1)continue;
			g[i+1].pb(j+1);
		}
	}
	for(int i=0;i<(1<<n);i++){
		if(__builtin_popcount(i)%2==ts%2){
			memset(vis,0,sizeof(vis));
			dfs(i+1);
		}
	}
	for(int i=0;i<=(1<<n);i++)ch[match[i]]=1;
	for(int i=0;i<(1<<n);i++)if(!ch[i+1]&&__builtin_popcount(i)%2==ts%2)dfs2(i+1);
	if(ch[S+1]&&!ans[S+1])cout<<"Alice\n";
	else cout<<"Bob\n";
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0),cout.tie(0);
	int T;cin>>T;
	while(T--)solve();
	return 0;
}
```
