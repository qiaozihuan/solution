# 鲜花

卡常题。当然也可能是我做法常数太大。

# Sol

考虑分块。经过一些枚举之后，我们选择把所有区间按照下标分块，然后套用经典分块技巧：对每个整块预处理出所有颜色的答案，散块逐个暴力。

考虑整块，发掘这个式子的性质，也就是 $\max$ 的性质，可以发现如果两个区间呈包含关系那么小的那个一定没用。所以我们先去除所有的包含关系，现在考虑一个类似莫队的指针移动法。容易发现我们每次移动指针到下一个区间的时候并不需要更新所有颜色的答案，只需要更新遍历过的答案即可。所以这部分每块处理是 $O(n)$ 的，总共时间复杂度 $O(n\sqrt m)$。

考虑散块，散块长度总共 $O(q\sqrt m)$，那么我们考虑离线所有散块询问，把相同的 $k$ 合在一块做。对于一个 $k$，我们维护一个支持单点加区间求和的数据结构，先把颜色 $k$ 出现的位置都 $+1$，查询是区间的区间和。容易发现 $+1$ 的次数是 $O(n)$ 的，用分块平衡复杂度到 $O(\sqrt n)$ 修改 $O(1)$ 查询，这部分即可做到 $O(q\sqrt m+n\sqrt n)$。

综上复杂度总共为 $O(n\sqrt m+q\sqrt m+n\sqrt n)$，可能能通过此题，但是不知道为什么我的无法通过，怎么会是呢？

以下是一些需要注意的点：

- 本题卡 $O(n\sqrt m)$ 空间，所以需要使用经典逐块处理 Trick。
- 散块对于每个 $k$ 查完不能直接清空否则复杂度不对，要一个个减回去。
- 卡常。

# TLE Code

```cpp
#include <bits/stdc++.h>
using namespace std;
//#define int long long
typedef pair<int,int> pii;
#define fi first
#define se second
#define mp make_pair
#define pb push_back
const int N=2e5+10,INF=0x3f3f3f3f,mod=998244353;
int n,m,q,a[N];
vector<int> pos[N];
pii p[N],tmp[N];
struct Q{int l,r,id;};
vector<Q> qr[N];
int ans[N];
int bel[N],L[N],R[N],tot=1;
inline void work(int l,int r){
	static int res[N],vis[N],cnt[N];
	int tp=0;
	memset(res,0,sizeof(res));
	for(int i=l;i<=r;i++)tmp[i]=p[i];
	sort(p+l,p+r+1);
	int pl=1,pr=0;
	for(int i=l;i<=r;i++){
		if(p[i].second<=pr)continue;
		while(pr<p[i].second){
			pr++;
			cnt[a[pr]]++;
			vis[++tp]=a[pr];
		}
		while(pl<p[i].first){
			cnt[a[pl]]--;
			pl++;
		}
		while(tp){
			res[vis[tp]]=max(res[vis[tp]],cnt[vis[tp]]);
			tp--;
		}
	}
	while(pl<=pr){
		cnt[a[pl]]--;
		pl++;
	}
	for(int k=1;k<=n;k++){
		for(Q q:qr[k]){
			if(q.l<=l&&r<=q.r)
				ans[q.id]=max(ans[q.id],res[k]);
		}
	}
	for(int i=l;i<=r;i++)p[i]=tmp[i];
}
struct Block{
	int bel[N],L[N],R[N],sum[N],val[N],t,tot=1;
	void init(){
		t=1500;
		for(int l=1,r=t;l<=n;l=r+1,r=min(l+t-1,n),tot++){
			L[tot]=l,R[tot]=r;
			for(int i=l;i<=r;i++)bel[i]=tot;
		}
		tot--;
	}
	inline void add(int p,int v){
		if(L[bel[p]]<p)for(int i=p;i<=R[bel[p]];i++)val[i]+=v;
		for(int i=(L[bel[p]]<p)?bel[p]+1:bel[p];i<=tot;i++)sum[i]+=v;
	}
	inline int ask(int p){
		return val[p]+sum[bel[p]];
	}
}blk;
inline void build(int k){
	for(int i:pos[k])blk.add(i,1);
}
inline void destroy(int k){
	for(int i:pos[k])blk.add(i,-1);
}
int query(int l,int r,int k){
	static int res[N],co[N];
	int ans=0;
	if(bel[l]==bel[r]){
		if(l>L[bel[l]]||r<R[bel[r]])
			for(int i=l;i<=r;i++)
				ans=max(ans,blk.ask(p[i].second)-blk.ask(p[i].first-1));
	}else{
		if(l>L[bel[l]])
			for(int i=l;i<=R[bel[l]];i++){
				if(co[i]==k)ans=max(ans,res[i]);
				else ans=max(ans,res[i]=blk.ask(p[i].second)-blk.ask(p[i].first-1)),co[i]=k;
			}
		if(r<R[bel[r]])
			for(int i=L[bel[r]];i<=r;i++){
				if(co[i]==k)ans=max(ans,res[i]);
				else ans=max(ans,res[i]=blk.ask(p[i].second)-blk.ask(p[i].first-1)),co[i]=k;
			}
	}
	return ans;
}
signed main(){
//	freopen("test.in","r",stdin);
//	freopen("test.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m>>q;
	for(int i=1;i<=n;i++)cin>>a[i],pos[a[i]].push_back(i);
	for(int i=1;i<=m;i++)cin>>p[i].first>>p[i].second;
	for(int i=1;i<=q;i++){
		int l,r,k;
		cin>>l>>r>>k;
		qr[k].push_back({l,r,i});
	}
	int t=1500;
	for(int l=1,r=t;l<=m;l=r+1,r=min(l+t-1,m),tot++){
		for(int i=l;i<=r;i++)bel[i]=tot;
		L[tot]=l,R[tot]=r;
	}
	tot--;
	for(int i=1;i<=tot;i++)work(L[i],R[i]);
	blk.init();
	for(int k=1;k<=n;k++){
		build(k);
		for(Q q:qr[k])
			ans[q.id]=max(ans[q.id],query(q.l,q.r,k));
		destroy(k);
	}
	for(int i=1;i<=q;i++)cout<<ans[i]<<'\n';
	return 0;
}
```
