# 做法：

由于字符串的长度特别长，所以考虑矩阵，这很容易想到。多个模式串匹配，需要用 AC 自动机。

考虑当前跳到了自动机上的一个点，先考虑如何判断它是否合法。如果它的子串出现了禁止字符串，它就不合法了，直接再树上打一个前缀的标记。但是禁止字符有可能有重叠，所以也要在 fail 树上在打上标记。

考虑构建转移矩阵，点 $i$ 可以转移到点 $j$，需要只满足它们都没有被打上标记即可。

提前预处理出所有 $2^k$ 的转移矩阵，来保证复杂度即可。

# 代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=105,mod=998244353,M=505;
int trie[N][26],c[N],f[N],tot,dp[N],g[N];
vector<int>e[N];
struct Q{
	ll p;
	char c;
}b[M];
bool cmp(Q x,Q y){
	return x.p<y.p;
}
struct node{
	int a[N][N];
	void clear(){
		memset(a,0,sizeof(a));
	}
}base,d[65];
node operator*(node x,node y){
	node res;
	res.clear();
	for(int i=0;i<=tot;i++){
		for(int j=0;j<=tot;j++){
			for(int k=0;k<=tot;k++){
				res.a[i][j]=(res.a[i][j]+1ll*x.a[i][k]*y.a[k][j]%mod)%mod;
			}
		}
	}
	return res;
}
void insert(string s){
	int p=0;
	for(int i=0;i<s.size();i++){
		int h=s[i]-'a';
		if(!trie[p][h]){
			trie[p][h]=++tot;
		}
		p=trie[p][h];
	}
	c[p]=1;
}
void bfs(){
	queue<int>q;
	for(int i=0;i<26;i++){
		if(trie[0][i]){
			q.push(trie[0][i]);
		}
	}
	while(!q.empty()){
		int x=q.front();
		q.pop();
		for(int i=0;i<26;i++){
			if(trie[x][i]){
				f[trie[x][i]]=trie[f[x]][i];
				q.push(trie[x][i]);
			}else{
				trie[x][i]=trie[f[x]][i];
			}
		}
	}
	for(int i=1;i<=tot;i++){
		e[f[i]].push_back(i);
	}
}
void dfs(int x,int fa){
	c[x]|=c[fa];
	for(int y:e[x]){
		dfs(y,x);
	}
}
void js(ll x){
	for(ll o=60;o>=0;o--){
		int h=(x>>o)&1;
		if(!h)continue;
		for(int i=0;i<=tot;i++){
			g[i]=dp[i];
			dp[i]=0;
		}
		for(int i=0;i<=tot;i++){
			for(int j=0;j<=tot;j++){
				dp[j]=(dp[j]+1ll*g[i]*d[o].a[i][j]%mod)%mod;
			}
		}
	}
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	ll m;
	int k,n;
	cin>>m>>k>>n;
	for(int i=1;i<=k;i++){
		cin>>b[i].p>>b[i].c;
	}
	sort(b+1,b+1+k,cmp);
	for(int i=1;i<=n;i++){
		string s;
		cin>>s;
		insert(s);
	} 
	for(int i=0;i<=tot;i++){
		if(!c[i])continue;
		for(int j=0;j<26;j++){
			if(trie[i][j]){
				c[trie[i][j]]=1;
			}
		}
	}
	bfs();
	dfs(0,0);
	for(int i=0;i<=tot;i++){
		if(c[i])continue;
		for(int j=0;j<26;j++){
			if(c[trie[i][j]])continue;
			base.a[i][trie[i][j]]++;
		}
	}
	d[0]=base;
	for(int i=1;i<=60;i++){
		d[i]=d[i-1]*d[i-1];
	}
	dp[0]=1;
	for(int i=1;i<=k;i++){
		ll len=b[i].p-b[i-1].p-1;
		js(len);
		for(int j=0;j<=tot;j++){
			g[j]=dp[j];
			dp[j]=0;
		}
		for(int j=0;j<=tot;j++){
			if(c[j])continue;
			int h=b[i].c-'a',x=trie[j][h];
			if(c[x])continue;
			dp[x]=(dp[x]+g[j])%mod;
		}
	}
	js(m-b[k].p);
	int ans=0;
	for(int i=0;i<=tot;i++){
		if(c[i])continue;
		ans=(ans+dp[i])%mod;
	}
	cout<<ans<<"\n";
	return 0;
}
```
