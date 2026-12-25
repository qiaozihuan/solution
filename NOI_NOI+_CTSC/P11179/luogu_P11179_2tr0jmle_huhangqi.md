一个稍微有点无脑的 AC 自动机做法。

我们考虑一个点为末端点时可以匹配哪些节点。

发现如果直接做，常规做法应该是从这个点向父亲跳，然后和一个反方向的 trie 树进行匹配，并且记录下途中经过了哪些对应的规格。

但是还有一个更加高级实则没什么用的方法就是直接按照 AC 自动机来做，同时递归树的时候在 AC 自动机上递归对应节点。

然后找到对应字符串，只需要跳 $fail$ 指针即可完成匹配。

然后就是常规的 dp 思路了。

设 $dp_{i,j}$ 表示目前在 $i$ 这个点上，向上匹配了 $j$ 个的情况。

进行 $O(n^2)$ 的单次合并即可完成转移。

对于方案，可以先得到每个是由哪两个对应的值合成，然后转移到 vector 中进行储存。

在 AC 自动机上跳 fail 指针找到有多少匹配的字符串，转移即可。

最终时间复杂度是 $O(n^3)$ 的。

代码：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int read(){
	char c=getchar();int x=0;bool f=0;
	while(c>'9'||c<'0'){
		if(c=='-')f=1;
		c=getchar();
	}
	while(c>='0'&&c<='9')x=(x<<3)+(x<<1)+(c^48),c=getchar();
	if(f)return -x;
	return x;
}
bool first;
int n,m,t,fa[505];
vector<pair<int,int>> e[505];
char s[1000005];
int calcfa(int x,int k){
	for(int i=1;i<=k;i++)x=fa[x];
	return x;
}
struct P{
	int s,t,id;
};
struct AC{
	int c[1000005],dep[1000005],fail[1000005],son[1000005][26],na[1000005],id,dp[505][505],g[505],pre1[505][505],pre2[505][505];
	vector<P> v[505][505],v2[505];
	AC(){
		memset(dp,0x3f,sizeof(dp));
	}
	void insert(int v,int x){
		int p=0,len=strlen(s+1);
		for(int i=1;i<=len;i++){
			if(!son[p][s[i]-'a'])son[p][s[i]-'a']=++id;
			p=son[p][s[i]-'a'];
		}
		if(!c[p])c[p]=v,na[p]=x;
		else if(v<c[p]){
			c[p]=v;
			na[p]=x;
		}
		dep[p]=len;
	}
	void build(){
		queue<int> q;
		for(int i=0;i<26;i++)if(son[0][i])q.push(son[0][i]);
		while(!q.empty()){
			int u=q.front();
			q.pop();
			for(int i=0;i<26;i++){
				if(son[u][i]){
					fail[son[u][i]]=son[fail[u]][i];
					q.push(son[u][i]);
				}
				else son[u][i]=son[fail[u]][i];
			}
		}
	}
	void dfs(int p,int u){
		dp[p][0]=0;
		for(auto tmp:e[p]){
			int i=tmp.first;
			dfs(i,son[u][tmp.second]);
			for(int j=0;j<=n;j++)g[j]=1e16,v2[j].clear(),pre1[p][j]=pre2[p][j]=0;
			for(int j=0;j<=n;j++){
				if(dp[p][j]>=1e16)continue;
				for(int k=1;k<=n;k++){
					if(dp[i][k]>=1e16)continue;
					if(dp[i][k]+dp[p][j]<g[max(j,k-1)]){
						g[max(j,k-1)]=dp[i][k]+dp[p][j];
						pre1[p][max(j,k-1)]=k;
						pre2[p][max(j,k-1)]=j;
					}
				}
			}
			for(int j=0;j<=n;j++){
				dp[p][j]=g[j];
				if(pre1[p][j]){
					for(P k:v[i][pre1[p][j]])v2[j].push_back(k);
					for(P k:v[p][pre2[p][j]])v2[j].push_back(k);
				}
			}
			for(int j=0;j<=n;j++)v[p][j]=v2[j];
		}
		for(int i=u;i;i=fail[i]){
			if(!c[i])continue;
			int mi=1e16,w=0;
			for(int j=0;j<dep[i];j++)if(mi>dp[p][j]+c[i])mi=dp[p][j]+c[i],w=j;
			if(mi<dp[p][dep[i]]){
				dp[p][dep[i]]=mi;
				v[p][dep[i]].clear();
				for(P j:v[p][w])v[p][dep[i]].push_back(j);
				v[p][dep[i]].push_back({calcfa(p,dep[i]),p,na[i]});
			}
		}
	}
	void solve(){
		dfs(1,0);
		int ans=1e16;
		ans=min(ans,dp[1][0]);
		if(ans==1e16){
			cout<<-1;
			return;
		}
		cout<<ans<<endl;
		if(t==1){
			cout<<v[1][0].size()<<endl;
			for(P tmp:v[1][0])printf("%lld %lld %lld\n",tmp.s,tmp.t,tmp.id);
		}
	}
}ac;
bool second;
char w[10];
signed main(){
	n=read(),m=read(),t=read();
	for(int i=2,f;i<=n;i++){
		f=read(),scanf("%s",w);
		e[f].push_back({i,w[0]-'a'});
		fa[i]=f;
	}
	for(int i=1,v;i<=m;i++){
		v=read(),scanf("%s",s+1);
		int len=strlen(s+1);
		if(len>n)continue;
		ac.insert(v,i);
	}
	ac.build();
	ac.solve();
	return 0;
}

``````
