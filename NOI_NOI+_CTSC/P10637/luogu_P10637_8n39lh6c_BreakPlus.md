一个不用写线段树的神秘做法。

由于数据随机，笛卡尔树的树高期望为 log。那么我们可以近似地把笛卡尔树看作线段树，在笛卡尔树上维护信息。

----

先考虑 $[l_1,r_1]$ 与 $[l_2,r_2]$ 不交的情况。

令 $\operatorname{solve}(l_1,r_1,l_2,r_2,rt)$ 表示考虑笛卡尔树上以 $rt$ 为根的子树内，询问区间为 $[l_1,r_1]$ 与 $[l_2,r_2]$ 的答案，令 $pos_{rt}$ 表示笛卡尔树上 $rt$ 这个点所管辖的**区间**。求解过程中，应满足 $[l_1,r_1],[l_2,r_2]$ 为 $pos_{rt}$ 的子区间。

先算出所有经过 $rt$ 的区间的答案。发现算完之后，最多只会向一个儿子递归一个 $\operatorname{solve}$（对 $rt$ 和区间端点的大小关系进行分讨即可）。不断递归下去算就是对的了。

如果相交，那么可能会向 $rt$ 的两个儿子分别递归子问题。复杂度不能接受。

但是，类比线段树区间查询的复杂度分析，如果能在 $pos_{rt} = [l_1,r_1] = [l_2,r_2]$ 的时候停止递归，直接返回答案，那么复杂度就是正确的。

需要预处理出每个子树内的答案。类似线段树的 build，可以比较轻松的合并信息。

```cpp
const int mod = 1e9, n = 1e5;
ll a[n+5];
struct Seg{
	ll l,r,sz;
	Seg(ll L=0, ll R=0): l(L), r(R), sz(L<=R?R-L+1:0) {}
};
Seg operator& (Seg A, Seg B){
	return Seg(max(A.l,B.l), min(A.r,B.r));
}
Seg operator| (Seg A, Seg B){
	return Seg(min(A.l,B.l), max(A.r,B.r));
}
bool operator== (Seg A, Seg B){
	return (A.l==B.l) && (A.r==B.r);
}
struct Tree{
	ll w[n+5], lc[n+5], rc[n+5]; Seg p[n+5];
	ll stk[n+5], tp, rt, ans[n+5];
	void build(){
		for(ll i=1;i<=n;i++){
			while(tp && w[stk[tp]]<w[i]) lc[i]=stk[tp],--tp;
			if(tp) rc[stk[tp]]=i;
			stk[++tp]=i;
		}
		rt=stk[1];
	}
	void dfs(ll x){
		p[x] = Seg(x, x);
		if(lc[x]) dfs(lc[x]), p[x]=p[x]|p[lc[x]];
		if(rc[x]) dfs(rc[x]), p[x]=p[x]|p[rc[x]];
	}
	void press(ll x){
		if(p[x].l==p[x].r) {
			ans[x]=w[x];
			return;
		}
		if(lc[x]) press(lc[x]);
		if(rc[x]) press(rc[x]);
		ans[x] = ans[lc[x]] + ans[rc[x]] + (x-p[x].l+1)*(p[x].r-x+1)*w[x];
	}
	ll query(ll x,Seg L,Seg R){
		if(!L.sz || !R.sz) return 0;
		if(p[x]==L && p[x]==R) return ans[x];
		ll ret = (L&Seg(p[x].l,x)).sz * (R&Seg(x,p[x].r)).sz * w[x];
		if(lc[x]) ret += query(lc[x], L&p[lc[x]], R&p[lc[x]]);
		if(rc[x]) ret += query(rc[x], L&p[rc[x]], R&p[rc[x]]);
		return ret;
	}
}t[2];

void solve(){
	ll fst=1023,sec=1025;
	for(ll i=1;i<=100000;i++) {
		a[i]=fst^sec;
		t[0].w[i]=a[i]; t[1].w[i]=-a[i];
		fst=fst*1023%mod;
		sec=sec*1025%mod;	
	}
	t[0].build(); t[0].dfs(t[0].rt); t[1].build(); t[1].dfs(t[1].rt);
	t[0].press(t[0].rt); t[1].press(t[1].rt);
	ll q=read();
	while(q--){
		ll l1=read(), r1=read(), l2=read(), r2=read();
		printf("%lld\n",t[0].query(t[0].rt,Seg(l1,r1),Seg(l2,r2))+t[1].query(t[1].rt,Seg(l1,r1),Seg(l2,r2)));
	}
}
```
