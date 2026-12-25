## 题目大意

你需要维护一个集合，满足两个操作：从过去的版本中加入一个字符串，或是查询过去的版本中的集合内的字符串在当前字符串中出现的总次数。

## 题目分析

众所周知，可持久化加上不强制在线等于啥也没有。

所以，我们可以直接按照编号建立操作树，在操作树上进行 dfs。题目变成了支持加入或者删除一个字符串和多模匹配，也就变成了 AC 自动机的板子题。即进行 fail 树上单点加和单点到根路径的查询，树链剖分即可。当然也可以差分转成子树加和单点查询。维护 dfs 序并使用树状数组即可，复杂度均为线性对数。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define L xd[x].l
#define R xd[x].r
#define mid (l+r>>1LL)
#define lc L,l,mid
#define rc R,mid+1,r
#define Root 1,1,n
#define OK l>=Ll&&r<=Rr
#define rep(x,y,z) for(int x=(y);x<=(z);x++)
#define per(x,y,z) for(int x=(y);x>=(z);x--)
#define pb push_back
#define ull unsigned ll
#define e(x) for(int i=h[x],y=to[i];i;i=nxt[i],y=to[i])
#define E(x) for(auto y:p[x])
#define Pi pair<int,int>
#define ui unsigned ll
inline int read(){int s=0,w=1;char c=getchar();while(c<48||c>57) {if(c=='-') w=-1;c=getchar();}while(c>=48&&c<=57) s=(s<<1)+(s<<3)+c-48,c=getchar();return s*w;}
inline void pf(ll x){if(x<0) putchar('-'),x=-x;if(x>9)pf(x/10);putchar(x%10+48);}
const int N =5e5+5,M=1e6+5,inf=(1LL<<31)-1;
const ll llf=1e18,mod=1e8+7,bas=131;
const ui base=13331;
using namespace std;
int n=read(),cnt,Id[N];
struct node{
	int son[26],fail,end;
}trie[M];
struct nod{
	int opt;
	string s;
}q[N]; 
vector<int>p[N]; 
inline void insert(string s,int id){
	int len=s.length(),now=0;
	rep(i,0,len-1){
		int k=s[i]-'a';
		if(!trie[now].son[k])trie[now].son[k]=++cnt;
		now=trie[now].son[k];
	}
	Id[id]=now;
}
int dfn[M],h[M],to[M],nxt[M],tot,Time,siz[M];
ll out[N];
inline void add(int a,int b){
	to[++tot]=b,nxt[tot]=h[a],h[a]=tot;
}
inline void dfs(int x){
	dfn[x]=++Time,siz[x]=1;
	e(x)dfs(y),siz[x]+=siz[y];
}
int t[M];
inline void ad(int x,int k){
	while(x<=Time)t[x]+=k,x+=x&-x;
}
inline ll query(int x){
	ll ans=0;
	while(x)ans+=t[x],x-=x&-x; 
	return ans;
}
inline void build(){
	queue<int>q;
	rep(i,0,25)if(trie[0].son[i])q.push(trie[0].son[i]);
	while(!q.empty()){
		int x=q.front();q.pop();
		rep(i,0,25)if(trie[x].son[i])q.push(trie[x].son[i]),trie[trie[x].son[i]].fail=trie[trie[x].fail].son[i];
		else trie[x].son[i]=trie[trie[x].fail].son[i];
	}
	rep(i,1,cnt)add(trie[i].fail,i);
	dfs(0);
}
inline ll solve(string s){
	int len=s.length(),now=0;
	ll ans=0;
	rep(i,0,len-1){
		int k=s[i]-'a';
		now=trie[now].son[k];
		ans+=query(dfn[now]);
	}
	return ans;
}
inline void Dfs(int x){
	if(q[x].opt==1)ad(dfn[Id[x]],1),ad(dfn[Id[x]]+siz[Id[x]],-1);
	else if(x)out[x]=solve(q[x].s);
	E(x)Dfs(y);
	if(q[x].opt==1)ad(dfn[Id[x]],-1),ad(dfn[Id[x]]+siz[Id[x]],1);
}
int main(){
	rep(i,1,n)q[i].opt=read(),p[read()].pb(i),cin >>q[i].s;
	rep(i,1,n)if(q[i].opt==1)insert(q[i].s,i);
	build(),Dfs(0);
	rep(i,1,n)if(q[i].opt==2)pf(out[i]),putchar('\n');
	return 0;
}
```
