你说的对，但是我们 bitset 玩家这道题可以时间 $O(\frac{n^2}{w}+n\sqrt{n})$ 空间 $O(\frac{n\sqrt n\log_2n}{w})$ 在线做（由于洛谷逆天的最优解时间计算显得比 $O(n^\frac{5}{3})$ 的带修莫队劣），这就是 bitset 带给我的底气。

具体做法看其他题解，我们主要讲一下 bitset 如何维护。

我们要维护区间出现偶数次的数的集合和区间出现过的数集合（最后的答案用两个 `_Find_next`）。偶数的不太好维护，我们维护奇数的然后再与区间出现过的数集合做个对称差即可。

对于维护区间出现奇数次的数，加入一个数就是 bitset 在这个数的位置上进行异或，考虑前缀异或。设块长为 $S$，我们直接 $O(\frac{nS}{w})$ 维护前缀异或，单点修改的话是 $O(S)$ 的，区间查的话做个差分并对散块暴力是 $O(\frac{n}{S}+\frac{n}{w})$。$S$ 取 $\sqrt n$，则时间复杂度为 $O(\frac{n^2}{w}+n\sqrt{n})$，空间复杂度为 $O(\frac{n\sqrt n}{w})$。

对于维护区间出现的数还带修属实有点困难，加入一个数就是 bitset 在这个数的位置上进行或，我们不妨上 ST 表。设块长为 $B$，我们直接预处理 $O(\frac{nB\log_2B}{w})$ 的 ST 表。ST 表是可以轻松做到 $O(B)$ 单点修的，区间查的话查询整块并对散块暴力是 $O(\frac{n}{B}+\frac{n}{w})$ 的。$B$ 取 $\sqrt n$，则时间复杂度为 $O(\frac{n^2}{w}+n\sqrt n)$，空间复杂度 $O(\frac{n\sqrt n\log_2n}{w})$。空间因为带一个 $\frac{1}{2}$ 的常数，所以其实是比较小的。

代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
//此处省略快读
constexpr int N=1e5+5;
constexpr int block=300;
bitset<N>t1[N/block+2],t2[11][N/block+2],s1,s2;
unordered_map<int,int>ma[N/block+2];
int n,m,a[N],bl[N],L[N/block+2],R[N/block+2],blcnt;
inline bitset<N>qu(int l,int r){
	int k=__lg(r-l+1);
	return t2[k][l]|t2[k][r-(1<<k)+1];
}
inline void solve1(int p,int x){
	for(int i=bl[p];i<=blcnt;++i)t1[i].flip(a[p]),t1[i].flip(a[p]+x);
	if(!(--ma[bl[p]][a[p]])){
		t2[0][bl[p]].reset(a[p]);
		for(int i=1;(1<<i)<=blcnt;++i){
			for(int j=max(1,bl[p]-(1<<i)+1);j+(1<<i)-1<=blcnt&&j<=bl[p];++j){
				(t2[i-1][j][a[p]]||t2[i-1][j+(1<<(i-1))][a[p]])?(1):(t2[i][j].reset(a[p]));
			}
		}
	}a[p]+=x;
	if(!(ma[bl[p]][a[p]]++)){
		t2[0][bl[p]].set(a[p]);
		for(int i=1;(1<<i)<=blcnt;++i){
			for(int j=max(1,bl[p]-(1<<i)+1);j+(1<<i)-1<=blcnt&&j<=bl[p];++j){
				(t2[i-1][j][a[p]]||t2[i-1][j+(1<<(i-1))][a[p]])?(t2[i][j].set(a[p])):(1);
			}
		}
	}
}
inline void query1(int l,int r){
	if(bl[l]+1>=bl[r]){
		s1.reset();
		for(int i=l;i<=r;++i)s1.flip(a[i]);
		return;
	}
	s1=t1[bl[r]-1]^t1[bl[l]];
	for(int i=R[bl[l]];i>=l;--i)s1.flip(a[i]);
	for(int i=L[bl[r]];i<=r;++i)s1.flip(a[i]);
}
inline void query2(int l,int r){
	if(bl[l]+1>=bl[r]){
		s2.reset();
		for(int i=l;i<=r;++i)s2.set(a[i]);
		return;
	}
	s2=qu(bl[l]+1,bl[r]-1);
	for(int i=R[bl[l]];i>=l;--i)s2.set(a[i]);
	for(int i=L[bl[r]];i<=r;++i)s2.set(a[i]);
}
inline void solve2(int l,int r,int p,int q){
	int ans=0;
	query1(l,r),query2(l,r);s1^=s2;
	s1[p]?(ans=p):(ans=s1._Find_next(p));
	if(ans>q){cout<<-1<<'\n';return;}
	ans=s2._Find_next(ans);
	if(ans>q)cout<<-1<<'\n';
	else cout<<ans<<'\n';
}
signed main(){
	cin>>n>>m;
	for(int i=1;i<=n;++i)cin>>a[i];
	for(int i=1;i<=block;++i)bl[i]=1;for(int i=block+1;i<=n;++i)bl[i]=bl[i-block]+1;
	blcnt=bl[n];for(int x=1;x<=bl[n];++x){
		L[x]=(x-1)*block+1,R[x]=min(x*block,n);
		t1[x]=t1[x-1];
		for(int i=L[x];i<=R[x];++i)
		t1[x].flip(a[i]),t2[0][x].set(a[i]),++ma[x][a[i]];
	}
	for(int i=1;(1<<i)<=blcnt;++i){
		for(int j=1;j+(1<<i)-1<=blcnt;++j){
			t2[i][j]=t2[i-1][j]|t2[i-1][j+(1<<(i-1))];
		}
	}
	int op,l,r,p,q,x;
	for(int i=1;i<=m;++i){
		cin>>op,op==1?(cin>>p>>x,solve1(p,x)):(cin>>l>>r>>p>>q,solve2(l,r,p,q));
	}
	return 0;
}
```
