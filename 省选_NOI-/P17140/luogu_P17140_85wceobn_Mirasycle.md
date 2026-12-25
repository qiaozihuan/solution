题目约束等价于：没有一个点被三条线段覆盖且相邻线段必须有交，于是考虑先对线段排序之后做一个 dp。

为了满足题目约束，我们需要记录两个量：最后一个被线段覆盖的点以及最后一个被两条线段同时覆盖的点。新加入的线段需要满足左端点在这两个量之间。

于是设 $dp_{i,j,k,l}$ 表示考虑了前 $i$ 条线段，$j,k$ 为两个约束量，且一共选了 $l$ 条的情况下的方案数。

转移是 $dp_{i,j,k,l}\to dp_{i+1,\max(j,r_{i+1}),\min(j,r_{i+1}),l+1}$。

```cpp
	dp[0][0][0][0]=1;
	for(int i=0;i<n;i++)
		for(int j=0;j<=m;j++){
			for(int k=0;k<=m;k++){
				for(int z=0;z<=K;z++){
					add(dp[i+1][j][k][z],dp[i][j][k][z]);
					if(j&&j<seg[i+1].fi) continue;
					if(k>=seg[i+1].fi) continue; 
					add(dp[i+1][max(j,seg[i+1].se)][min(j,seg[i+1].se)][z+1],dp[i][j][k][z]);
				}
			}
		}
```


可以发现信息多余了，我们只需要记录上一次转移过来的 $j$ 就行了，新的状态可以通过 $j'=\max(j,r_{i+1}),k'=\min(j,r_{i+1})$ 直接算出来。

```cpp
	for(int i=1;i<=n;i++)
		for(int j=0;j<=m;j++){
			for(int k=0;k<K;k++){
				for(int ii=0;ii<i;ii++){
					int jj=max(j,seg[ii].se),kk=min(j,seg[ii].se); 
					if(jj&&jj<seg[i].fi) continue;
					if(kk>=seg[i].fi) continue; 
					add(dp[i][jj][k+1],dp[ii][j][k]);
				}
			}
		}
```

考虑继续优化，第二种方法虽然省去了一个维度，但是需要枚举转移点 $i'$。通过算贡献的方式直接规避掉这个枚举。这个转移本质上就是 $(i',j,k)\to (i,\max(j,r_{i'}),k+1)$，也就是说其决定性作用的第二个维度是可以直接提前唯一确定，那么我们只需要在算出 $(i',j,k)$ 后对于后续的 $\max(j,r_{i'})$ 打一个 tag 就行了。需要满足约束条件，$\min(j,r_{i'})<l_i$。这个也简单，因为我们对于线段排序之后 $l_i$ 是单调不降的，拿一个 `std::vector` 储存这些 tag，直到满足条件的时候释放即可。

```cpp
	for(int i=1;i<=n;i++){
		if(seg[i].fi>seg[i-1].fi){
			for(int j=seg[i-1].fi+1;j<=seg[i].fi;j++)
				for(auto z:vec[j]) add(tag[z.x][z.y],z.z);
		}
		for(auto z:New) add(tag[z.x][z.y],z.z); New.clear();
		add(ans[1],1); New.pb((V){seg[i].se,2,1});
		for(int j=seg[i].fi;j<=m;j++){
			for(int k=2;k<=K;k++){
				int cur=tag[j][k]; add(ans[k],cur);
				if(!cur) continue;
				if(min(j,seg[i].se)+1<=seg[i].fi) New.pb((V){max(j,seg[i].se),k+1,cur});
				else vec[min(j,seg[i].se)+1].pb((V){max(j,seg[i].se),k+1,cur});
			}
		}
	}
```

获得 $92~\rm pts$，原因是 MLE。换个枚举顺序，先枚举 $k$，然后把这个维度滚动掉。依旧 MLE。`std::vector` 空间太大了，我们把它换成数组，就 AC 了。

```cpp
#include<bits/stdc++.h>
#include "segment.h"
#define pb emplace_back
#define fi first
#define se second
#define mp make_pair
using namespace std;
typedef long long ll;
const int maxn=3e3+10;
const int maxm=1e3+10;
const int maxk=210;
const int mod=998244353;
void add(int &x,int y){ x=x+y>=mod?x+y-mod:x+y; }
void sub(int &x,int y){ x=x<y?x-y+mod:x-y; }
int vec[2][maxn][maxm]; pair<int,int> seg[maxn]; int tag[maxn],id[maxn];
vector<int> segment(int n,int m,int K,vector<int> l,vector<int> r){
	for(int i=1;i<=n;i++) seg[i]=mp(l[i-1],-r[i-1]);
	for(int i=1;i<=m;i++) tag[i]=id[i]=0;
	for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++) vec[0][i][j]=vec[1][i][j]=0; 
	sort(seg+1,seg+1+n);
	for(int i=1;i<=n;i++){
		seg[i].se=-seg[i].se;
		if(!id[seg[i].fi]) id[seg[i].fi]=i;
	}
	id[m+1]=n+1;
	for(int i=m;i>=1;i--)
		if(!id[i]) id[i]=id[i+1];
	seg[0]=mp(0,0); vector<int> ans(K+1,0);
	ans[1]=n; int p=0,q=1;
	for(int i=1;i<=n;i++) vec[p][i+1][seg[i].se]++;
	for(int k=2;k<=K;k++,p^=1,q^=1){
		for(int i=1;i<=n;i++){
			for(int j=1;j<=m;j++) add(tag[j],vec[p][i][j]);
			for(int j=seg[i].fi;j<=m;j++){
				int cur=tag[j]; add(ans[k],cur);
				if(!cur) continue; 
				int tmp=min(j,seg[i].se)+1;
				int ID=tmp>seg[i].fi?id[tmp]:i+1;
				add(vec[q][ID][max(j,seg[i].se)],cur);				
			}
		}
		for(int i=1;i<=m;i++) tag[i]=0;
		for(int i=1;i<=n;i++)
			for(int j=1;j<=m;j++) vec[p][i][j]=0;
	}
	return ans;
}
void init(int C,int T){}
```

时间复杂度 $O(nmk)$，空间复杂度 $O(nm)$。
