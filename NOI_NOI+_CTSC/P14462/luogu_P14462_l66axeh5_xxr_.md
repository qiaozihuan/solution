好题。

首先根据贪心和直觉，我们肯定想要把所有的泡面都移动到当前存在泡面最多的桶里，这样我们就不用移动泡面最多的桶里的泡面了，但是这样不完善，可能会有 $\pm1$ 之类的奇偶性的问题，所以区间严格次大值也要考虑。

那么我们当前已经知道了要放到哪个桶里了，我们记剩下的序列桶中分别有泡面 $\{a_1,a_2,\cdots a_k\}$，不失一般性地假设 $a_1 \ge a_2 \cdots \ge a_k$。

此时我们考虑把已经确定的桶叫做万能桶，令其 $a_i = \infty$，那么对于移动的次数分为以下情况：
1. $a_1 \leq \sum_{i = 2} ^ k a_i$，此时最优策略是我们每次把最大的两桶选两个合并，放到万能桶里，如果 $\left (\sum_{i = 1} ^ k a_i \right) \bmod 2 = 0$，那么答案就是 $\frac{\sum_{i = 1} ^ k a_i}{2}$，否则答案为 $\frac{\left (\sum_{i = 1} ^ k a_i \right )+ 1}{2} + 1$，这里加 $2$ 是因为此时不能完美匹配，要从万能桶里面先取一个和 $a_1$ 匹配，放到 $n + 1$，然后新的和就变成了原来的和加一，变成了偶数。
2. $a_1 > \sum_{i = 2} ^ k a_i$，此时最优策略是先尽量让 $a_1$ 和后面的匹配，但是不放到万能桶里，放到 $n + 1$ 桶中，且需要保证 $a_1$ 始终大于等于 $\left (\sum_{i = 2} ^ k a_i\right ) + a_{n + 1}$，容易发现这样的总和是不变的，只会让 $a_1$ 不断减小，此时如果和是偶数，一定会满足 $a_1 = \left (\sum_{i = 2}  ^ k a_i\right) + a_{n + 1}$，两两匹配即可，否则我们此时再用万能桶里的一个数和 $a_1$ 匹配，这样也能满足 $a_1 = \left (\sum_{i = 2} ^ k a_i\right ) + a_{n + 1}$，两两匹配即可，容易发现这样的操作此时是 $a_1$ 步的。

所以我们总操作次数就是 $\max(a_1,\lfloor \frac{\left ( \sum_{i = 1} ^ k a_i \right ) + 1}{2} \rfloor + (\sum_{i = 1} ^ k a_i) \bmod 2)$。

对于 $r - l + 1 \ge 3$ 的情况，$k\ge 2$，上面的方法是适用的，下文再对 $r - l + 1 < 3$ 的情况进行分析。

1. $r - l + 1 = 1$，此时不需要移动，答案为 $0$。
2. $r - l + 1 = 2$，我们令 $A = \min(a_l,a_r),B = \max(a_l,a_r)$。
   - $A = 1,B = 1$，此时答案为 $1$。
   - $A = 1,B = 2$，此时答案为 $-1$。
   - $A > 1$，此时我们对 $A,B$ 进行一次操作，放到 $n + 1$ 的桶中，然后就变成了对 $A - 1,B - 1,2$ 求解，这个可以规约到 $r - l + 1\ge 3$ 的解决方法中。
   - $A = 1,B > 2$，此时我们对 $A,B$ 进行一次操作，放到 $n + 1$ 的桶中，此时变成了对 $B - 1,2$ 求解，由于 $B > 2$ 所以 $B - 1 > 1$，那么对 $B - 1,2$ 求解就规约到了 $A > 1$ 的问题中。

一个 corner case 是如果 $\left ( \sum_{i = l} ^ r [a_i = 1]\right ) = r - l + 1$，答案为 $\lfloor \frac{r - l + 1}{2}\rfloor$。

综上，我们可以使用线段树维护区间最大值，严格次大值，时间复杂度为 $\mathcal O(Tn\log n)$。

:::success[代码（注释写清楚了每一步的过程）]
```cpp
#include <bits/stdc++.h> 

#define int long long

constexpr int N = 3e5 + 5;

int a[N],n,q,sum[N];
struct node{
	int Max,sec_Max,Max_id = 0,sec_id = 0;
	node(){
		Max = sec_Max = Max_id = sec_id = 0;
	}
}tr[N << 2],Null;
inline void chkmax(int & x,int y){
	x = (y > x ? y : x);
}
inline void chkmin(int & x,int y){
	x = (y < x ? y : x);
}
node operator + (node a,node b){
	node c;
	if(a.Max > b.Max){
		c.Max = a.Max;
		c.Max_id = a.Max_id;
		c.sec_Max = std::max(a.sec_Max,b.Max);
		c.sec_id = (a.sec_Max > b.Max ? a.sec_id : b.Max_id);
	}
	else if(b.Max > a.Max){
		c.Max = b.Max;
		c.Max_id = b.Max_id;
		c.sec_Max = std::max(b.sec_Max,a.Max);
		c.sec_id = (b.sec_Max > a.Max ? b.sec_id : a.Max_id);
	}
	else{
		c.Max = a.Max;
		c.Max_id = a.Max_id;
		c.sec_Max = std::max(a.sec_Max,b.sec_Max);
		c.sec_id = (a.sec_Max > b.sec_Max ? a.sec_id : b.sec_id);
	}
	return c;
} 

struct segment_tree{
	inline int ls(int x){
		return x << 1;
	}
	inline int rs(int x){
		return x << 1 | 1;
	}
	inline void build(int x,int l,int r){
		tr[x] = Null;
		if(l == r){
			tr[x].Max = a[l];
			tr[x].Max_id = l;
			return;
		}
		int mid = (l + r) >> 1;
		build(ls(x),l,mid);
		build(rs(x),mid + 1,r);
		tr[x] = tr[ls(x)] + tr[rs(x)];
	}
	inline node query(int x,int l,int r,int ql,int qr){
		if(ql > qr){
			return Null;
		}
		if(ql <= l && qr >= r){
			return tr[x];
		}
		int mid = (l + r) >> 1;
		if(qr <= mid) return query(ls(x),l,mid,ql,qr);
		if(ql > mid) return query(rs(x),mid + 1,r,ql,qr);
		return query(ls(x),l,mid,ql,qr) + query(rs(x),mid + 1,r,ql,qr);
	}
}tree;

inline int calc(int x,int s){
	return std::max(x,(s + x + 1) / 2 + (s + x) % 2);
}
inline void solve(){
	std::cin >> n >> q;
	for(int i = 1; i <= n; ++ i){
		std::cin >> a[i];
		sum[i] = sum[i - 1] + a[i];
	}
	tree.build(1,1,n);
	while(q -- ){
		int l,r,ans = 1e18;
		std::cin >> l >> r;
		if(r - l + 1 >= 3){
			node res = tree.query(1,1,n,l,r);
			if(res.Max <= 1){
				std::cout << (r - l + 1) / 2 << '\n';
			}
			else{
				// 1. 让最大值成为基准
				int Max = std::max(tree.query(1,1,n,l,res.Max_id - 1).Max,tree.query(1,1,n,res.Max_id + 1,r).Max);
				chkmin(ans,calc(Max,sum[r] - sum[l - 1] - res.Max - Max));
				// 2. 让严格次大值成为基准
				// 此时剩余的最大值一定是 l ~ r 的最大值
				if(res.sec_id){
					chkmin(ans,calc(res.Max,sum[r] - sum[l - 1] - res.Max - res.sec_Max));
				}
				std::cout << ans << '\n';
			}
		}else{
			if(r - l + 1 == 1){
				std::cout << 0 << '\n';
			}
			else{
				int A = a[l],B = a[r],step = 0;
				if(A > B) std::swap(A,B);
				if(A == 1 && B == 1){
					std::cout << 1 << '\n';
				}
				else if(A == 1 && B == 2){
					std::cout << -1 << '\n';
				}
				else if(A == 1){
					++ A; -- B;
					++ step;
					// 把 A 和 B 分别放一个，变成 2 和 B - 1，把 A 看做 2，B 看做 B - 1 
				}
				
				if(A > 1){
					int C = 2;
					-- A; -- B;
					++ step;
					// 把 A,B 分别放一个到 C 
					// 1. 把 A 作为放的地方
					chkmin(ans,calc(std::max(B,C),std::min(B,C)));
					// 2. 把 B 作为放的地方
					chkmin(ans,calc(std::max(A,C),std::min(A,C)));
					// 3. 把 C 作为放的地方
					chkmin(ans,calc(std::max(A,B),std::min(A,B))); 
					std::cout << ans + step << '\n'; 
				}
			}
		}
	}
}
signed main(){
	std::ios::sync_with_stdio(false);
	std::cin.tie(nullptr);
	int T;
	std::cin >> T;
	while(T -- ){
		solve();
	}
	return 0;
}
```
:::
