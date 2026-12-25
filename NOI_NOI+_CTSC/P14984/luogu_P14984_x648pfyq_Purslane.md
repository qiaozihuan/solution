记 $f(c,t)$ 为：初始位置为 $c$ 的奶牛，时刻 $t$ 结束后处于的位置。

在 Ag 组某一道题中我们知道：可以 $O(\log V)$ 的求出 $f(c,t)$。具体而言，我们发现 $a_t = f(c,t)$（$t \le V$）可以拆分为 $O(\log V)$ 段公差为 $-1$ 的等差数列。

等差数列拆分的具体过程写作：记 $t_0$ 表示这一段等差数列起始位置的前一个，$v$ 表示等差数列初始值加一（当 $t < 2c$ 的时候 $f(c,t)=c$，不考虑这一段）；则初始状态下 $(t_0,v) = (2c-1,c)$。则 $f(c,t_0+1)\sim f(c,t_0+v)$ 是等差数列，且 $f(c,t') = v-(t'-t_0) = v+t_0-t'$；新的 $(t'_0,v')=(t_0+v,\lfloor(t_0+v+1)/2 \rfloor +1)$。

展示代码（代码中的 `lim` 表示 $t_0$）：

```cpp
int calc_pos(int pos,int t) {
	if(t<2*pos) return pos;
	if(pos==0&&t==1) return 0;
	int lim=2*pos-1,v=pos;
	if(pos==0) lim=1,v=2;
	while(1) {
		if(t<=lim+v) return v-(t-lim);
		lim+=v,v=(lim+1)/2+1;
	}
}
```

特判掉 $0$ 之后，发现对于第 $k$ 段等差数列，$t_0 = g_k(c),v=h_k(c)$ 是关于 $c$ 的单调函数，并且 $0,1,2,\cdots$ 所处的等差数列段数也应该是单调不降的。

因此对于每个连续段，$f(c,t)$ 关于 $c$ 是单调的。我们只需要求出若干个界，就可以知道哪些数介于 $l_2$ 和 $r_2$ 之间。

先二分每一段，再在每一段内部二分，就可以做到 $O(q \text{ polylog}(V))$，能拿不少分。

我们希望处于第 $k$ 段等差数列，用上面的二元组表示就是：第 $k-1$ 段的（第 $0$ 段记为 $(2c-1,c)$）$(t_0,v)$ 恰好有 $t_0+v \ge t$。记第 $k$ 段的 $t_0$ 为 $T_k$，发现 $t_0+v= T_k$，也就是只需要满足 $T_k \ge t$。

我们观察 $T_k \ge t$，实际上当 $k \ge 2$ 的时候有 $T_k = T_{k-1} + \lfloor (T_{k-1}+1)/2 \rfloor + 1$，所以可以解不等式推出 $T_{k-1} \ge t'$，以此类推一直可以推出 $3c-1 = T_1 \ge t'$，即可解出 $c$ 的范围。

而如果希望 $f(c,t) \ge p$，在段数给定为 $k$ 的时候等价于 $T_k \ge t+p$。我们把限制拆成 $\#[f(c,t) \ge l_2] - \#[f(c,t) \ge r_2+1]$，发现相当于给定了三个数 $a_1 = t$、$a_2 = t+l_2$、$a_3 = t+r_2+1$，你要对每个 $k \le O(\log V)$ 求解 $T_k \ge a_i$。

每次都单独做一次是 $O(q \log^2 V)$ 的，但是观察单独做一次的过程，有很多重复的（本质上进行 $k-1$ 次 $a \leftarrow \lfloor (2a-1)/3 \rfloor$，只有最后一次不一样），因此容易做到 $O(q \log V)$。

代码：

```cpp
#include<bits/stdc++.h>

#define int long long

#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
inline int calc_pos(const int pos,const int t) {
	if(t<2*pos) return pos;
	if(pos==0&&t==0) return 0;
	if(pos==0&&t==1) return 0;
	int lim=1,v=2;
	while(1) {
		if(t<=lim+v) return v-(t-lim);
		lim+=v,v=(lim+1)/2+1;
	}
}

int T,l1,r1,l2,r2,t;
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>T;
	while(T--) {
		cin>>l1>>r1>>l2>>r2>>t;
		int res=0;
		if(l1==0) {
			int pos=calc_pos(0,t);
			if(l2<=pos&&pos<=r2) res++;
			l1++;
		}
		int lim=r1+1,ar[4]={t,t+l2,t+r2+1}; 
		ffor(i,0,105) {
			int L=ar[0]/3+1,x=ar[1]/3+1,y=ar[2]/3;
			if(i==0) L=ar[0]/2+1,x=max(L,l2),y=r2;
			L=min(L,lim);
			int ll=max(l1,x),rr=min(lim-1,y);
			if(ll<=rr) res+=rr-ll+1;
			lim=L;
			if(i>=1) ffor(o,0,2) ar[o]=max(0ll,(ar[o]*2-1)/3);
		}
		cout<<res<<'\n';
	}
	return 0;
}
```
