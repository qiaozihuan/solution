### P5979 [PA2014] Druzyny

依旧是 feelcle6418 课上的神仙例题，考虑朴素的 DP，记 $f_i$ 为将 $i$ 划分进以 $i$ 结尾的组的最大划分数量，$g_i$ 为此时的方案数。

则：
$$
f_{i}=\max\limits_{\max\limits_{j+1\sim i} l_k\le i-j\le \min\limits_{j+1\sim i} r_k} f_{j}+1,g_{i}=\sum\limits_{\max\limits_{j+1\sim i} l_k\le i-j\le \min\limits_{j+1\sim i} r_k} [f_{j}+1=f_i] g_j
$$
我们首先计算 $f$，注意到这个 DP 的合法决策点不是单调的甚至有可能不连续，不能每次二分/单调队列之类的优化……

正难则反，既然我们很难直接确定 DP 的所有转移点，所以我们考虑每一个点对后面的点的贡献，直接做也不好做的，所以考虑 cdq 分治，我们可以确定一段区间 $[l,r]$ 中 $j\in[l,mid]$ 对 $i\in[mid+1,r]$ 的贡献，从这里转移出去。

考虑 $j\in[l,mid],i\in[mid+1,r]$，我们可以记录 $j\sim mid$ 的后缀 $\min r_k\to lmn_j/\max l_k\to lmx_j$ 和 $mid+1\sim i$ 的前缀 $\min r_k\to rmn_i/ \max l_k\to rmx_i$，此时 $j\to i$ 需要满足 $\max(lmx_{j+1},rmx_i)\le i-j\le \min(lmn_{j+1},rmn_i)$，**此时一个区间 $\min/\max$ 的限制就成了单点的限制**。

考虑去掉 $\max/\min$，即只需要让 $lmx,lmn$ 和 $rmx,rmn$ 同时满足条件即可。

1.  $lmx_j\le i-j\le lmn_j\to i\in[lmx_j+j,lmn_j+j]$，此时是向一个区间转移 $f_j+1$，直接不好做，可以考虑对 $i$ 扫描线，在移动 $i$ 的同时增加或删除可转移的 $f_j$ 即可。
2. $rmx_i\le i-j\le rmn_i\to j\in[i-rmn_i,i-rmx_i]$，此时查询区间 $\max$ 即可。

综合以上 2 种情况，开一个下标线段树使用线段树+扫描线，我们可以在 $O(N\log N)$ 解决一层的转移。

至于数组 $g$，考虑同时维护即可，转移的同时注意处理相等的情况，线段树 `pushup` 时特判一下相等即可。

时间复杂度为 $O(N\log^2 N)$，空间复杂度为 $O(N)$。


代码还是挺好写的：

```cpp
const int N=1e6+100,mod=1e9+7;
int n,L[N],R[N];
struct DP{
	int f,g;
	DP(int _f=-inf,int _g=0){f=_f,g=_g;}
}dp[N];
DP operator +(const DP X,const DP Y){
	if(X.f==Y.f) return DP(X.f,(X.g+Y.g>=mod)?X.g+Y.g-mod:X.g+Y.g);
	return (X.f>Y.f)?X:Y;
}
template<int SIZE> struct SGT{
	DP tr[SIZE<<2];
	void update(int x,int l,int r,int u,const DP &v){
		if(l==r){tr[x]=v; return;}
		int mid=l+r>>1;
		(mid>=u)?update(ls(x),l,mid,u,v):update(rs(x),mid+1,r,u,v);
		tr[x]=tr[ls(x)]+tr[rs(x)];
	}
	DP query(int x,int l,int r,int L,int R){
		if(l>r||L>R) return DP(-inf,0);
		if(L<=l&&r<=R) return tr[x];
		int mid=l+r>>1;DP res=DP();
		if(mid>=L) res=query(ls(x),l,mid,L,R);
		if(mid<R) res=res+query(rs(x),mid+1,r,L,R);
		return res;
	}
};
SGT<N>TR;
vector<pii> opt[N];
void cdq(int l,int r){
	if(l==r) return;
	int mid=l+r>>1;
	cdq(l,mid);
	int lmx=L[mid+1],lmn=R[mid+1];
	per(i,mid,l){
		if(lmx>lmn) break;
		if(i+lmx<=r&&i+lmn>=mid+1){
			opt[max(i+lmx,mid+1)].pb({i,1});
			opt[min(r,i+lmn)+1].pb({i,-1});
		}
		lmx=max(lmx,L[i]);
		lmn=min(lmn,R[i]);
	}
	int rmx=0,rmn=inf;
	rep(i,mid+1,r){
		for(auto op:opt[i]) TR.update(1,1,n,op.fi,(op.sc==1)?DP(dp[op.fi].f+1,dp[op.fi].g):DP(-inf,0));
		opt[i].clear();
		rmx=max(rmx,L[i]);
		rmn=min(rmn,R[i]);
		if(rmn>=rmx) dp[i]=dp[i]+TR.query(1,1,n,max(i-rmn,l),min(i-rmx,mid));
	}
	for(auto op:opt[r+1]) TR.update(1,1,n,op.fi,DP());
	opt[r+1].clear();
	cdq(mid+1,r);
}
signed main(){
	read(n);
	int minn=inf,maxx=0;
	rep(i,1,n)read(L[i],R[i]);
	rep(i,1,n){
		maxx=max(maxx,L[i]);minn=min(minn,R[i]);
		if(maxx<=i&&i<=minn) dp[i]=DP(1,1);
	}
	cdq(1,n);
	if(dp[n].f<=0) puts("NIE");
	else write(dp[n].f,' '),write(dp[n].g,'\n');
	return 0;
}
```
