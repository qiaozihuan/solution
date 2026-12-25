啥玩意？这不就是 [AT_abc470_g](https://www.luogu.com.cn/problem/AT_abc470_g) 吗？

考虑扫描左端点，然后动态维护当前左端点对应的所有右端点的答案。首先可以线性把 $l=1$ 的时候的所有 $r$ 对应的答案求出来。然后考虑 $l$ 右移的时候怎么动态更新答案。$l$ 的变化就相当于是删数，并且定义 $nxt_l$ 为 $l$ 后面第一个满足 $a_l=a_{nxt_l}$ 的位置。显然，对于 $r\ge nxt_l$ 的所有 $r$，答案不会发生变化。而对于 $r<nxt_l$ 的部分，答案就是 $\min(ans_r,a_l)$。

然后就线段树上二分找到第一个 $ans\ge a_l$ 的位置 $pos$，于是就变成了对于 $[pos,nxt_l)$ 做区间覆盖。线段树上每个节点维护区间异或和，区间最大值和区间覆盖的懒标记，直接就做完了。

时间复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e6+6;
int n,a[N],cnt[N],ans[N],lst[N],nxt[N],totans;
struct SegmentTree{
	int mx[N<<2],sum[N<<2],tag[N<<2],len[N<<2];
	inline int ls(int x){return x<<1;}
	inline int rs(int x){return x<<1|1;}
	inline void pushup(int x){
		mx[x]=max(mx[ls(x)],mx[rs(x)]);
		sum[x]=sum[ls(x)]^sum[rs(x)];
	}
	inline void build(int x,int l,int r){
		len[x]=r-l+1,tag[x]=-1;
		if(l==r){mx[x]=sum[x]=ans[l];return;}
		int mid=l+r>>1;
		build(ls(x),l,mid),build(rs(x),mid+1,r),pushup(x);
	}
	inline void apply_tag(int x,int val){
		tag[x]=val,mx[x]=val;
		sum[x]=(len[x]&1)*val;
	}
	inline void pushdown(int x){
		if(tag[x]==-1)return;
		apply_tag(ls(x),tag[x]);
		apply_tag(rs(x),tag[x]);
		tag[x]=-1;
	}
	inline void update(int x,int l,int r,int L,int R,int val){
		if(L<=l&&R>=r){apply_tag(x,val);return;}
		int mid=l+r>>1;pushdown(x);
		if(L<=mid)update(ls(x),l,mid,L,R,val);
		if(R>mid)update(rs(x),mid+1,r,L,R,val);
		pushup(x);
	}
	inline int query(int x,int l,int r,int L,int R,int val){
		if(l==r){if(mx[x]<val)return -1;return l;}
		int mid=l+r>>1;pushdown(x);
		if(mx[ls(x)]>=val)return query(ls(x),l,mid,L,R,val);
		else return query(rs(x),mid+1,r,L,R,val);
	}
	inline int querysum(){return sum[1];}
}tr;
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++)cin>>a[i];
	for(int i=1;i<=n;i++)nxt[i]=n+1;
	for(int i=1;i<=n;i++){
		if(lst[a[i]]!=0)nxt[lst[a[i]]]=i;
		lst[a[i]]=i;
	}
	for(int i=1;i<=n;i++){
		cnt[a[i]]++,ans[i]=ans[i-1];
		while(cnt[ans[i]])ans[i]++;
	}
	tr.build(1,1,n);
	totans^=tr.querysum();
	for(int i=2;i<=n;i++){
		int to=nxt[i-1],pos=tr.query(1,1,n,i,to-1,a[i-1]);
		if(pos!=-1)tr.update(1,1,n,pos,to-1,a[i-1]);
		totans^=tr.querysum();
	}
	cout<<totans;
	return 0;
}
```
