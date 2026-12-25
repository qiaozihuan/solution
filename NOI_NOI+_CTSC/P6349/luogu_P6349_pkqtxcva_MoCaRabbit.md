来写一篇题解。

这道题比较简单。

先假设 $l_i$ 互不相同，$r_i$ 也互不相同。

先对区间端点进行离散化。

区间 $p$ 与 $q$ 有交集的情况只有以下两种：

1. $p$ 包含 $q$。

2. $q$ 里面的某个点是 $p$ 的端点。

那可以尝试跑回滚莫队，处理第二种情况就是每次修改将一个序列中的 $0$ 修改为 $1$，查询就是查询全 $1$ 段的最长长度。

因为区间端点互不相同，所以每次移动莫队指针是 $O(1)$ 的。

直接对每个全 $1$ 段的左端点维护右端点的位置，右端点维护左端点的位置就可以做了。

第一种情况可以把所有包含这个块的询问都加入，然后剩下的 $p$ 的某个端点一定在块内，对每个询问暴力枚举就行。

然后如何处理区间端点可能相同的情况。

可以在离散化的时候将相同的值离散化成不同的值。

我们发现我们需要让左端点相同的情况下，询问的左端点尽量小就行了。

右端点同理，让询问的右端点尽量大。

然后就做完了，代码实现有点难。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,m,a[200010],l[200010],r[200010],ans[200010],tot,cnt;
pair<int,int>b[800010];
struct node{
	int l,r,id;
}q[200010];
int L[800010],R[800010],len;
inline int get(int x){
	return x/len;
}
inline bool cmp(node x,node y){
	if(get(x.l)!=get(y.l)) return x.l<y.l;
	return x.r<y.r;
}
int ll[200010],rr[200010];
vector<pair<int,int> >updl,updr;
inline void UPDL(int x,int v){
	updl.push_back({x,ll[x]}),ll[x]=v;
}
inline void UPDR(int x,int v){
	updr.push_back({x,rr[x]}),rr[x]=v;
}
inline void time_goes_back(){
	while(!updl.empty()) ll[updl.back().first]=updl.back().second,updl.pop_back();
	while(!updr.empty()) rr[updr.back().first]=updr.back().second,updr.pop_back();
}
inline void add(int x){
	if(!x || ll[x]) return;
	ll[x]=rr[x]=x,cnt=max(cnt,1ll);
	if(ll[x-1] && rr[x+1]) rr[ll[x-1]]=rr[x+1],ll[rr[x+1]]=ll[x-1],cnt=max(cnt,rr[ll[x-1]]-ll[rr[x+1]]+1);
	else if(rr[x+1]) rr[x]=rr[x+1],ll[rr[x]]=x,cnt=max(cnt,rr[x]-x+1);
	else if(ll[x-1]) ll[x]=ll[x-1],rr[ll[x]]=x,cnt=max(cnt,x-ll[x]+1);
}
inline void addd(int x){
	if(!x || ll[x]) return;
	UPDL(x,x),UPDR(x,x),cnt=max(cnt,1ll);
	if(ll[x-1] && rr[x+1]) UPDR(ll[x-1],rr[x+1]),UPDL(rr[x+1],ll[x-1]),cnt=max(cnt,rr[x+1]-ll[x-1]+1);
	else if(rr[x+1]) UPDR(x,rr[x+1]),UPDL(rr[x],x),cnt=max(cnt,rr[x]-x+1);
	else if(ll[x-1]) UPDL(x,ll[x-1]),UPDR(ll[x],x),cnt=max(cnt,x-ll[x]+1);
}
signed main() {
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>m,len=2*(n+m)/sqrt(m);
	for(int i=1;i<=n;i++) cin>>l[i]>>r[i];
	for(int i=1;i<=m;i++) cin>>q[i].l>>q[i].r,q[i].id=i;
	for(int i=1;i<=m;i++) b[++tot]={q[i].l,i};
	for(int i=1;i<=n;i++) b[++tot]={l[i],i+m},b[++tot]={r[i],i+m+n};
	for(int i=1;i<=m;i++) b[++tot]={q[i].r,m+2*n+i};
	sort(b+1,b+tot+1);
	for(int i=1;i<=tot;i++){
		int v=b[i].first,id=b[i].second;
		if(id<=m) q[id].l=i;
		else if(id<=n+m) l[id-m]=i;
		else if(id<=2*n+m) r[id-n-m]=i;
		else q[id-2*n-m].r=i;
	}
	for(int i=1;i<=n;i++) L[l[i]]=i,R[r[i]]=i;
	sort(q+1,q+m+1,cmp);
	for(int i=1;i<=m;){
		int j=i;
		while(j<=m && get(q[i].l)==get(q[j].l)) j++;
		int RRR=get(q[i].l)*len+len-1,LLL=get(q[i].l)*len;
		cnt=0;
		for(int i=1;i<=n;i++) if(l[i]<=LLL && RRR<=r[i]) add(i);
		int bcnt=cnt;
		while(i<j && q[i].r<=RRR){
			cnt=bcnt;
			for(int k=q[i].l;k<=q[i].r;k++) addd(L[k]),addd(R[k]);
			for(int k=LLL;k<q[i].l;k++) if(r[L[k]]>=q[i].r) addd(L[k]);
			for(int k=q[i].r+1;k<=RRR;k++) if(l[R[k]]<=q[i].l) addd(R[k]);
			ans[q[i].id]=cnt,time_goes_back();
			i++;
		}
		cnt=bcnt;
		int v=RRR;
		while(i<j){
			while(v<q[i].r) v++,add(L[v]),add(R[v]);
			int bans=cnt;
			for(int u=RRR;u>=q[i].l;u--) addd(L[u]),addd(R[u]);
			for(int u=LLL;u<q[i].l;u++) if(r[L[u]]>=RRR) addd(L[u]);
			ans[q[i].id]=cnt,time_goes_back(),cnt=bans,i++;
		} 
		for(int i=1;i<=n;i++) ll[i]=rr[i]=0;
	}
	for(int i=1;i<=m;i++) cout<<ans[i]<<"\n";
	return 0;
}
```
