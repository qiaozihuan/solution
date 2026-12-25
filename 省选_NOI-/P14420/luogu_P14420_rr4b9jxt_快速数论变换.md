回滚莫队板中板。

由于不好撤销贡献，便用只增回滚莫队维护，`add` 与 `del` 维护出现次数，`add` 同时维护答案。

~~其他事宜详见我的这篇[题解](/article/nbo2r195)。~~ 但显然这样过不了审，那就把我之前的题解抄一遍好了。

对于左右端点在同一块中的询问，暴力处理。

对于左右端点不在同一块的询问，维护方法如下。

首先**不进行奇偶化排序**，按普通莫队朴素排序排，这样能保证右端点单调不减。

左端点在同一块内的询问，便可以这样操作：

右端点一开始在当前块的块尾，每次询问时**不还原**，不断向右拓展右端点。

左边块内没更新到的位置，就对于每个询问，暴力更新，然后清除。

而当两个询问的左端点不在同一块内时，便清空之前的询问所造成的影响，然后处理下一个块的询问。

由于值域很大，所以要离散化。

时间复杂度懒得再抄一遍证明了，但反正是 $O(n\sqrt{n})$ 的。

```cpp
/*我们所可以自慰的，想来想去，也还是所谓对于将来的希望。

希望是附丽于存在的，有存在，便有希望，有希望，便是光明。*/
#include<bits/stdc++.h>
using namespace std;
constexpr int N=1e5+3,M=1e5+3;
struct query{
	int l,r,id;
	query()=default;
	query(int l,int r,int id):l(l),r(r),id(id){}
};
vector<query> Q;
int a[N],pos[N],inv[N],cnt[N],n,m,b,k,tot=0;
long long now,tmp,ans[M];
map<int,int> mp;
inline void add(int p,long long& c){
	return c=max(1ll*inv[a[p]]*++cnt[a[p]],c),void();
}
inline void del(int p){
	return --cnt[a[p]],void();
}
signed main(){
	ios::sync_with_stdio(false),cin.tie(nullptr),cout.tie(nullptr);
	cin>>n>>m;b=n/sqrt(m),k=(n+b-1)/b;
	for(int i=1;i<=n;++i) cin>>a[i],mp[a[i]],pos[i]=(i+b-1)/b;
	for(auto& i:mp) inv[i.second=++tot]=i.first;
	for(int i=1;i<=n;++i) a[i]=mp[a[i]];
	for(int l,r,i=0;i<m;Q.emplace_back(l,r,++i)) cin>>l>>r;
	stable_sort(Q.begin(),Q.end(),[](const query& x,const query& y)->bool{
		return (pos[x.l]^pos[y.l])? (pos[x.l]<pos[y.l]):(x.r<y.r);
	});
	for(int i=1,j=0,p=0,f=0;i<=k&&j<m;++i){
		while(j<m&&pos[Q[j].l]==pos[Q[j].r]){
			for(p=Q[j].l;p<=Q[j].r;++p) add(p,now);
			ans[Q[j].id]=now;
			for(p=Q[j].l;p<=Q[j].r;++p) del(p);
			++j,now=0;
		}
		int g=p=min(i*b,n);
		while(j<m&&pos[Q[j].l]==i){
			f=1;
			for(;p<Q[j].r;add(++p,now));
			tmp=now;
			for(int t=Q[j].l;t<=g;add(t++,tmp));
			ans[Q[j].id]=tmp;
			for(int t=Q[j].l;t<=g;del(t++));
			++j;
		}
		if(f) for(++g;g<=p;++g) del(g);
		now=f=0;
	}
	for(int i=1;i<=m;++i) cout<<ans[i]<<'\n';
	return 0;
}
```
