题意：你有 $n$ 个字符串，保证 $|s_i|\le |s_j|(i<j)$，求 $\sum\limits_{i<j} f(s_i+s_j)$，其中 $f(S)$ 表示 $S$ 的 border 数量（$S$ 本身也算一个 border）。

考察字符串基本功。记前一个串是 $A$，后一个串是 $B$，我们考虑 border 的组成，记 border 长为 $x$，我们分三类讨论：$x\le |A|,|A|<x\le |B|,|B|<x\le |A|+|B|$。

对于第一类，就是 $B$ 的一个后缀是 $A$ 的一个前缀，我们直接维护所有前后缀的哈希去匹配即可。

对于第二类，发现要满足：$A$ 是 $B$ 的一个子串并且满足这个子串后面恰好是 $B$ 的一个 border。这个就直接枚举 $B$ 的所有 border，然后要查一个前缀有多少个出现过的后缀。直接在 ACAM 上查询祖先和，维护一个子树加单点查即可。

对于第三类，发现限制挺多的，记 $L=|A|+|B|-x$，那么要满足：$A$ 有一个 $|A|-L$ 的 border，$B$ 有一个 $|B|-L$ 的 border，$A$ 长度为 $L$ 的后缀等于 $B$ 长度为 $L$ 的前缀。我们同样只维护满足 border 限制的前后缀然后去匹配即可。

总复杂度 $O(\sum |s|\log \sum |s|)$，写起来还好。

```
#include<bits/stdc++.h>
#define ull unsigned long long
#define F(i,a,b) for(int i=(a);i<=(b);i++)
#define R(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int N=1e6+5,B=131;
int n,nxt[N],son[N][26],cnt,lst[N],fail[N],dfn[N],siz[N],tot,st[N],tr[N];
ull mi[N],ans,suf[N];
string s[N];
vector<int> border[N],p[N];
void add(int x,int v){for(;x<=tot;x+=x&-x) tr[x]+=v;}
int query(int x,int r=0){for(;x;x-=x&-x) r+=tr[x];return r;}
void dfs(int u){dfn[u]=++tot,siz[u]=1;for(int v:p[u]) dfs(v),siz[u]+=siz[v];}
void get_border(){
	F(i,1,n){
		border[i].resize(s[i].size()+1);
		F(j,1,s[i].size()-1){
			int k=nxt[j];
			while(k&&s[i][j]!=s[i][k]) k=nxt[k];
			nxt[j+1]=k+(s[i][j]==s[i][k]); 
		}int k=s[i].size();while(k) border[i][k]=1,k=nxt[k];
	}
}void calcA(){
	map<ull,int> mp;
	F(i,1,n){
		ull v=0;
		R(j,s[i].size()-1,0){v=(s[i][j]-'a'+1)*mi[s[i].size()-1-j]+v;if(mp.count(v)) ans+=mp[v];}
		v=0;F(j,0,s[i].size()-1) v=v*B+(s[i][j]-'a'+1),mp[v]++; 
	}
}void calcB(){
	F(i,1,n){int u=0;for(char a:s[i]){if(!son[u][a-'a']) son[u][a-'a']=++cnt;u=son[u][a-'a'];}lst[i]=u;}
	queue<int> q;F(i,0,25)if(son[0][i]) q.push(son[0][i]);
	while(!q.empty()){
		int u=q.front();q.pop();
		F(i,0,25){
			if(son[u][i]) q.push(son[u][i]),fail[son[u][i]]=son[fail[u]][i];
			else son[u][i]=son[fail[u]][i];
		}
	}F(i,1,cnt) p[fail[i]].push_back(i);dfs(0);
	F(i,1,n){
		int u=0;F(j,0,s[i].size()-1) st[j]=u=son[u][s[i][j]-'a'];
		F(j,1,s[i].size()-1)if(border[i][j]){
			int v=st[s[i].size()-j-1];
			ans+=query(dfn[v]);
		}add(dfn[lst[i]]+siz[lst[i]],-1),add(dfn[lst[i]],1);
	}
}void calcC(){
    map<ull,int> mp;
    F(i,1,n){
    	ans+=i-1;ull v=0,L=s[i].size();
    	F(j,1,L-1){
    		v=v*B+(s[i][j-1]-'a'+1);if(!border[i][L-j]) continue;
    		if(mp.count(v)) ans+=mp[v];
		}F(j,1,L) suf[j]=mi[j-1]*(s[i][L-j]-'a'+1)+suf[j-1];
		F(j,1,L-1)if(border[i][L-j]) mp[suf[j]]++;
	}
}signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n;F(i,1,n) cin>>s[i];mi[0]=1;F(i,1,N-1) mi[i]=mi[i-1]*B;
	get_border(),calcA(),calcB(),calcC();
	return cout<<ans,0;
}
```
