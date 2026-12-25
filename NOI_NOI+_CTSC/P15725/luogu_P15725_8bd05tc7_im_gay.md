考虑将所有 $s$ 放到一棵 Trie 中，并记 $\text{siz}(u)$ 为树上 $u$ 结点的子树和（即有多少字符串包含 $u$ 对应的前缀）。显然，我们要求的就是：

> 将 $T=t_{a_1}+t_{a_2}+\dots+t_{a_k}$ 在 Trie 上尽可能匹配，设到达结点 $x$。则答案为 $\sum\limits_{v \in \text{ancestor}(x)} \text{siz}(v)$。

所以可以在树上求 $\text{siz}(x)$ 的前缀和，记作 $\text{sum}(x)$。

但是如果每轮都暴力去匹配 Trie 显然很没有前途，于是我们有更聪明的方法。

我们对 Trie 的每一层 $L$，记录这层所有前缀对应的哈希值 $S(L)$。

注意到匹配长度具有单调性，可以二分匹配长度 $L$。我们用**字符串哈希**的方式求出 $T$ 长度为 $L$ 的前缀的哈希值，并在 $S(L)$ 中查询。

这样我们的复杂度就是 $\mathcal O(\sum |s|+\sum |t|+\sum(k + \log L \log k))$，常数很小足以通过。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;

const ll m1=1e9+7,m2=1e9+9,b1=313,b2=317;
const int N=200005;
int n,m,q,k,maxd,len[N];
vector<ll>ph1[N],ph2[N];
ll pB1[N],pB2[N];

struct Hash{
	ll h1,h2;
	bool operator<(const Hash&rhs)const{
		return h1==rhs.h1?h2<rhs.h2:h1<rhs.h1;
	}
	bool operator==(const Hash&rhs)const{
		return h1==rhs.h1&&h2==rhs.h2;
	}
};
vector< pair<Hash,ll> >pref;

struct trie{
	int cnt,ch[N][26],sz[N];
	ll sum[N];
	void insert(const string&s){
		int cur=0;
		for(char c:s){
			int&d=ch[cur][c-'a'];
			if(!d)d=++cnt;
			cur=d;
			sz[cur]++;
		}
	}
	void dfs(int u,ll h1,ll h2,ll S){
		if(u>0){
			sum[u]=S+sz[u];
			pref.push_back({{h1,h2},sum[u]});
		}
		for(int c=0;c<26;c++)if(ch[u][c]){
			int v=ch[u][c];
			ll nh1=(h1*b1+c+1)%m1;
			ll nh2=(h2*b2+c+1)%m2;
			dfs(v,nh1,nh2,u==0?0:sum[u]);
		}
	}
}T;

int main(){
	cin.tie(0)->sync_with_stdio(false);
	pB1[0]=pB2[0]=1;
	for(int i=1;i<N;i++){
		pB1[i]=pB1[i-1]*b1%m1;
		pB2[i]=pB2[i-1]*b2%m2;
	}
	cin>>n;
	string s;
	for(int i=1;i<=n;i++){
		cin>>s;
		T.insert(s);
		maxd=max(maxd,(int)s.size());
	}
	T.dfs(0,0,0,0);
	sort(pref.begin(),pref.end());
	cin>>m;
	for(int i=1;i<=m;i++){
		cin>>s;
		len[i]=s.size();
		ph1[i].assign(len[i]+1,0);
		ph2[i].assign(len[i]+1,0);
		for(int j=0;j<len[i];j++){
			int c=s[j]-'a'+1;
			ph1[i][j+1]=(ph1[i][j]*b1+c)%m1;
			ph2[i][j+1]=(ph2[i][j]*b2+c)%m2;
		}
	}
	cin>>q;
	while(q--){
		cin>>k;
		vector<int>a(k+1);
		vector<ll>L(k+1,0),H1(k+1,0),H2(k+1,0);
		for(int i=1,x;i<=k;i++){
			cin>>a[i];x=a[i];
			L[i]=L[i-1]+len[x];
			ll h1t=ph1[x].back();
			ll h2t=ph2[x].back();
			H1[i]=(H1[i-1]*pB1[len[x]]%m1+h1t)%m1;
			H2[i]=(H2[i-1]*pB2[len[x]]%m2+h2t)%m2; 
		}
		ll l=1,r=min((ll)maxd,L[k]),ans=0;
		while(l<=r){
			ll mid=l+r>>1;
			int p=lower_bound(L.begin(),L.end(),mid)-L.begin();
			ll res=mid-L[p-1];
			ll h1r=ph1[a[p]][res];
			ll h2r=ph2[a[p]][res];
			ll ch1=(H1[p-1]*pB1[res]%m1+h1r)%m1;
			ll ch2=(H2[p-1]*pB2[res]%m2+h2r)%m2;
			Hash tgt={ch1,ch2};
			auto it=lower_bound(pref.begin(),pref.end(),make_pair(tgt,-1ll));
			if(it!=pref.end()&&it->first==tgt)
				ans=it->second,l=mid+1;
			else r=mid-1;
		}
		cout<<ans<<'\n';
	}
}
```
