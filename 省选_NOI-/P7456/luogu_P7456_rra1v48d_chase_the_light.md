哇哦这是一道香香软软的 AC 自动机题。

首先可以想到，用 $dp_i$ 表示前 $i$ 位被覆盖所需要的最小价值。接下来可以想到一个很显然的转移方程式，令 $dp_i=\min(dp_j)+1$，其中 $i-k\le j\le i-1$，$k$ 表示以第 $i$ 位的字母为结尾中最长的单词的长度。可以在建 AC 自动机时维护，令 $len_u$ 表示节点 $u$ 对应的最长单词长度，那么我们接下来只需要维护当 $1 \sim i-1$ 都被处理好时，$dp_i$ 的取值，显然，用线段树维护即可。

代码如下。

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
const int N=3e5+5,inf=0x3f3f3f3f;
int n,tr[N][30],cnt,fail[N],len[N],dp[N],siz;
string T;
void insert(string s){
	int u=0,x,sl=s.size();
	for(int i=0;i<sl;i++){
		x=s[i]-'a';
		if(!tr[u][x]) tr[u][x]=++cnt;
		u=tr[u][x];
	}
	len[u]=max(len[u],sl);
}
void bfs(){
	queue<int> q;
	for(int i=0;i<26;i++) if(tr[0][i]) q.push(tr[0][i]);
	while(q.size()){
		int u=q.front();q.pop();
		len[u]=max(len[u],len[fail[u]]);
		for(int i=0;i<26;i++){
			int x=tr[u][i];
			if(x) q.push(x),fail[x]=tr[fail[u]][i];
			else tr[u][i]=tr[fail[u]][i];
		}
	}
}
struct node{
	int l,r,mi;
}g[N<<2];
#define ls p<<1
#define rs p<<1|1
void build(int p,int l,int r){
	g[p].l=l,g[p].r=r;g[p].mi=inf;
	if(l==r) return ;
	int mid=(l+r)>>1;
	build(ls,l,mid);
	build(rs,mid+1,r);
}
void change(int p,int x,int k){
	if(g[p].l==g[p].r){g[p].mi=k;return ;}
	int mid=(g[p].l+g[p].r)>>1;
	if(x<=mid) change(ls,x,k);
	else change(rs,x,k);
	g[p].mi=min(g[ls].mi,g[rs].mi);
}
int query(int p,int l,int r){
	if(l>r) return inf;
	if(l<=g[p].l&&r>=g[p].r) return g[p].mi;
	int mid=(g[p].l+g[p].r)>>1,ret=inf;
	if(l<=mid) ret=min(ret,query(ls,l,r));
	if(r>mid) ret=min(ret,query(rs,l,r));
	return ret;
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>T;
	for(int i=1;i<=n;i++){
		string s;
		cin>>s;insert(s);
	}
	bfs();siz=T.size();
	int u=0;
	dp[0]=0;
	build(1,0,siz);
	change(1,0,0);
	for(int i=1;i<=siz;i++){
		int x=T[i-1]-'a';
		u=tr[u][x];
		dp[i]=query(1,max(0,i-len[u]),i-1)+1;
		change(1,i,dp[i]);
	}
	if(dp[siz]>=inf) cout<<-1;
	else cout<<dp[siz];
	return 0;
}
```
