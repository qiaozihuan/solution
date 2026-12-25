提供不太一样的做法。

---

记 $w_{l,r}=\min\limits_{i=l}^ra_i$，询问 $[l,r]$ 的答案 $ans_{l,r}=\sum\limits_{i=l}^r\sum\limits_{j=i}^rw_{i,j}$。

考虑对 $r$ 扫描线，记 $s_l=\sum\limits_{i=l}^rw_{l,i}$，则 $ans_{l,r}=\sum\limits_{i=l}^rs_i$。

考虑数据结构维护，记 $w'_l=w_{l,r}$，即与当前的右端点的区间最小值，则每次 $r$ 右移等价于前缀取 $\min$。$s_l$ 即为 $w'_l$ 的历史版本和。

要区间最值操作，查询区间历史版本和，上 SegmentTree-Beats 维护就好了。

复杂度 $O(n\log^2n+q)$。

```cpp
#define pi pair<int,int>
#define mp make_pair
#define eb emplace_back

typedef long long ll;
inline int max(int x,int y){return x>y?x:y;}
const int N=1e5+5,INF=0x3f3f3f3f;
int n,m,a[N];ll ans[N];
vector<pi>q[N];

const int S=N<<2;
ll sum[S],su_[S];
int mx[S],se[S],c[S],tag[S],tc[S];ll ts[S];
// sum: 区间和，su_：区间历史版本和
// mx：区间最大值，se：区间次大值，不存在则为 -inf，c：区间最大值出现次数
// tag：最大值加法 tag，tc：对最大值的修改次数，ts：tag 的历史版本和
#define ls p<<1
#define rs p<<1|1
#define Ls ls,l,mid
#define Rs rs,mid+1,r
#define all 1,1,n
inline void pu(int p){
	mx[p]=max(mx[ls],mx[rs]);sum[p]=sum[ls]+sum[rs];su_[p]=su_[ls]+su_[rs];
	if(mx[ls]>mx[rs]){se[p]=max(se[ls],mx[rs]);c[p]=c[ls];}
	else if(mx[ls]<mx[rs]){se[p]=max(mx[ls],se[rs]);c[p]=c[rs];}
	else{se[p]=max(se[ls],se[rs]);c[p]=c[ls]+c[rs];}
}
inline void chg(int p,int k,int kc,ll ks){	// k：最大值加法，kc：最大值修改次数，ks：k 的历史版本和
	su_[p]+=kc*sum[p]+ks*c[p];sum[p]+=(ll)k*c[p];mx[p]+=k;
	tc[p]+=kc;ts[p]+=(ll)tag[p]*kc+ks;tag[p]+=k;
}
inline void pd(int p){
	if(tc[p]){
		int mxp=max(mx[ls],mx[rs]);
		if(mx[ls]==mxp)chg(ls,tag[p],tc[p],ts[p]);else chg(ls,0,tc[p],0);
		if(mx[rs]==mxp)chg(rs,tag[p],tc[p],ts[p]);else chg(rs,0,tc[p],0);
		tag[p]=tc[p]=ts[p]=0;
	}
}
void build(int p,int l,int r){
	if(l==r){sum[p]=mx[p]=a[l];c[p]=1;se[p]=-INF;return;}
	int mid=l+r>>1;build(Ls);build(Rs);pu(p);
}
void upd(int p,int l,int r,int R,int k){	// 区间取 min
	if(k>=mx[p]&&r<=R)return chg(p,0,1,0);	// 注意这里 k>=mx[p] 也不能直接 return，要更新历史版本和
	if(k<mx[p]&&r<=R&&k>se[p])return chg(p,k-mx[p],1,k-mx[p]);
	int mid=l+r>>1;pd(p);upd(Ls,R,k);if(R>mid)upd(Rs,R,k);pu(p);
}
ll qry(int p,int l,int r,int L,int R){		// 区间历史版本和
	if(L<=l&&r<=R)return su_[p];int mid=l+r>>1;pd(p);
	if(L>mid)return qry(Rs,L,R);if(R<=mid)return qry(Ls,L,R);return qry(Ls,L,R)+qry(Rs,L,R);
}
int main(){
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++)scanf("%d",&a[i]);
	for(int i=1,l,r;i<=m;i++){scanf("%d%d",&l,&r);q[r].eb(l,i);}
	build(all);
	for(int r=1;r<=n;r++){					// 右端点扫描线
		upd(all,r,a[r]);
		for(auto[l,i]:q[r])ans[i]=qry(all,l,r);
	}
	for(int i=1;i<=m;i++)printf("%lld\n",ans[i]);
	return 0;
}
```

---

这里简单讲一下区间最值操作历史和的实现方法，因为之前好像做的都是区间最值操作历史最值。

Beats 的作用其实是把询问拆分成若干次对最大值的操作，懒标记叠起来可能导致少更新历史版本和数组。维护历史和的常见方法就是把修改拆成 $k\times A+B$，于是多记录两个值：更新次数和懒标记的历史和，然后正常 Beats 即可。这一部分是 $O(n\log^2n)$ 的。

再注意一下就算整个区间都不会被更新也要给历史和加上，这一部分是 $O(n\log n)$ 的。
