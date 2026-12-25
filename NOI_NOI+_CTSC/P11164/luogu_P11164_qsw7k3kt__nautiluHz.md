线性做法。

因为计数部分大家都讲的比较清楚，所以只讲判定部分和求区间 max。

我们知道，一个区间 $[L,R]$ 合法，可以刻画成下面两个条件：

1. 不存在 $L\le i<j<k \le R$，使得 $p_i > p_j > p_k$。

1. $\forall L\le i<j\le R \land p_i > p_j$，有 $p_j < \min_{k \notin [L,R]} p_k$。

先考虑条件 1。

手膜一下，可以把条件 1 刻画成，**去掉区间内的前缀 max 之后，剩下的元素单增**。

显然，条件 1 满足单调性。那我们直接双指针，对每个 $R$，找一个最小的 $L$，记为 $lp_R$，使得 $[lp_R, R]$ 合法。

不妨直接维护出当前区间内的前缀 max 序列和非前缀 max 序列。

在右边加入点是好做的，难点在怎么让左端点往右缩。

尝试分析一下。

左端点向右移动时，我们会把前缀 max 序列里的第一个元素扔掉，然后把非前缀 max 序列里在下一个前缀 max 之前的元素补进来，变成新的前缀 max。

特别的，若前缀 max 序列空了，则非前缀 max 序列就是新的前缀 max 序列了。

也就是说，我们需要尾插，头删，头插。用两个 deque 维护这个可以直接做到线性。

那条件 1 就做完了，接下来是条件 2。

$\min_{k \notin [L,R]} p_k$ 是容易做到线性的。

默认当前区间 $[L,R]$ 满足条件 1，即 $lp_R \le L$。

那么我们注意到一件事情，条件 2 中，最大的那个 $p_j$，只可能是不存在，或是上面双指针的过程中，右指针为 $R$ 时非前缀 max 序列的最后一项。

原因是，在满足条件 1 时，非前缀 max 序列也是**单增**的。并且，当最后一个大于非前缀 max 序列的最后一项的数不在查询区间内时，当前区间一定是单增的，也就是不存在条件 2 中的 $p_j$。

所以双指针时，我们对每个 $R$，把当前非前缀 max 序列中的最后一项记下来。在加入点时，若当前点被挤到了非前缀 max 序列，也把挤掉它的数的下标记下来。

用这些就可以判条件 2 了。

最后的瓶颈是区间 max。

因为我们已经满足了条件 1，所以只需要取右端点为 $R$ 时，前缀 max 序列的最后一项和非前缀 max 的最后一项，看哪个在查询区间里就行了。

于是我们就线性了！

::::success[code]

```cpp
#include<bits/stdc++.h>
template<class T>inline bool chkmx(T&x, const T&v) {return x<v?x=v,1:0; }
template<class T>inline bool chkmn(T&x, const T&v) {return x>v?x=v,1:0; }
#define F(i,j,k) for(auto i=(j); i<=(k); i++)
#define G(i,j,k) for(auto i=(j); i>=(k); i--)
using ll = long long;
using namespace std;

void El_Psy_Congroo() {
	cin.tie(0) -> sync_with_stdio(0);
//	freopen(".in", "r", stdin);
//	freopen(".out", "w", stdout);
}

const int N = 3e5+5, mod = 1e9+7;

ll qpow(ll x, ll k=mod-2) {
	ll as=1; for(; k; k>>=1, x=x*x%mod) if(k&1) as=as*x%mod;
	return as;
}
ll Fc[N+N], Iv[N+N];
void inip(int n=N+N-1) {
	Fc[0]=1;
	F(i,1,n) Fc[i] = Fc[i-1]*i%mod;
	Iv[n] = qpow(Fc[n]);
	G(i,n,1) Iv[i-1] = Iv[i]*i%mod;
}
inline int C(int n, int m) {
	return n<0 || m<0 || n<m? 0: Fc[n]*Iv[m]%mod*Iv[n-m]%mod; 
}

int n, p[N], q;
int pmn[N], bmn[N], st[N], lp[N], mx[N], smx[N], bt[N];

void mian(int Ca) {
	cin>>n;
	F(i,1,n) cin>>p[i];
	inip(n+n);
	
	pmn[0]=bmn[n+1] = n+1;
	F(i,1,n) pmn[i] = min(pmn[i-1], p[i]);
	G(i,n,1) bmn[i] = min(bmn[i+1], p[i]);
	
	deque<int> q1, q2;
	q1.push_back(1), lp[1]=mx[1]=1;
	F(r,2,n) {
		while(p[q1.back()] > p[r] && q2.size() && p[q2.back()] > p[r]) {
			q1.pop_front();
			int i = q1.size()? q1.front(): n+1, tp=0;
			while(q2.size() && q2.front()<i) st[++tp] = q2.front(), q2.pop_front();
			G(j,tp,1) q1.push_front(st[j]);
		}
		if(p[q1.back()] < p[r]) q1.push_back(r);
		else q2.push_back(r), bt[r] = q1.back();
		lp[r] = q1.front();
		mx[r] = q1.back();
		smx[r] = q2.size()? q2.back(): 0;
	}
	
	cin>>q;
	F(i,1,q) {
		int l,r; cin>>l>>r;
		int u=smx[r];
		if(lp[r]>l || (bt[u]>=l && p[u] > min(pmn[l-1], bmn[r+1]))) cout<<"0\n";
		else {
			int m = mx[r]>=l? p[mx[r]]: p[u], k=r-l+1;
			cout<<(C(n-m+n-k, n-m) - C(n-m+n-k, n-m-1) + mod)%mod<<'\n';
		}
	}
}
/*
*/
signed main() {
	El_Psy_Congroo();
	int Ca=0, Ti=1; for(; Ti--; ) mian(Ca);
	return 0;
}
```

::::
