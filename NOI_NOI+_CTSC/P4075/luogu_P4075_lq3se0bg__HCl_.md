蒟蒻刚学点分治，不自量力地来写一写自己对这题的理解。

黑色对我确实有些困难，因此代码有~~参考借鉴~~成分。

~~被多测没清空卡了半个多小时~~。

# P4075 题解

**题意简述**

给定一棵树，每个节点上都标有一个字符。给定一个模式串 $S$，求出有多少对有序二元组 $(u,v)$ 满足 $u$ 到 $v$ 的简单路径组成的字符串，是由 $S$ 重复若干次生成的。

**思路引导**

对于树上的路径问题，很容易想到用点分治解决。

我们来考虑怎么处理经过子树根节点的合法路径数量。

对于模式串的处理，我们预处理出它的前缀 $pre_i$ 和后缀 $suf_i$。

对于每一棵子树，我们处理出每个节点到根节点路径的字符串，然后比对是否是从根节点出发的前缀/后缀，并记录下来。

那么经过根节点的合法路径，可以拆成从根节点出发的前缀和后缀，而且得是正好接起来的。我们可以用 $cnt_{i,0}$ 来记录，对应到模式串上 $pre_i$ 的路径数量;用 $cnt_{i,1}$ 来记录，对应到模式串上 $suf_i$ 的路径数量。然后用 $Sum_i$ 记录 $cnt_i$ 的和。

答案可以在寻路时顺带着统计了。如果当前路径与 $pre_w$ 相等时，答案加上 $Sum_{-w,1}$，也就是统计上和当前路径匹配的后缀。与 $suf_w$ 匹配同理。注意上面的下标都是在模 $m$ 意义下的。

然而直接在数组里存字符串显然是存不下的，所以用字符串 Hash 来存储。

**代码**

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=200000;
const int base=28,MOD=1000000007;
int n,m;
int dp[N+5],siz[N+5],dep[N+5],vis[N+5];
int sum,RT,ans;
int s[N+5],nd[N+5],pre[N+5],suf[N+5],Sum[N+5][2],cnt[N+5][2];
vector<int> e[N+5];
void getRoot(int x,int fa)//查找重心 
	dp[x]=0,siz[x]=1;
	for(auto y:e[x]){
		if(y==fa||vis[y])continue;
		getRoot(y,x);
		siz[x]+=siz[y];
		dp[x]=max(dp[x],siz[y]);
	}
	dp[x]=max(dp[x],sum-siz[x]);
	if(dp[x]<dp[RT])RT=x;
}
void getPath(int x,int fa,int w,int cur){//遍历路径+答案统计 
	cur=(base*cur%MOD+nd[x])%MOD;
	dep[x]=w;//w 是根节点到 x 的距离 
	if(cur==pre[w])
		cnt[(w-1)%m+1][0]++,ans+=Sum[m-(w-1)%m][1];//注意取模意义下的处理 
	if(cur==suf[w])
		cnt[(w-1)%m+1][1]++,ans+=Sum[m-(w-1)%m][0];
	for(auto y:e[x]){
		if(y==fa||vis[y])continue;
		getPath(y,x,w+1,cur);
		dep[x]=max(dep[x],dep[y]);//这里 dep 存的时 x 能走到的最深的深度 
	}
}
void work(int x){
	int cl=0;//最后要还原多少个 
	Sum[1][0]=Sum[1][1]=1;
	for(auto y:e[x]){
		if(vis[y])continue;
		getPath(y,x,2,nd[x]);
		int DEP=min(dep[y],m);
		cl=max(cl,DEP);
		for(int i=1;i<=DEP;++i){
			Sum[i][0]+=cnt[i][0];
			Sum[i][1]+=cnt[i][1];
			cnt[i][0]=cnt[i][1]=0;
		}
	}
	for(int i=1;i<=cl;++i)Sum[i][0]=Sum[i][1]=0;
}
void solve(int x){ 
	vis[x]=1;
	work(x);
	for(auto y:e[x]){
		if(vis[y])continue;
		dp[0]=n,sum=siz[y],RT=0;
		getRoot(y,x);
		solve(RT);
	}
	vis[x]=0;
}
void doit(){
	ans=0;
	scanf("%lld%lld",&n,&m);
	string tmp;cin>>tmp;
	for(int i=0;i<n;++i)nd[i+1]=tmp[i]-'A';
	for(int i=1;i<=n;++i)e[i].clear();
	for(int i=1;i<n;++i){
		int u,v;
		scanf("%lld%lld",&u,&v);
		e[u].push_back(v);
		e[v].push_back(u);
	}
	cin>>tmp;
	for(int i=0;i<m;++i)s[i+1]=tmp[i]-'A';
	int cur=1;
	for(int i=1;i<=n;++i){//预处理出前缀与后缀 
		pre[i]=(pre[i-1]+cur*s[(i-1)%m+1]%MOD)%MOD;
		suf[i]=(suf[i-1]+cur*s[m-(i-1)%m]%MOD)%MOD;
		cur=base*cur%MOD;
	}
	dp[0]=n,sum=n,RT=0;
	getRoot(1,0);
	solve(RT);
	cout<<ans<<"\n";
}
signed main(){
	int T;
	cin>>T;
	while(T--)doit();
}
```
