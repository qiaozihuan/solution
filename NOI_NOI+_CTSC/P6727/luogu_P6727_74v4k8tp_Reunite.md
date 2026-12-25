### 一
---

这个匹配等价于 $*$ 之前和之后的部分恰好为模式串的前后缀。

显然有一个建正反 Trie，然后把询问转化成前缀加后缀，然后三维数点做法，复杂度 $\log^2$，显然过不了。

但其实根本不用那么麻烦，我们把所有模式串插入 Trie，同时记录它之后的后缀，然后把询问串 $*$ 之前的部分跑一下 Trie，设最终停在点 $u$，那么 $u$ 子树内所有点都满足询问串前部是其前缀，接下来只需满足后缀。一个性质是一个固定长度的后缀对于每个串只会被统计一次，那直接存一下每个点对应后缀的哈希，就变成了子树内等于某个数的个数。

然后就很简单了，最好写的是询问离线对 $dfn$ 扫描线，显然这个查询具有可差分性，所以我们把子树内的限制转化成了前缀，只需要 map 或者是哈希表就可以做到单 $\log$ 或线性。因为字符集大小 $>\log$，所以没有啥区别。

### 二

时空复杂度均为 $O(n|\sum|)$。

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#include <vector>
#include <map>
#define mod 10000000000037
#define ll long long
using namespace std;

int n,m,tot=1,tm;
ll hs[3000005];
ll bin[3000005];
int ans[100005];
char ch[3000005];
int it[3000005];
int dfn[3000005];
int out[3000005];
int son[3000005][26];
vector <ll> h[3000005];
vector <pair <ll,int>> g[3000005];
map <ll,int> mp;

inline ll get(int l,int r){return (hs[r]-((__int128)hs[l-1])*bin[r-l+1]%mod+mod)%mod;}

inline void ins(int len){
	int u=1;
	h[1].emplace_back(get(1,len));
	for(int i=1;i<=len;i++){
		int c=ch[i]-'a';
		if(!son[u][c]) son[u][c]=++tot;
		u=son[u][c];
		h[u].emplace_back((i==len)?0:get(i+1,len));
	}
	return ;
}

inline void init(int u){
	it[dfn[u]=++tm]=u;
	for(int i=0;i<26;i++)
		if(son[u][i]) init(son[u][i]);
	out[u]=tm;
	return ;
}

int main(){
	// freopen("qwq.in","r",stdin);
	n=3000000;
	bin[0]=1;
	for(int i=1;i<=n;i++) bin[i]=bin[i-1]*137%mod;
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++){
		scanf("%s",ch+1);
		int len=strlen(ch+1);
		for(int j=1;j<=len;j++) hs[j]=(hs[j-1]*137+ch[j])%mod;
		ins(len);
	}
	init(1);
	for(int i=1;i<=m;i++){
		scanf("%s",ch+1);
		int len=strlen(ch+1),u=1,J=0;
		for(int j=1;j<=len&&ch[j]!='*';j++){
			int c=ch[j]-'a';
			if(!son[u][c]){ans[i]=-1;break;}
			J=j;
			u=son[u][c];
		}
		if(ans[i]==-1) continue;
		ll hhs=0;
		for(int j=J+2;j<=len;j++) hhs=(hhs*137+ch[j])%mod;
		g[dfn[u]-1].push_back({hhs,-i});
		g[out[u]].push_back({hhs,i});
	}
	for(int i=1;i<=tm;i++){
		for(ll v:h[it[i]]) mp[v]++;
		for(auto tmp:g[i]) ans[abs(tmp.second)]+=tmp.second/abs(tmp.second)*mp[tmp.first];
	}
	for(int i=1;i<=m;i++) printf("%d\n",max(0,ans[i]));

	return 0;
}
```
