提供一个线段树合并的做法。比较卡空间但是自认为比较无脑，只要套板子就好了。

题意的覆盖就是说如果模板串是 `A*B`  那么所有形如 `A...B` 的单词都是合法的。其中 `A`，`B` 都可以是空串。

显然建 trie 然后根据前缀把 `A` 的匹配匹完，剩下的问题就变为求这个子树中有多少后缀为 `B`。

把后缀用哈希表示，后缀对应的哈希值挂在后缀对应的 trie 节点上。询问变成问一棵子树中一个数的出现次数。

发现每插入一个长度为 $m$ 的串就会增加 $m+1$ 个后缀，所以后缀个数和总字符数阶级是相同的。那么考虑对 trie 存的哈希值离线之后线段树合并统计答案。

因为哈希后值域太大空间会爆炸，我们考虑提前统计只有哪些后缀是我们关注的，这个个数不超过 $10^5$，然后只把这些后缀对应的哈希编号，插入到线段树里面。

复杂度大概是 $O(\sum |s|\log n)$？反正是这个级别大差不差。

代码挺丑。因为换了许多次模数和 base 总是被卡所以一怒之下换成了双哈希，所以代码可读性不是很高？慎读。

```cpp
#include <bits/stdc++.h>
//#define lint __int128
//#define int long long
#define fi first
#define se second
#define pb push_back
#define vec vector
#define Il inline
#define Rg register
#define Ri Rg int
#define IT ::iterator
#define p_que priority_queue

using namespace std;
typedef long long ll;
typedef double db;
typedef pair<int,int> pii;
typedef pair<ll,ll> pll;
const int N=1e5,M=3e6,ba=41,mod1=1e9+7,mod2=1e9+9;
const db eps=1e-9,pi=acos(-1.0);

int n,Q,iq=0,ans[N+5],qv[M+5],iv=0;
pll ha[N+5],hs[M+5],pw[M+5];
int tr[M+5][26],ti=0;
int si=0,rt[M+5],sm[M*18+5],ls[M*18+5],rs[M*18+5];
string as[N+5],bs[N+5];
map<pll,int>mp;
vec<pii>v[N+5];

Il void add(int ps,int l,int r,int &p){
	if(!p)p=++si;sm[p]++;if(l==r)return;
	int mid=(l+r)>>1;
	if(ps<=mid)add(ps,l,mid,ls[p]);
	else add(ps,mid+1,r,rs[p]);
	return;
}

Il int merge(int x,int y){
	if(!x||!y)return x|y;
	if(!ls[x]&&!rs[x]&&!ls[y]&&!rs[y]){sm[x]+=sm[y];return x;}
	ls[x]=merge(ls[x],ls[y]);rs[x]=merge(rs[x],rs[y]);
	sm[x]=sm[ls[x]]+sm[rs[x]];
	return x;
}

Il int qps(int ps,int l,int r,int p){
	if(!p)return 0;
	if(l==r)return sm[p];
	int mid=(l+r)>>1;
	if(ps<=mid)return qps(ps,l,mid,ls[p]);
	return qps(ps,mid+1,r,rs[p]);
}

Il void ins(string s){
	int m=s.size(),p=0;
	for(Ri i=0;i<m;i++)hs[i+1]={(hs[i].fi*ba%mod1+s[i]-'a'+1)%mod1,(hs[i].se*ba%mod2+s[i]-'a'+1)%mod2};
	for(Ri i=0;i<m;i++){
		int c=s[i]-'a';if(!tr[p][c])tr[p][c]=++ti;
		p=tr[p][c];pll ah={(hs[m].fi-hs[i].fi*pw[m-i].fi%mod1+mod1)%mod1,(hs[m].se-hs[i].se*pw[m-i].se%mod2+mod2)%mod2};
		if(mp.count(ah))add(mp[ah],1,iq,rt[p]);
	}
	add(mp[{0,0}],1,iq,rt[p]);
	return;
}

Il void qur(string s,int is){
	int p=0,m=s.size();
	for(Ri i=0;i<m;i++){
		if(s[i]=='*'){
			if(!qv[p])qv[p]=++iv;
			v[qv[p]].pb({mp[ha[is]],is});
			break;
		}
		int c=s[i]-'a';if(!tr[p][c])return;p=tr[p][c];
	}
	return;
}

Il void uni(int p){//从下往上合并子树
	int trt=0;
	for(Ri i=0;i<26;i++)if(tr[p][i])uni(tr[p][i]),trt=merge(trt,rt[tr[p][i]]);
	for(Rg pii i:v[qv[p]])if(i.fi^1)ans[i.se]=qps(i.fi,1,iq,trt);//统计子树时根算作前缀所以除了空后缀都不能统计到根
	rt[p]=merge(rt[p],trt);
	for(Rg pii i:v[qv[p]])if(i.fi==1)ans[i.se]=qps(i.fi,1,iq,rt[p]);
	return;
}

signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	mp[{0,0}]=++iq;pw[0]={1,1};for(Ri i=1;i<=M;i++)pw[i].fi=pw[i-1].fi*ba%mod1,pw[i].se=pw[i-1].se*ba%mod2;
	cin>>n>>Q;for(Ri i=1;i<=n;i++)cin>>as[i];
	for(Ri i=1;i<=Q;i++){
		cin>>bs[i];bool os=0;
		for(Ri j=0;j<bs[i].size();j++){
			if(bs[i][j]=='*')os=1;
			else if(os)ha[i]={(ha[i].fi*ba%mod1+bs[i][j]-'a'+1)%mod1,(ha[i].se*ba%mod2+bs[i][j]-'a'+1)%mod2};
		}
		if(!mp.count(ha[i]))mp[ha[i]]=++iq;
	}
	for(Ri i=1;i<=n;i++)ins(as[i]);
	for(Ri i=1;i<=Q;i++)qur(bs[i],i);
	uni(0);for(Ri i=1;i<=Q;i++)cout<<ans[i]<<'\n';
	return 0;
}
```
