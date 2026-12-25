喜欢上走弯路了，那咋整。

#

还真的有个和其它题解都不太一样的 Segment Tree Beats 做法，下引。

### 动态规划

首先对 $w$ 做前缀和得到 $s$ 数组，不难通过题意列出 dp 方程：

$$
f_i = \min_{j<i \land s_i-s_j \le L} \{ f_j + \max_{j<k \le i} h_k \}
$$

此时为了优化这个式子，便有了使用单调栈和线段树或者根据决策点维护平衡树等等思路。

走一个最自然的方向，我们考虑转化这个问题：可以支持 chmax $h$，插入 $f$，查找最小的 $f+h$。

### 势能线段树

问题转化为：

> 给定一个序列，每个元素为二元组 $(a,b)$。
> 
> 你需要进行下面的操作：
> 
> 1. 选定一个区间和一个 $x$，使之内部的 $a$ 值都和 $x$ 取 $\max$；
> 2. 在 $b$ 内部单点加；
> 3. 选定一个区间，查询其中 $a+b$ 的最小值。

为解决这个问题，若使用普通线段树，则必须在区间修改遍历所有叶子，导致时间复杂度退化。

考虑用=优化 chmax 的过程，发现吉司机每次只会处理最值的关键性质。

因此，只需要在线段树内维护下面四个值即可：

- 区间的 $a$ 的最大值 $\textrm{mina}$ 和次大值 $\textrm{sec}$。
- 那些 $a_i = \textrm{mina}$ 的地方，$a+b$ 的最小值。
- 那些 $a_i \neq \textrm{mina}$ 的地方，$a+b$ 的最小值。

而这个维护是容易的，可以用势能线段树均摊 $\Theta(n \log n)$ 解决。此题可解。

```cpp line-numbers
inline ll min(ll x,ll y){ return (x<y)?x:y; }
inline ll max(ll x,ll y){ return (x>y)?x:y; }
// ansa 表示只顾区间最小值时其的最小答案；ansb 表示不顾区间最小值时其的最小答案。
// 另外还有加法的懒标记。
struct seg{
	ll mina,sec,ansa,ansb,taga,tagb;
	seg(){
		mina=sec=ansa=ansb=inf;
		taga=tagb=0;
	}
};
struct Segment_Tree_Beat{
	seg T[N<<2];
	#define lc (p<<1)
	#define rc (lc|1)
	inline void pushup(ll p){
		if(T[lc].mina<T[rc].mina){
			T[p].mina=T[lc].mina;
			if(T[lc].sec<T[rc].mina) T[p].sec=T[lc].sec;
			else T[p].sec=T[rc].mina;
			T[p].ansa=T[lc].ansa;
			T[p].ansb=min(T[lc].ansb,min(T[rc].ansa,T[rc].ansb));
		}else if(T[lc].mina>T[rc].mina){
			T[p].mina=T[rc].mina;
			if(T[rc].sec<T[lc].mina) T[p].sec=T[rc].sec;
			else T[p].sec=T[lc].mina;
			T[p].ansa=T[rc].ansa;
			T[p].ansb=min(T[rc].ansb,min(T[lc].ansa,T[lc].ansb));
		}else{
			T[p].mina=T[lc].mina;
			if(T[lc].sec<T[rc].sec) T[p].sec=T[lc].sec;
			else T[p].sec=T[rc].sec;
			T[p].ansa=min(T[lc].ansa,T[rc].ansa);
			T[p].ansb=min(T[lc].ansb,T[rc].ansb);
		}
	}
	inline void downtag(ll p,ll x,ll y){
		T[p].mina+=x;
		if(T[p].sec!=inf) T[p].sec+=y;
		T[p].ansa+=x;
		if(T[p].ansb!=inf) T[p].ansb+=y;
		T[p].taga+=x;
		T[p].tagb+=y;
	}
	inline void pushdown(ll p){
        ll ori=T[p].mina-T[p].taga;
		if(ori==T[lc].mina) downtag(lc,T[p].taga,T[p].tagb);
		else downtag(lc,T[p].tagb,T[p].tagb);
		if(ori==T[rc].mina) downtag(rc,T[p].taga,T[p].tagb);
		else downtag(rc,T[p].tagb,T[p].tagb);
		T[p].taga=T[p].tagb=0;
	}
	inline void chmax(ll p,ll l,ll r,ll s,ll t,ll del){
		if(T[p].mina>=del) return;
		if(s<=l and r<=t and T[p].sec>=del) return downtag(p,del-T[p].mina,0);
		ll mid=(l+r)>>1;
		pushdown(p);
		if(s<=mid) chmax(lc,l,mid,s,t,del);
		if(t>mid) chmax(rc,mid+1,r,s,t,del);
		return pushup(p);
	}
	inline void upd(ll p,ll l,ll r,ll s,ll del){
		if(l==r){
			T[p].ansa=T[p].mina+del;
			T[p].ansb=inf;
			T[p].sec=inf;
			T[p].taga=T[p].tagb=0;
			return;
		}
		ll mid=(l+r)>>1;
		pushdown(p);
		if(s<=mid) upd(lc,l,mid,s,del);
		else upd(rc,mid+1,r,s,del);
		return pushup(p);
	}
	inline ll query(ll p,ll l,ll r,ll s,ll t){
		if(s<=l and r<=t) return min(T[p].ansa,T[p].ansb);
        pushdown(p);
		ll mid=(l+r)>>1; ll cur=inf;
		if(s<=mid) cur=query(lc,l,mid,s,t);
		if(t>mid) cur=min(cur,query(rc,mid+1,r,s,t));
		return cur;
	}
	inline void build(ll p, ll l, ll r) {
		T[p]=seg();
		if(l==r) return T[p].mina=0, T[p].sec=T[p].ansa=T[p].ansb=inf, void(0);
		ll mid=(l+r)>>1;
		build(lc,l,mid);
		build(rc,mid+1,r);
		pushup(p);
	}
}stb;
ll n,l,h[N],mxh,lpos=1;
ll w[N];
inline void setf(ll pos,ll f){
	if(pos==n){
		write(f);
        putchar('\n');
		return;
	}
	stb.upd(1,1,n,pos+1,f);
}
signed main(){
    read(n), read(l);
	for(ll i=1; i<=n; i++) read(h[i]), read(w[i]), w[i]+=w[i-1];
    stb.build(1,1,n);
    stb.upd(1,1,n,1,0);
	for(ll i=1; i<=n; i++){
        stb.chmax(1,1,n,1,i,h[i]);
        while(w[i]-w[lpos-1]>l) lpos++;
        ll q=(w[i]<=l?mxh:stb.query(1,1,n,lpos,i));
        if(w[i]<=l) mxh=max(mxh,h[i]),setf(i,mxh);
        else setf(i,q);
    }
    return 0;
}
```
