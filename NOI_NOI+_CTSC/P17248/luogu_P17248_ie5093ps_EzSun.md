不难发现在绝大部分情况下乘法的贡献都是要比异或要优秀的多的，这引导我们去考虑在什么情况下进行异或会比乘法更为优秀，发现仅当 $a_i=0$ 或 $a_i=1$ 时异或可能优于乘法。

$a_i=0$ 是好处理的，直接异或即可。重点在 $a_i=1$ 的处理上。$a_i=1$ 的异或比乘法更优当且仅当其与偶数异或，可以使偶数的大小增加 $1$。那么区间最优的答案就必然要尽量将所有 $1$ 与偶数异或。

推一下式子就可以得到 $1$ 与区间内较小的偶数异或时贡献会更大。那我们便要维护区间奇数乘积，区间偶数乘积，区间若干个较小的偶数加一乘积，考虑主席树维护，复杂度 $O(n \log n)$。

实现时要注意 $a_i=P$ 或 $a_i=P-1$ 的情况，这种情况下不存在乘法逆元，要特殊处理，赛时挂这里了。

## Code:
```cpp
#include<bits/stdc++.h>
using namespace std;
using ll = long long;
const int N = 5e5 + 7, P = 998244353;
int n, q;
int root[N];
ll a[N];
ll s[N], mul[N];
int c0[N], c1[N], c_1[N];
ll lis[N];
int len;
ll fpow(ll x, ll y = P - 2){
	ll sum = 1;
	while(y){
		if(y & 1) sum = sum * x % P;
		x = x * x % P;
		y >>= 1;
	}
	return sum;
}
struct Forever_Tree{
	struct ft{
		int ls, rs;
		int sum;
		ll mul1, mul0;
	}t[N * 20];
	int tot = 0;
	int update(int pre, int pl, int pr, int p){
		int rt = ++tot;
		t[rt] = t[pre];
		t[rt].sum++;
		if((lis[p] + 1) % P != 0) t[rt].mul1 = 1ll * t[pre].mul1 * (lis[p] + 1) % P;
		else t[rt].mul1 = t[pre].mul1;
		if(lis[p] % P != 0) t[rt].mul0 = 1ll * t[pre].mul0 * lis[p] % P;
		else t[rt].mul0 = t[pre].mul0;
		if(pl == pr) return rt;
		int mid = (pl + pr) >> 1;
		if(p <= mid) t[rt].ls = update(t[pre].ls, pl, mid, p);
		else t[rt].rs = update(t[pre].rs, mid + 1, pr, p);
		return rt;
	}
	ll query1(int pre, int rt, int pl, int pr, int k){
		if(pre == rt) return 1;
		if(!k) return 1;
		if(pl == pr) return fpow((lis[pl] + 1) % P, k);
		int x = t[rt].sum - t[pre].sum;
		if(x == k){
			return 1ll * t[rt].mul1 * fpow(t[pre].mul1) % P;
		}
		int mid = (pl + pr) >> 1;
		x = t[t[rt].ls].sum - t[t[pre].ls].sum;
		if(k <= x) return query1(t[pre].ls, t[rt].ls, pl, mid, k);
		else{
			return 1ll * query1(t[pre].ls, t[rt].ls, pl, mid, x) * query1(t[pre].rs, t[rt].rs, mid + 1, pr, k - x) % P;
		}
	}
	ll query0(int pre, int rt, int pl, int pr, int k){
		if(pre == rt) return 1;
		if(!k) return 1;
		if(pl == pr) return fpow(lis[pl] % P, k);
		int x = t[rt].sum - t[pre].sum;
		if(x == k){
			return 1ll * t[rt].mul0 * fpow(t[pre].mul0) % P;
		}
		int mid = (pl + pr) >> 1;
		x = t[t[rt].ls].sum - t[t[pre].ls].sum;
		if(k <= x) return query0(t[pre].ls, t[rt].ls, pl, mid, k);
		else{
			return 1ll * query0(t[pre].ls, t[rt].ls, pl, mid, x) * query0(t[pre].rs, t[rt].rs, mid + 1, pr, k - x) % P;
		}
	}
	int find(int pre, int rt, int pl, int pr, int p){
		if(t[rt].sum - t[pre].sum == 0) return 0;
		if(pl == pr) return 1;
		int mid = (pl + pr) >> 1;
		if(p <= mid) return find(t[pre].ls, t[rt].ls, pl, mid, p);
		else return (t[t[rt].ls].sum - t[t[pre].ls].sum) + find(t[pre].rs, t[rt].rs, mid + 1, pr, p);
	}
	int num(int pre, int rt){
		return t[rt].sum - t[pre].sum;
	} 
}T;
void lisan(){
	sort(lis + 1, lis + n + 1);
	len = unique(lis + 1, lis + n + 1) - lis - 1;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin >> n >> q;
	mul[0] = 1;
	for(int i = 1; i <= n; i++){
		cin >> a[i];
		s[i] = s[i - 1], c1[i] = c1[i - 1], mul[i] = mul[i - 1], c0[i] = c0[i - 1], c_1[i] = c_1[i - 1];
		if(!a[i]) continue;
		if(a[i] % 2 == 0) lis[++len] = a[i];
		else if(a[i] % P != 0) mul[i] = mul[i - 1] * a[i] % P;
		s[i] += a[i];
		c1[i] += (a[i] == 1);
		c0[i] += (a[i] == P);
		c_1[i] += (a[i] == P - 1);
	}
	T.t[0].mul0 = T.t[0].mul1 = 1;
	lisan();
	for(int i = 1; i <= n; i++){
		if((a[i] & 1) || a[i] == 0) root[i] = root[i - 1];
		else{
			int p = lower_bound(lis + 1, lis + len + 1, a[i]) - lis;
			root[i] = T.update(root[i - 1], 1, len, p);
		}
	}
	int _1p = (c_1[n] > 0 ? lower_bound(lis + 1, lis + len + 1, P - 1) - lis : 0);
	while(q--){
		int l, r;
		cin >> l >> r;
		if(s[r] - s[l - 1] == 0 || c0[r] - c0[l - 1] > 0 || (c_1[r] - c_1[l - 1] > 0 && T.find(root[l - 1], root[r], 1, len, _1p) <= c1[r] - c1[l - 1])){
			printf("0\n");
		}
		else{
			int all = T.num(root[l - 1], root[r]);
			int k = min(all, c1[r] - c1[l - 1]);
			ll sum = T.query0(root[l - 1], root[r], 1, len, all) * T.query1(root[l - 1], root[r], 1, len, k) % P * fpow(T.query0(root[l - 1], root[r], 1, len, k)) % P;
			sum = sum * (mul[r] * fpow(mul[l - 1]) % P) % P;
			printf("%lld\n", sum);
		}
	}
	return 0;
}
``````
