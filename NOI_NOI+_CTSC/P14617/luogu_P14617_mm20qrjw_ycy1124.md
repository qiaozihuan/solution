很有意思的思维题。
### 思路
考虑 $1$ 操作，其实就是每次给所有人的房间号 $\times 2$ 或者 $+1$。

考虑 $2$ 操作，首先不难发现，当前第 $k$ 小的房间就是初始第 $k$ 小的房间，因此结合 $1$ 操作线段树维护一下即可。

考虑 $3$ 操作，我们肯定不能维护每个位置的团队，因此考虑其他做法。考虑倒推，每次我们的房间位置要么就能确定团队，要么位置 $\div 2$，要么 $-k$。不难想到 $\div 2$ 操作肯定不会超过 $\log x$ 次，因此考虑维护 $\div 2$ 的位置和 $-k$ 的前缀和，这样就可以二分找到 $-k$ 的答案。此时还有一种情况就是 $x = 0$，此时我们 $\div 2$ 不变，因此需要找到前面第一次 $- k$ 的位置，这个很好处理。

具体实现见代码。

### 代码
```cpp
#include<bits/stdc++.h>
#define int long long

using namespace std;

const int N = 3e5 + 5, mod = 1e9 + 7;

int n, len, K[N], qzh[N], a[N], tot, las[N];

struct Node {// 很简单的线段树，这里不多讲。
	int l, r, add, mul;
} tr[N << 2];

#define ls(p) (p << 1)
#define rs(p) (p << 1 | 1)
#define mid (tr[p].l + tr[p].r >> 1)

__inline__ void Build(int p, int l, int r) {
	tr[p].l = l, tr[p].r = r;
	tr[p].mul = 1;
	
	if(tr[p].l == tr[p].r) {
		return;
	}
	
	Build(ls(p), l, mid);
	Build(rs(p), mid + 1, r);
}

__inline__ void Push_Down(int p) {
	tr[ls(p)].add *= tr[p].mul;
	tr[ls(p)].add += tr[p].add;
	tr[rs(p)].add *= tr[p].mul;
	tr[rs(p)].add += tr[p].add;
	tr[ls(p)].mul *= tr[p].mul;
	tr[rs(p)].mul *= tr[p].mul;
	tr[ls(p)].add %= mod;
	tr[rs(p)].add %= mod;
	tr[ls(p)].mul %= mod;
	tr[rs(p)].mul %= mod;
	tr[p].add = 0, tr[p].mul = 1;
}

__inline__ void Push_Mul(int p, int l, int r) {
	if(tr[p].l >= l && tr[p].r <= r) {
		tr[p].add = tr[p].add * 2 % mod;
		tr[p].mul = tr[p].mul * 2 % mod;
		return;
	}
	
	Push_Down(p);
	
	if(l > mid) {
		Push_Mul(rs(p), l, r);
	}
	else if(r <= mid) {
		Push_Mul(ls(p), l, r);
	}
	else {
		Push_Mul(ls(p), l, r);
		Push_Mul(rs(p), l, r);
	}
}

__inline__ void Push_Add(int p, int l, int r, int k) {
	if(tr[p].l >= l && tr[p].r <= r) {
		tr[p].add += k;
		tr[p].add %= mod;
		return;
	}
	
	Push_Down(p);
	
	if(l > mid) {
		Push_Add(rs(p), l, r, k);
	}
	else if(r <= mid) {
		Push_Add(ls(p), l, r, k);
	}
	else {
		Push_Add(ls(p), l, r, k);
		Push_Add(rs(p), l, r, k);
	}
}

__inline__ int Query(int p, int k, int g) {
	if(tr[p].l == tr[p].r) {
		int x;
		
		if(K[k] == 0 && k != 0) {
			x = (2 * g - 1);
		}
		else {
			x = g - 1;
		}
		
//		cout << x << ' ' << tr[p].mul << ' ' << tr[p].add << '\n';
		return (x * tr[p].mul + tr[p].add) % mod;
	}
	
	Push_Down(p);
	
	if(k > mid) {
		return Query(rs(p), k, g);
	}
	else {
		return Query(ls(p), k, g);
	}
}

#undef mid

signed main() {
//	freopen("qwq.in", "r", stdin);
//	freopen("qwq.out", "w", stdout);
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	cin >> n;
	
	Build(1, 0, n);
	
	for(int i = 1; i <= n; i ++) {
		int op;
		cin >> op;
		
		if(op == 1) {
			int k;
			cin >> k;
			
			if(k == 0) {
				Push_Mul(1, 0, len);
				a[++ tot] = len + 1;
				qzh[len + 1] = 0;
				las[len + 1] = las[len];
			}
			else {
				Push_Add(1, 0, len, k);
				qzh[len + 1] = qzh[len] + k;
				las[len + 1] = len + 1;
			}
			
			len ++;
			K[len] = k;
		}
		else if(op == 2){
			int k, g;
			cin >> k >> g;
			cout << Query(1, k, g) << '\n';
		}
		else {
			int k;
			cin >> k;
			int tmp = len, tmp1 = tot, ans = 0;
			
			while(tmp) {
				if(k == 0) {// 如果要找的房间号为 0，则直接找到前一个 -k
					ans = las[tmp];
					break;
				}
				
				if(K[tmp] == 0) {
					if(k & 1) {// 找到答案
						ans = tmp;
						break;
					}
					else {// 房间号除二
						k >>= 1;
					}
					
					tmp --;
					tmp1 --;
				}
				else {
					if(qzh[tmp] > k) {// 如果答案在这
						int l = a[tmp1] + 1, r = tmp;// 二分
						
						while(l <= r) {
							int mid = (l + r >> 1);
							
							if(qzh[tmp] - qzh[mid - 1] > k) {
								ans = mid;
								l = mid + 1;;
							}
							else {
								r = mid - 1;
							}
						}
						
						break;
					}
					else {// 否则减掉
						k -= qzh[tmp];
					}
					
					tmp = a[tmp1];// 中间的 -k 已经考虑完了
				}
			}
			
			cout << ans << '\n';
		}
	}
	
	return 0;
}
```
