题意相当于将每个点的连出去的边最多将其中的 $i$ 条边边权变为 $0$后使从 $1$ 为起点的所有链的边权和的最大值最小。

$\mathcal{O}(n^2\log n)$ 是显然的。

设 $deg_u$ 表示点 $u$ 儿子个数。

设 $f_u$ 表示将在 $u$ 连出去的边中，其中的 $i$ 条边的边权变为 $0$ 后，以 $u$ 为起点的所有链的边权和的最大值的最小值。

转移是简单的，设 $S=\{f_v+w(u,v)|v\in son_u\}$，那么肯定是让 $S$ 中前 $i$ 大的数对应的 $w(u,v)$ 全部变为 $0$，总结一下 $f_u$ 就是 $S$ 中第 $i+1$ 大的值与 $\max_{v\in son_u}f_v$ 两者取 max 后的值。

考虑优化，注意到当 $i$ 逐渐变大时，满足 $deg_u\le i$ 的点 $u$ 连出去的边权和一定会变成 $0$，而且发现此时点 $u$ 没什么用了，相当于就是取儿子的所有 $f$ 值的 $\max$ 后上传。

考虑建出所有满足 $deg_u>i$ 的 $u$ 形成的虚树，注意到对于所有的 $i$，虚树大小的总和是 $n$，这是显然的。

此时这个虚树上由两类点组成，一类是满足 $deg_u>i$ 的点，称其为**关键点**，剩下的点称为**非关键点**。

对于非关键点来讲，其 $f$ 的转移是简单的，就是其虚树上所有儿子的 $f$ 值的 $\max$。

对于关键点来讲，首先其儿子组成包含关键点和非关键点，这些点对应 $f_v+w(u,v)$ 是好求出的，注意 $w(u,v)$ 需要通过倍增求出，因为在原树上两者可能只是祖先关系，而非父子关系。做完了吗？没有，注意到关键点在原树上可能还有一些在虚树上并未出现的儿子，这些儿子的贡献不能忽视（虽然其 $f$ 值都是 $0$，但是对应的 $w(u,v)$ 的并没有变成 $0$，也要包含在 $S$ 集合里）。

可是如果每次暴力把这些在虚树没有出现的儿子加进去，然后求 $S$ 集合的第 $i+1$ 的值，复杂度肯定爆炸了。

考虑先对每个点开一颗平衡树，将每个点连出去的边权形成的集合都丢到该点对应的平衡树里。求关键点的 $f$ 时就把在虚树上出现过的儿子对应的 $w(u,v)$ 从平衡树中删了，加入新的值，然后直接求第 $i+1$ 大即可，最后还原即可。

时间复杂度 $\mathcal{O}(n\log n)$。

实现偷了个懒，用的 pbds 中的平衡树。
```cpp
#include <cstdio>
#include <map>
#include <iostream>
#include <algorithm>
#include <bitset>
#include <queue>
#include <stack>
#include <vector>
#include <random>
#include <cstring>
#include <ctime>
#include <cmath>
#include <assert.h> 
#include <unordered_map>
#include <ext/pb_ds/assoc_container.hpp>
#include <ext/pb_ds/hash_policy.hpp>
using namespace __gnu_pbds;
using namespace std;
#define LL long long
#define pp pair<LL,int>
#define mp make_pair 
#define ull unsigned long long
namespace IO{
	const int sz=1<<22;
	char a[sz+5],b[sz+5],*p1=a,*p2=a,*t=b,p[105];
	inline char gc(){
	//	return p1==p2?(p2=(p1=a)+fread(a,1,sz,stdin),p1==p2?EOF:*p1++):*p1++;
		return getchar();
	}
	template<class T> void gi(T& x){
		x=0; int f=1;char c=gc();
		if(c=='-')f=-1;
		for(;c<'0'||c>'9';c=gc())if(c=='-')f=-1;
		for(;c>='0'&&c<='9';c=gc())
			x=x*10+(c-'0');
		x=x*f;
	}
	inline void flush(){fwrite(b,1,t-b,stdout),t=b; }
	inline void pc(char x){*t++=x; if(t-b==sz) flush(); }
	template<class T> void pi(T x,char c='\n'){
		if(x<0)pc('-'),x=-x;
		if(x==0) pc('0'); int t=0;
		for(;x;x/=10) p[++t]=x%10+'0';
		for(;t;--t) pc(p[t]); pc(c);
	}
	struct F{~F(){flush();}}f; 
}
using IO::gi;
using IO::pi;
using IO::pc;
const int mod=998244353;
inline int add(int x,int y){
	return x+y>=mod?x+y-mod:x+y;
}
inline int dec(int x,int y){
	return x-y<0?x-y+mod:x-y;
}
inline int mul(int x,int y){
	return 1ll*x*y%mod;
}
inline int qkpow(int a,int b){
	if(b<0)return 0;
	int ans=1,base=a%mod;
	while(b){
		if(b&1)ans=1ll*ans*base%mod;
		base=1ll*base*base%mod;
		b>>=1;
	}
	return ans;
}
int fac[1000005],inv[1000005],Invn[600005];
inline int binom(int n,int m){
	if(n<m||m<0)return 0;
	return 1ll*fac[n]*inv[m]%mod*inv[n-m]%mod;
}
void init_C(int n){
	fac[0]=1;
	for(int i=1;i<=n;i++)fac[i]=1ll*fac[i-1]*i%mod; 
	inv[0]=1;
	inv[n]=qkpow(fac[n],mod-2);
	for(int i=n-1;i>=1;i--)inv[i]=1ll*inv[i+1]*(i+1)%mod;
	Invn[0]=Invn[1]=1;
	for(int i=1;i<=200000;i++)Invn[i]=(LL)(mod-mod/i)*Invn[mod%i]%mod;
}
typedef tree<pp, null_type, less<pp>, rb_tree_tag, tree_order_statistics_node_update> Tree;
Tree Q[200005];
int f[400005][22],dep[200005],dew[200005];
struct node{
	int to,w;
}; 
int n,dfn[200005],cnt,son[200005],po[200005];
vector<node>G[200005];
vector<int>G2[200005]; 
int s[400005],len,len2;
LL dp[400005];
bool live[200005];
bool cmp(int x,int y){
	return dfn[x]<dfn[y];
}
bool cmp2(int x,int y){
	return son[x]>son[y];
}
inline void dfs(int u,int ff){
	dfn[u]=++cnt;
	dep[u]=dep[ff]+1;
	for(int i=0;i<=19;i++)f[u][i+1]=f[f[u][i]][i];
	for(int i=0;i<G[u].size();i++){
		int v=G[u][i].to; 
		if(v==ff)continue;
		dew[v]=G[u][i].w;
		f[v][0]=u;
		Q[u].insert(pp(G[u][i].w,v));
		dfs(v,u);
		son[u]++;
	}
}
inline int LCA(int u,int v){
	if(u==v)return u;
	if(dep[u]<dep[v])swap(u,v);
	for(int i=20;i>=0;i--){
		if(dep[f[u][i]]>=dep[v])u=f[u][i];
		if(u==v)return u;
	} 
	for(int i=20;i>=0;i--){
		if(f[u][i]!=f[v][i]){
			u=f[u][i];
			v=f[v][i];
		}
	}
	return f[u][0];
} 
inline int queryw(int u,int v){
	for(int i=20;i>=0;i--)
		if(dep[f[v][i]]>dep[u])v=f[v][i];
	return v; 
}
inline void dfs2(int u,int K){
	for(auto v:G2[u])dfs2(v,K);
	if(!live[u]){
		for(auto v:G2[u])dp[u]=max(dp[u],dp[v]);
	}else{
		dp[u]=0;
		for(auto v:G2[u]){
			int x=queryw(u,v);
			dp[u]=max(dp[u],dp[v]);
			Q[u].erase(pp(dew[x],x));
			Q[u].insert(pp(dp[v]+dew[x],x));
		}
		dp[u]=max(dp[u],(*Q[u].find_by_order(son[u]-K-1)).first);
		for(auto v:G2[u]){
			int x=queryw(u,v);
			Q[u].erase(pp(dp[v]+dew[x],x));
			Q[u].insert(pp(dew[x],x));
		}
	}
	
}
inline void solve(int x){
	if(!len){
		pi(0,' ');
		return ;
	}
	len2=len;
	for(int i=1;i<=len2;i++)s[i]=po[i];
	sort(s+1,s+len2+1,cmp);
	int L=len2;
	for(int i=2;i<=L;i++)s[++len2]=LCA(s[i-1],s[i]);
	sort(s+1,s+len2+1,cmp);
	len2=unique(s+1,s+len2+1)-s-1;
	for(int i=1;i<=len2;i++)G2[s[i]].clear(),dp[s[i]]=0;
	for(int i=2;i<=len2;i++)G2[LCA(s[i-1],s[i])].push_back(s[i]);
	dfs2(s[1],x);
	pi(dp[s[1]],' ');
}
signed main(){
	gi(n);
	for(int i=1;i<=n;i++)live[i]=1;
	for(int i=1;i<n;i++){
		int u,v,w;
		gi(u),gi(v),gi(w);
		G[u].push_back(node{v,w});
		G[v].push_back(node{u,w});
	}
	dfs(1,0);
	for(int i=1;i<=n;i++)po[i]=i;
	sort(po+1,po+n+1,cmp2);
	len=n;
	for(int i=0;i<n;i++){
		while(len>=1&&son[po[len]]==i)live[po[len]]=0,len--;
		solve(i);
	}
	return 0;
}
```
