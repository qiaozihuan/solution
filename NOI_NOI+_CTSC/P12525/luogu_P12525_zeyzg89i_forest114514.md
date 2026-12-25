我看了一下我的做法应该是在这篇题解写的时候所有可见的记录中最慢点最快的做法，最慢点只有一秒左右，而且空间是 $O(n\sqrt V)$ 的和 $O(V\sqrt n)$ 无关，而且我没有进行任何卡常，不然还能更快！！！

而且非常好写，没有一点细节没有一点卡常。

----

一眼对于 $p$ 根号分治。

----

- $p>B$

只用考虑 $O(\frac{V}{B})$ 种数在区间内的出现个数，注意到强制在线没法直接扫描线，一种 naive 的带 $\log$ 做法是直接对每个序列开一个桶然后二分。

实际上没必要，我们对序列分块设块长为 $C$，散块暴力做查询，这样每种数只用预处理 $O(\frac{n}{C})$ 个数的前缀信息，可以 $O(\frac{nV}{C})-O(\frac{V}{B}+C)$，可以适度平衡 $C$ 的时空常数。

一个比较唐的卡空间办法是注意到只有 $O(1)$ 种数的数量会大于 short 的存储范围，所以 $O(\frac{nV}{C})$ 的空间实际上是可以用 short 存的，不过本题空间限制很大所以不用搞。

所以能做到时间复杂度 $O(n\sqrt V+q(\sqrt V+\frac{V}{B}))$，空间 $O(n\sqrt V)$。

-----

- $p\leq B$

考虑只有 $O(B)$ 种不同的数。

我们按照模 $x$ 余 $y$ 分类，然后对每一类中的数按值域排序，然后拼在一起得到了一个 $O(nB)$ 的序列，我们对这个序列按 $B$ 分块，块内记录在 $1\sim \frac{n}{C}$ 每个序列块内有多少数，这样空间显然是 $O(n\sqrt n)$ 的，容易处理前缀和 $O(1)$ 查询整块信息。

考虑回答的时候我们先找到模 $x$ 余 $y$ 的数在大序列中的区间，特判在同一块内后，区间中至多两个散块容易处理，然后剩下的整块可以直接分讨和值域的包含关系，做到 $O(\frac{n}{B}+B)$ 单次查询。

这样空间复杂度 $O(nB+n\sqrt n)$，时间复杂度 $O(nB+q(\frac{n}{B}+B))$。

--------

于是平衡一下能做到时间复杂度 $O((n+q)\sqrt V)$，空间 $O(n\sqrt V+n\sqrt n)$ 。

```cpp
const int N=1e5+100,B=512,C=512,lim=256,S=(N+B-1)/B+10,V=2e5;
int n,q,BL,a[N],rk[N];
int cnt[N],las[N*2];
#define bl(x) (((x)-1)>>9)+1
#define pl(x) (((x)-1)<<9)+1
#define pr(x) min((x)<<9,V)
struct bl1{//每种数 
	int sz,pre[S];
	vector<int> pos;
	void init(){
		int cur=BL;
		sz=pos.size();
		per(i,sz-1,0){
			while(cur&&pr(cur)>=pos[i]) pre[cur]=pos[i],--cur;
		}		
		rep(i,1,cur) pre[cur]=0;
	}
	int query(int l,int r){
		return cnt[pre[r]]-cnt[pre[l-1]];
	}
}A[V+10];
struct bl2{
	short sum[N][S];
	int num[N*lim],tot[S];
	int L[lim+10][lim+10],R[lim+10][lim+10],buk[N];
	void init(){
		rep(i,1,n) rep(j,1,lim) R[j][a[i]%j]++;
		int cur=0;
		rep(i,1,lim) rep(j,0,i-1) L[i][j]=cur,cur+=R[i][j],R[i][j]=cur-1;
		rep(i,1,lim){
			rep(j,0,i-1) buk[j]=L[i][j]-1;
			rep(j,1,n) num[++buk[ a[rk[j]]%i ] ]=rk[j];
		}
		rep(t,0,n-1){
			rep(i,(t<<8),((t+1)<<8)-1) sum[t][bl(num[i])]++;
			rep(i,1,BL) sum[t][i]+=sum[t][i-1];
		}
	}
	int query(int x,int y,int l,int r,int vl,int vr){//%x=y 整块 l,r , 值域 vl,vr 
		int ll=L[x][y],rr=R[x][y];
		if(ll>rr) return 0;
		int pl=ll>>8,pr=rr>>8,res=0;
		if(pl==pr){
			rep(i,ll,rr) res+=(num[i]>=pl(l)&&num[i]<=pr(r)&&vl<=a[num[i]]&&a[num[i]]<=vr);
			return res;
		}
	
		rep(i,ll,(pl+1)*256-1) 
			res+=(num[i]>=pl(l)&&num[i]<=pr(r)&&vl<=a[num[i]]&&a[num[i]]<=vr);
		rep(i,(pr<<8),rr) 
			res+=(num[i]>=pl(l)&&num[i]<=pr(r)&&vl<=a[num[i]]&&a[num[i]]<=vr);
		rep(i,pl+1,pr-1){
			int ql=i*lim,qr=ql+lim-1;
			if(vl<=a[num[ql]]&&a[num[qr]]<=vr) res+=sum[i][r]-sum[i][l-1];//整块 
			else if(vl<=a[num[qr]]||a[num[ql]]<=vr||(a[num[ql]]<vl&&vr<a[num[qr]])){
				rep(j,ql,qr) res+=(num[j]>=pl(l)&&num[j]<=pr(r)&&vl<=a[num[j]]&&a[num[j]]<=vr);
			}
		}
		return res;
	}
}DS;
int query(int l,int r,int L,int R,int x,int y){
	int pl=bl(l),pr=bl(r),res=0;
	if(pl==pr){
		rep(i,l,r) res+=(a[i]>=L&&a[i]<=R&&a[i]%x==y);
		return res;
	}
	rep(i,l,pr(pl)) res+=(a[i]>=L&&a[i]<=R&&a[i]%x==y);
	rep(i,pl(pr),r) res+=(a[i]>=L&&a[i]<=R&&a[i]%x==y);
	if(pl+1<=pr-1){
		if(x>lim){
			for(int i=(L-y+x-1)/x*x+y;i<=R;i+=x) res+=A[i].query(pl+1,pr-1);
			return res;
		}
		return res+DS.query(x,y,pl+1,pr-1,L,R);
	}
	return res;
}
signed main(){
	int T_T;
	read(n,T_T),BL=(n+B-1)/B;
	rep(i,1,n){
		read(a[i]),rk[i]=i;
		A[a[i]].pos.pb(i);
		cnt[i]=(++las[a[i]]);
	}
	sort(rk+1,rk+1+n,[&](int x,int y){return a[x]<a[y];});
	rep(i,1,V) A[i].init();
	DS.init();
	read(q);
	int lasans=0;
	while(q--){
		int l,r,L,R,x,y;read(l,r,L,R,x,y);
		l^=(lasans*T_T),r^=(lasans*T_T);
		L^=(lasans*T_T),R^=(lasans*T_T);
		x^=(lasans*T_T),y^=(lasans*T_T);
		write(lasans=query(l,r,L,R,x,y),'\n');
	}
	return 0;
}
```
