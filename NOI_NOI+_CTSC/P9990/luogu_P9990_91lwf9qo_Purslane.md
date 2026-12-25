# Solution

考虑使用线段树+扫描线。

如果询问是对区间 $[l,r]$ 求所有 $l \le i \le j = r$ 的 $(i,j)$ 有多少个符合要求的，你会怎么做。

这个简单，我们枚举 $r$。如果我们从 $r$ 开始往前数，每种数第一次出现的位置分别是（排序过后）$r = p_1 > p_2 > \dots > p_t$，那么我们发现，$i$ 在 $[p_1,p_2) \cup [p_3,p_4) \cup \dots$ 中才符合要求。然后你考虑把 $r$ 右移一位，假设 $a_{r+1}$ 在这里面对应的数是 $p_k$。（特别地，如果这是他第一次出现，我们认为 $k=t+1$），然后相当如 $[p_k+1,r+1]$ 中所有 $i$ 是否合法都改变了状态。

于是你发现你做的事情不过是区间翻转区间求和。

然后考虑本问题。事实上你求的就是 $[l,r]$ 这一段区间内元素值的历史和（截止到你扫描到 $r$）。但是没有人教过我怎么用线段树维护历史和，只听过这个名词，所以只能无师自通随便创作一下。

考虑懒标记的实际意义。我们发现，每个时刻懒标记都是**上一次下传之后到当前时间**的所有修改信息。于是考虑你在懒标记里面维护**从上一次下传到现在**，有多少个时刻是在**上一次下传之后**的状态异或 $0/1$ 的状态下的。在下传的途中给左右节点新增答案。

注意，如果你实现不好真的可能被卡常。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e6+10;
int n,m,a[MAXN],lst[MAXN];ll ans[MAXN];
vector<pair<int,int>> qr[MAXN];
#define lson (k<<1)
#define rson (k<<1|1)
#define mid (l+r>>1) 
ll res[MAXN<<2];
int tag[MAXN<<2],sum[MAXN<<2],add[MAXN<<2][2];
void add_tag(int k,int op,int v,int l,int r) {
	add[k][tag[k]^op]=add[k][tag[k]^op]+v;
	if(op==0) res[k]=res[k]+1ll*v*sum[k];
	else res[k]=res[k]+1ll*v*(r-l+1-sum[k]);
	return ;
}
void push_down(int k,int l,int r) {
	add_tag(lson,0,add[k][0],l,mid),
	add_tag(lson,1,add[k][1],l,mid);
	add_tag(rson,0,add[k][0],mid+1,r),
	add_tag(rson,1,add[k][1],mid+1,r);
	add[k][0]=add[k][1]=0;
	if(tag[k]) tag[lson]^=1,tag[rson]^=1,sum[lson]=(mid-l+1)-sum[lson],sum[rson]=(r-mid)-sum[rson];	
	tag[k]=0;
	assert(res[k]==res[lson]+res[rson]);
	return ;
}
void update(int k,int l,int r,int x,int y,int v) {
	if(x<=l&&r<=y) {
		add_tag(k,v,1,l,r);
		if(v) tag[k]^=1,sum[k]=r-l+1-sum[k];
		return ;
	}
	push_down(k,l,r);
	if(x<=mid) update(lson,l,mid,x,y,v);
	if(y>mid) update(rson,mid+1,r,x,y,v);
	res[k]=res[lson]+res[rson],sum[k]=sum[lson]+sum[rson];
	return ;
}
ll query(int k,int l,int r,int x,int y) {
	if(x<=l&&r<=y) return res[k];
	push_down(k,l,r);
	if(y<=mid) return query(lson,l,mid,x,y);
	if(x>mid) return query(rson,mid+1,r,x,y);
	return query(lson,l,mid,x,y)+query(rson,mid+1,r,x,y);	
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n; ffor(i,1,n) cin>>a[i]; cin>>m;
	ffor(i,1,m) {int l,r; cin>>l>>r,qr[r].push_back({l,i});}
	ffor(i,1,n) {
		update(1,1,n,lst[a[i]]+1,i,1);
		if(lst[a[i]]) update(1,1,n,1,lst[a[i]],0);
		lst[a[i]]=i;	
		for(auto pr:qr[i]) ans[pr.second]=query(1,1,n,pr.first,i);	
	}
	ffor(i,1,m) cout<<ans[i]<<'\n';
	return 0;
}
```
