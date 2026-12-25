$O(n+m(\sqrt n+\log V))$ 做法。

首先一次查询只有 $O(\log V)$ 个支配对，这个其它题解都讲过了。

现在变成 $O(m)$ 次区间加和 $O(m\log V)$ 次区间 $\max$。而分块是可以做到 $O(\sqrt n)$ 区间加 $O(1)$ 区间 $\max$ 的。

方法是：首先需要一种 $O(n)-O(1)$ RMQ（我用的[这个](https://www.luogu.com.cn/article/ey6cxlv5)），以 $B$ 为块长分块。对每个块开 $B$ 大小的该结构，再对每块的最值开一个 $\dfrac nB$ 大小的该结构。修改时重构两个结构。

坑点：维护最大值位置时要维护最左的（最右的也行）。

```cpp
#include<bits/stdc++.h>
using namespace std;

#define fi first
#define se second
#define rep(i,a,b) for(int i = (a);i <= (b);++i)
#define Rep(i,a,b) for(int i = (a);i >= (b);--i)

int read(){
	int x = 0;
	bool f = 0;
	char c = getchar();
	for(;!isdigit(c);c = getchar()) f |= c == '-';
	for(;isdigit(c);c = getchar()) x = x * 10 + c - '0';
	return f ? -x : x;
}

using ll = long long;
using ull = unsigned long long;
using pr = pair<int,int>;

const int N = 1e6 + 5,M = 2e3 + 5,W = 64;

int n,q,P,VP;
ll ans;

namespace {
	int B,C,a[N],bl[N],bg[N],ed[N],tag[N];

	struct DS{
		int n,C,a[M],bl[M],bg[M],ed[M],st[5][20],stk[M],pre[M],suf[M];
		ull val[M];
		
		int cmp(int i,int j){ return pr(a[i],i) > pr(a[j],j) ? i : j; }
		
		void init(int n1){
			n = n1,C = (n - 1) / W + 1;
			rep(i,1,C){
				bg[i] = ed[i - 1] + 1,ed[i] = i == C ? n : ed[i - 1] + W;
				rep(j,bg[i],ed[i]) bl[j] = i;
			}
		}
		
		void build(){
			rep(i,1,C){
				int tp = 0;
				rep(j,bg[i],ed[i]){
					st[0][i] = j == bg[i] ? j : cmp(j,st[0][i]);
					val[j] = j == bg[i] ? 0 : val[j - 1];
					for(;tp && cmp(j,bg[i] + stk[tp]) == j;--tp) val[j] ^= 1ull << stk[tp];
					val[j] ^= 1ull << (stk[++tp] = j - bg[i]);
				}
			}
			rep(j,1,4) rep(i,1,C - (1 << j) + 1)
				st[j][i] = cmp(st[j - 1][i],st[j - 1][i + (1 << (j - 1))]);
		}
		
		int qry(int l,int r){
			if(bl[l] == bl[r]) return l + __builtin_ctzll(val[r] >> (l - bg[bl[l]]));
			int x = cmp(qry(l,ed[bl[l]]),qry(bg[bl[r]],r));
			if(bl[l] + 1 < bl[r]){
				int i = __lg(bl[r] - bl[l] - 1);
				x = cmp(x,cmp(st[i][bl[l] + 1],st[i][bl[r] - (1 << i)]));
			}
			return x;
		}
	} T[M];
	
	void init(){
		B = sqrt(n),C = (n - 1) / B + 1;
		rep(i,1,C){
			bg[i] = ed[i - 1] + 1,ed[i] = i == C ? n : ed[i - 1] + B;
			rep(j,bg[i],ed[i]) T[i].a[j - bg[i] + 1] = a[j],bl[j] = i;
			T[i].init(ed[i] - bg[i] + 1),T[i].build(),T[0].a[i] = *max_element(a + bg[i],a + ed[i] + 1);
		}
		T[0].init(C),T[0].build();
	}
	
	void upd0(int l,int r,int x){
		int j = bl[l];
		rep(i,l,r) a[i] += x,T[j].a[i - bg[j] + 1] += x;
		T[bl[l]].build(),T[0].a[j] = *max_element(a + bg[j],a + ed[j] + 1) + tag[j];
	} 
	
	void upd(int l,int r,int x){
		if(bl[l] == bl[r]) upd0(l,r,x);
		else {
			upd0(l,ed[bl[l]],x),upd(bg[bl[r]],r,x);
			rep(i,bl[l] + 1,bl[r] - 1) tag[i] += x,T[0].a[i] += x;
		}
		T[0].build();
	}
	
	pr qry0(int l,int r){
		int p = T[bl[l]].qry(l - bg[bl[l]] + 1,r - bg[bl[l]] + 1) + bg[bl[l]] - 1;
		return pr(a[p] + tag[bl[l]],p);
	}
	
	pr qry(int l,int r){
		if(bl[l] == bl[r]) return qry0(l,r);
		pr x = max(qry0(l,ed[bl[l]]),qry0(bg[bl[r]],r));
		if(bl[l] + 1 < bl[r]){
			int y = T[0].qry(bl[l] + 1,bl[r] - 1);
			x = max(x,qry0(bg[y],ed[y]));
		}
		return x;
	}
}

void sol(int l,ll vp,int p,int r){
	if(l + 1 < p) ans = max(ans,vp + qry(l + 1,p - 1).fi + VP);
	if(p < r){
		auto[vq,q] = qry(p + 1,r);
		if(p == P || vp * 2 > vq + VP) sol(p,vq,q,r);
		else ans = max(ans,vp + vq + VP);
	}
	if(l - 1 > p) ans = max(ans,vp + qry(p + 1,l - 1).fi + VP);
	if(p > r){
		auto[vq,q] = qry(r,p - 1);
		if(p == P || vp * 2 > vq + VP) sol(p,vq,q,r);
		else ans = max(ans,vp + vq + VP);
	}
}

int main(){
	n = read(),q = read();
	rep(i,1,n) a[i] = read();
	init();
	rep(i,1,q){
		int o = read(),l = read(),r = read();
		if(o == 2) upd(l,r,read());
		else {
			tie(VP,P) = qry(l,r),ans = -1e18,sol(P,VP,P,r),sol(P,VP,P,l);
			if(ans == -1e18) puts("No");
			else printf("%lld\n",ans);
		}
	}
	return 0;
}
```
