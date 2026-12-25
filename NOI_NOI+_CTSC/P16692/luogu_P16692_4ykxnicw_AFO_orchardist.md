出题人题解。

简单版做法的瓶颈在于，每次枚举同色长度的复杂度是 $O(K)$，而注意到在 $K$ 很大时，每个位置都选最优颜色的正确度就越高，所以枚举所有同色长度看起来有点浪费。（直接优化简单版的 dp 也许可做，但需用到较复杂的 ds 来维护，且时间复杂度也不够优秀。）

我们换一种思路，考虑每个位置都先选上最优颜色，之后进行一定的调整。你会感觉到，其实有必要调整的位置是较少的。下面将每一个极长的最优颜色连续段称为“一段”。

关键性质：若 $K \ne 2$，则每一段开头/结尾至多只有 $1$ 个用的不是最优颜色。

证明如下：
不妨设当前段是 $[l2,r2]$，上一段是 $[l1,r1]$，$mn_{i,0/1/2}$ 表示第 $i$ 位可用的最优/次优/第三优颜色。则如果 $l2,l2+1$ 都不是最优且暂时无法调整，一定是 $mn_{r1-1,1}=mn_{r1,1}=mn_{l2,0}$ 且 $mn_{l2+1,0}$ 影响后面 （显然 $mn_{r1,0} \ne mn_{l2,0}$）。而这样可以将 $mn_{r1,1},mn_{l2,1}$ 均调成最优，前提是 $K \ne 2$。

类似地，还可证明若 $K \ne 2$，则每一段中间至多只有连续 $2$ 个用的不是最优颜色，因此在 $K \ge 3$ 时不会发生冲突。

至此，当 $K \ne 2$ 时（否则直接用简单版的 dp 即可），对于每一段，我们可以设 $las_{0/1/2/3}$ 分别表示以下 $4$ 种情况：

- 上一段结尾用了连续不超过 $K-2$ 个最优颜色。这意味着当前段的开头可以随便填。（如果是第一段，也属于此情况）

- 上一段结尾用了恰好 $K-1$ 个最优颜色。这意味着当前段的开头可能不能填次优/第三优颜色。

- 上一段结尾用了次优的颜色。这可能导致当前段开头连续 $K-1$ 个不能都填最优颜色。

- 上一段结尾用了第三优的颜色。这也可能导致当前段开头连续 $K-1$ 个不能都填最优颜色。

之后，我们就可以使用单调队列优化 dp 了。设 $dp_i$ 表示第 $i$ 位结尾使用了非最优颜色，最小的额外代价（即比全选最优多的代价）。转移时要分从上一段的结尾转移过来，或是从这一段的某个位置转移过来。这里细节较多，详见代码。需要用单调队列的地方就是 $dp_i=\max_{j=\max(L,i-k)}^{i-1}{dp_j}+c_i$，这里的 $c_i$ 指的是次优颜色比最优颜色多的代价。另外一部分就是从上一段的结尾转移过来，需要用到 $las_{0/1/2/3}$。可能需要一些特判，比如段长为 $1$ 之类的。总时间复杂度 $O(N+M\log M)$。

::::info[code]
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N=2e5+5;
int n,m,k,fa[N],cnt[N];
struct color{
	int l,r,c,id;
	bool operator<(color b){
		return c<b.c;
	}
}a[N],mn[N][3];
int find(int x){
	if(x==fa[x]) return x;
	return fa[x]=find(fa[x]);
}
/*
las[0]:suffix first at most k-2
las[1]:suffix first k-1
las[2]:suffix second
las[3]:suffix third
*/
namespace K2{
int dp[N][3],id[N];
void solve(){
	memset(dp,0x3f,sizeof dp);
	dp[0][0]=dp[0][1]=0;
	for(int i=1;i<=n;i++){
		vector<pair<int,int> > ndp;
		for(int d=0;d<3;d++){
			color z=mn[i][d];
			if(!z.id) continue;
			ndp.push_back({z.c+dp[i-1][z.id==id[i-1]],z.id});
		}
		for(auto v:ndp)
			if(v.first<dp[i][0])
				dp[i][0]=v.first,id[i]=v.second;
		for(auto v:ndp)
			if(v.second!=id[i]&&v.first<dp[i][1])
				dp[i][1]=v.first;
		if(dp[i][0]==dp[i][1]) id[i]=0;
	}
	if(dp[n][0]>1e18) dp[n][0]=-1;
	cout<<dp[n][0]<<'\n';
}
}
int dp[N],las[5],nlas[5],ql,qr,q[N];
void solve(int l,int r){
	dp[l]=1e18;
	if(mn[l][1].id)
		dp[l]=min({las[0],las[2],las[3]})+mn[l][1].c;
	if(mn[l][1].id&&mn[l][1].id!=mn[l-1][0].id)
		dp[l]=min(dp[l],las[1]+mn[l][1].c);
	if(l==r) nlas[2]=dp[l],dp[l]=1e18;
	if(mn[l][2].id&&mn[l][2].id!=mn[l-1][0].id)
		dp[l]=min(dp[l],las[1]+mn[l][2].c);
	if(l==r) nlas[3]=dp[l],dp[l]=1e18;
	ql=1,qr=0;
	if(dp[l]<1e18) q[++qr]=l;
	for(int i=min(l+1,r);i<=r;i++){
		if(i==l) goto fl;
		dp[i]=1e18;
		while(ql<=qr&&q[ql]<i-k) ql++;
		if(mn[i][1].id){
			if(l-1>=i-k){
				dp[i]=min(las[0],las[1])+mn[i][1].c;
				if(i!=l+k-1||mn[i][0].id!=mn[l-1][1].id)
					dp[i]=min(dp[i],las[2]+mn[i][1].c);
				if(i!=l+k-1||mn[i][0].id!=mn[l-1][2].id)
					dp[i]=min(dp[i],las[3]+mn[i][1].c);
			}
			if(ql<=qr) dp[i]=min(dp[i],dp[q[ql]]+mn[i][1].c);
		}
		if(i==r){
			nlas[2]=dp[i];
			dp[i]=1e18;
			if(mn[i][2].id){
				if(l-1>=i-k){
					dp[i]=min(las[0],las[1])+mn[i][2].c;
					if(i!=l+k-1||mn[i][0].id!=mn[l-1][1].id)
						dp[i]=min(dp[i],las[2]+mn[i][2].c);
					if(i!=l+k-1||mn[i][0].id!=mn[l-1][2].id)
						dp[i]=min(dp[i],las[3]+mn[i][2].c);
				}
				if(ql<=qr) dp[i]=min(dp[i],dp[q[ql]]+mn[i][2].c);
			}
			nlas[3]=dp[i];
			fl:;
			nlas[0]=nlas[1]=1e18;
			if(l-1>=i-k+1){
				if(i-l+1==k-1) nlas[1]=min(las[0],las[1]);
				else nlas[0]=min(las[0],las[1]);
				if(i-l+1+(mn[l-1][1].id==mn[i][0].id)==k-1)
					nlas[1]=min(nlas[1],las[2]);
				else if(i-l+1+(mn[l-1][1].id==mn[i][0].id)<k-1)
					nlas[0]=min(nlas[0],las[2]);
				if(i-l+1+(mn[l-1][2].id==mn[i][0].id)==k-1)
					nlas[1]=min(nlas[1],las[3]);
				else if(i-l+1+(mn[l-1][2].id==mn[i][0].id)<k-1)
					nlas[0]=min(nlas[0],las[3]);
			}
			if(i-k+1>=l) nlas[1]=min(nlas[1],dp[i-k+1]);
			while(ql<=qr&&q[ql]<i-k+2) ql++;
			if(ql<=qr) nlas[0]=min(nlas[0],dp[q[ql]]);
		}
		while(ql<=qr&&dp[i]<dp[q[qr]]) qr--;
		q[++qr]=i;
	}
	for(int i=0;i<4;i++) las[i]=min((int)1e18,nlas[i]);
}
signed main(){
	cin>>n>>m>>k;
	for(int i=1;i<=m;i++){
		scanf("%d %d %d",&a[i].l,&a[i].r,&a[i].c);
		a[i].id=i;
	}
	sort(a+1,a+m+1);
	for(int i=1;i<=n+1;i++) fa[i]=i;
	for(int i=1;i<=m;i++)
		for(int j=find(a[i].l);j<=a[i].r;j=find(j+1)){
			mn[j][cnt[j]++]=a[i];
			if(cnt[j]==3) fa[j]=j+1;
		}
	for(int i=1;i<=n;i++)
		if(!mn[i][0].id){
			cout<<"-1\n";
			return 0;
		}
	if(k==2){
		K2::solve();
		return 0;
	}
	int ans=0;
	for(int i=1;i<=n;i++){
		ans+=mn[i][0].c,mn[i][1].c-=mn[i][0].c,mn[i][2].c-=mn[i][0].c;
	}
	int p=1;
	for(int i=2;i<=n;i++)
		if(mn[i][0].id!=mn[i-1][0].id)
			solve(p,i-1),p=i;
	solve(p,n);
	ans+=min({las[0],las[1],las[2],las[3]});
	if(ans>=1e18) ans=-1;
	cout<<ans;
	return 0;
}
```
::::
