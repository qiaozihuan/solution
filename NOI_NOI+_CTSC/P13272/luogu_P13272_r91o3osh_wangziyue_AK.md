考虑找一个刻画操作的形式（建议在纸上画一画），每次操作会把相邻的两个中的一个变成 $0$，此时另一个只能往另一个方向继续操作，此时我们称在序列上出现了一个由小的数指向大的数的箭头。显然，此时不会出现一个数同时成为两个箭尾，因为箭尾会变成 $0$。但会有大量数先和前一个数操作，然后再和后一个数操作，然后变成 $0$，此时我们发现在序列上出现了两个连续的相同方向箭头。我们直接把连续的相邻箭头合并，后文的箭头都指合并后的箭头。

为了后文叙述没有歧义，我们先来严格定义一下箭头，右箭头为依次从左到右操作，且每次操作时左边的数小于等于右边的数（注意不是原数小于），被操作成 $0$。然后箭尖此时可能还存在非 $0$ 数。左箭头同理。

然后此时预处理每个区间能否作为左箭头，作为左箭头时的权值，作为左箭头后箭尖会减去的数，右箭头同理。转移看起来直接枚举新加一个左箭头或右箭头或空一格即可。

但是有一个问题，对于中间的数很大时，它可能成为两个箭头的箭尖。那么此时的条件就是两个箭尖减去的数之和小于等于这个数，对于这个形如 $\max_{d_x+d_y\le a_i}w_x+w_y$ 的问题，常做数据结构的人第一反应一定是枚举 $x$ 后树状数组查 $y$。然后细想一下发现树状数组还要先离散化，非常不优，不如直接排序后做双指针。

所以我们对于这类转移直接对于每个点找出以它为箭尖的左箭头和右箭头，排序后做双指针即可完成这类转移。复杂度 $O(n^2\log{n})$，只有排序，常数很小。

对于第二种询问，发现如果对于一个已经变成 $0$ 的数继续操作等于没操作，此时我们会计数两遍，所以把箭头的定义加一条中途没有一次操作把箭身两个数同时转为 $0$，因为这样下一个数和下下个数的操作就等于没有操作。此时我们发现对于 $x$ $x$ 这种两个相邻的数相同的会出现两次，所以我们认定只有右箭头箭尖可以为 $0$，并且两个箭尖重合的判定条件要去掉等号（因为此时可以把左箭头最后一步改为右箭头延长一）。

常数较小的写法是把合法箭头预处理后存下来，转移时重新找常数巨大无法通过。第一种写法实测最大点 $1.6$ 秒。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef pair<int,int> pii;
typedef pair<int,ll> pil;
#define fi first
#define se second
typedef double db;
#define pb push_back
#define eb emplace_back
#define bcnt __builtin_popcount
#define TS printf("!!!tiaoshi\n")
const int INF=1e9+7;
const ll inf=1e15+7;
const int N=5005;
const int mod=1e9+7;
struct mint{
	//......
};
#define cmx(A,B) A=max(A,B) 
int n,m,tid,a[N],b[N],c[N];
struct node{
	int fr,k;ll w;mint w2;
	inline bool operator <(const node &b) const{
		return k<b.k;
	}
};
vector<node> f[N];
vector<node> g[N];
//f表示右箭头，g表示左箭头 
ll dp[N];
mint dp2[N];
void sol(){
	scanf("%d",&n);
	for(int i=1;i<=n;i++) scanf("%d",&a[i]);
	for(int i=1;i<=n;i++) scanf("%d",&b[i]);
	for(int i=1;i<=n;i++) scanf("%d",&c[i]);
	for(int i=1;i<=n;i++) f[i].clear(),g[i].clear();
	for(int i=1;i<=n+1;i++) dp[i]=-inf,dp2[i]=0;
	dp[0]=0,dp2[0]=1;
	for(int i=1;i<=n;i++){
		int k=a[i];ll w=0;mint w2=1;
		for(int j=i+1;j<=n;j++){
			if(k>a[j]) break;
			w+=b[j-1],w2*=c[j-1],f[j].pb({i,k,w,w2}),k=a[j]-k;
			if(k==0) break;
		}
	}
	for(int i=2;i<=n;i++){
		int k=a[i];ll w=0;mint w2=1;
		for(int j=i-1;j;j--){
			if(k>=a[j]) break;
			w+=b[j+1],w2*=c[j+1],g[j].pb({i,k,w,w2}),k=a[j]-k;
		}
	}
	for(int i=1;i<=n;i++){
		cmx(dp[i],dp[i-1]),dp2[i]+=dp2[i-1];
		sort(f[i].begin(),f[i].end()),sort(g[i].begin(),g[i].end());
		reverse(g[i].begin(),g[i].end());
		int j=0,sz=f[i].size();
		ll mx=-inf;mint sum=0;
		for(node v:g[i]){
			while(j<sz&&v.k+f[i][j].k<a[i]){
				node u=f[i][j];j++;
				mx=max(mx,dp[u.fr-1]+u.w),sum+=dp2[u.fr-1]*u.w2;
			}
			cmx(dp[v.fr],mx+v.w);
			dp2[v.fr]+=sum*v.w2;
		}
		for(node it:f[i]){
			cmx(dp[i],dp[it.fr-1]+it.w+(it.k==a[i]?b[i]:0));
			dp2[i]+=dp2[it.fr-1]*it.w2*(it.k==a[i]?c[i]:1);
		}
		for(node it:g[i]){
			cmx(dp[it.fr],dp[i-1]+it.w);
			dp2[it.fr]+=dp2[i-1]*it.w2;
		}
	}
	printf("%lld %d\n",dp[n],dp2[n].x);
}
int main(){
	int T=1;
	scanf("%d%d",&tid,&T);
	while(T--) sol();

	return 0;
}
```
