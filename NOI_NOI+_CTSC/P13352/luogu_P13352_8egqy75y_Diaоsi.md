[腊肠披萨](https://qoj.ac/contest/1692/problem/8753)

场上过了，记录一下。

枚举每个提供后缀的字符串，尝试找到能与该后缀匹配的前缀个数。

发现这个过程很像在 AC 自动机上跳 $\mathrm{fail}$ 指针。设 $u$ 为 Trie 上节点，$\mathrm{fail}[u]$ 对应的节点就是能与 $u$ 对应字符串的后缀匹配的最长前缀在 Trie 上对应的节点。

显然，能与 $u$ 匹配的字符串就是 $\mathrm{fail}[u]$ 子树中的所有串，还有 $\mathrm{fail}[\mathrm{fail}[u]]$ 对应的子树，以此类推不断跳 $\mathrm{fail}$ 然后对子树求和。

但是这样仍然存在一个问题，就是一个串可以有多个前缀与 $u$ 的后缀匹配：

```
aaabaaabccc
dddaaabaaab
```

在上面这个例子中，能产生的公共段有 ```aaabaaab``` 和 ```aaab```。这样贡献会算重，我们只需要 ```aaabaaab```。

还是考虑跳 $\mathrm{fail}$ 的过程，跳到 $\mathrm{fail}[u]$ 并计算完贡献后，$\mathrm{fail}[u]$ 子树中的字符串就不会再对 $u$ 产生贡献了，$\mathrm{fail}[\mathrm{fail}[u]]$ 等同理。把 Trie 丢到 DFS 序上，整个过程其实就是区间求和 + 区间推平，线段树可以维护。

由于这题比较卡常，所以线段树需要较为精细的实现。

时间复杂度 $\mathcal{O}\big(n(|\Sigma|+\log n)\big)$。

```cpp
#pragma GCC optimize(2)
#pragma GCC optimize(3)
#include<bits/stdc++.h>
#define fi first
#define se second
#define mp make_pair
#define pb push_back
typedef long long ll;
typedef long double ld;
using namespace std;
const int N=3000010,INF=0x3f3f3f3f;
inline int max(int x,int y){return x>y?x:y;}
inline int min(int x,int y){return x<y?x:y;}
inline void swap(int &x,int &y){x^=y^=x^=y;}
int n,m,p,ans,num,cnt,f[N],d[N],id[N],sz[N],pre[N],fac[N];
int ch[N][26],tr[N][26],fail[N],e[N],tot;
string s[N];
queue<int> q;
void insert(int i){
	int p=0;
	for(char c:s[i]){
		if(!ch[p][c-'a'])ch[p][c-'a']=tr[p][c-'a']=++tot;
		d[ch[p][c-'a']]=d[p]+1;
		p=ch[p][c-'a'];
	}
	e[p]++;
}
void build(){
	for(int i=0;i<26;i++)
		if(tr[0][i])q.push(tr[0][i]);
	while(q.size()){
		int u=q.front();q.pop();
		for(int i=0;i<26;i++){
			if(tr[u][i])
				fail[tr[u][i]]=tr[fail[u]][i],q.push(tr[u][i]);
			else
				tr[u][i]=tr[fail[u]][i];
		}
	}
}
void dfs(int x){
	sz[x]=1;
	id[x]=++num;
	pre[id[x]]=e[x];
	for(int i=0;i<26;i++){
		if(!ch[x][i])continue;
		dfs(ch[x][i]);
		sz[x]+=sz[ch[x][i]];
	}
}
struct SegmentTree{
	int dat,sum,tag;
	#define dat(x) tree[x].dat
	#define sum(x) tree[x].sum
	#define tag(x) tree[x].tag
}tree[N<<2];
void pushup(int x){
	dat(x)=dat(x<<1)+dat(x<<1|1);
	sum(x)=sum(x<<1)+sum(x<<1|1);
}
void build(int x,int l,int r){
	tag(x)=-1;
	if(l==r){dat(x)=sum(x)=pre[l];return;}
	int mid=(l+r)>>1;
	build(x<<1,l,mid);
	build(x<<1|1,mid+1,r);
	pushup(x);
}
void pushdown(int x){
	if(tag(x)<0)return;
	sum(x<<1)=tag(x)*dat(x<<1);
	sum(x<<1|1)=tag(x)*dat(x<<1|1);
	tag(x<<1)=tag(x);
	tag(x<<1|1)=tag(x);
	tag(x)=-1;
}
int query(int x,int l,int r,int L,int R){
	if(!tag(x))return 0;
	if(L<=l&&r<=R){
		int val=sum(x);
		tag(x)=sum(x)=0;
		return val;
	}
	int mid=(l+r)>>1,val=0;
	pushdown(x);
	if(L<=mid)val+=query(x<<1,l,mid,L,R);
	if(R>mid)val+=query(x<<1|1,mid+1,r,L,R);
	pushup(x);
	return val;
}
int main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cin>>n>>m>>p;
	fac[0]=1;
	for(int i=1;i<N;i++)
		fac[i]=1ll*fac[i-1]*m%p;
	for(int i=1;i<=n;i++)
		cin>>s[i],insert(i);
	build();
	dfs(0);
	build(1,1,num);
	for(int i=0;i<=tot;i++){
		if(!e[i])continue;
		int val=0;
		for(int u=i;;u=fail[u]){
			val=(val+1ll*fac[d[u]]*query(1,1,num,id[u],id[u]+sz[u]-1)%p)%p;
			if(!u)break;
		}
		tag(1)=1;sum(1)=dat(1);
		ans=(ans+1ll*val*e[i]%p)%p;
	}
	cout<<ans<<'\n';
	return 0;
}
```
