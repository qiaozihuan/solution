# 思路

很明显的贪心策略，$0$ 不用管，$1$ 尽量和较小偶数一组，剩下的奇数单独一组，用主席树维护关于偶数的 $\frac{x + 1}{x}$ 和 $\frac{x}{x + 1}$， 每次查询最小 $k$ 个偶数的 $\frac{x + 1}{x}$ 的乘积，特殊处理 $998244353,998244352,1,0$ 这四个数即可。

# 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 5e5 + 5, mod = 998244353;
int n, m, k, l, r, s, tot, a[N], inv[N], q[N], cnt1mod[N], cnt2mod[N], root[N], cnt0[N], cnt1[N], cnt2[N], cntmod[N], b[N], c[N]; 

struct note{
	int l, r, cnt, q, inv;
}tr[N * 25];

int ksm(int a, int b){
	int sum = 1;
	while(b)
	    if(b & 1) b >>= 1, sum *= a, sum %= mod, a *= a, a %= mod;
	    else b >>= 1, a *= a, a %= mod;
	return sum;
}

void insert(int x, int &y, int l, int r, int v, int q, int inv){
	y = ++tot, tr[y] = tr[x], tr[y].cnt++, tr[y].q = tr[y].q * q % mod, tr[y].inv = tr[y].inv * inv % mod;
	if(l == r) return ;
	int mid = l + r >> 1;
	if(v <= mid) insert(tr[x].l, tr[y].l, l, mid, v, q, inv);
	else insert(tr[x].r, tr[y].r, mid + 1, r, v, q, inv);
}

int query(int x, int y, int l, int r, int k){
	if(l == r) return ksm(ksm(b[l], mod - 2) * (b[l] + 1) % mod, k);
    int mid = l + r >> 1, cnt = tr[tr[y].l].cnt - tr[tr[x].l].cnt;
    if(k <= cnt) return query(tr[x].l, tr[y].l, l, mid, k);
    else return query(tr[x].r, tr[y].r, mid + 1, r, k - cnt) * tr[tr[y].l].q % mod * tr[tr[x].l].inv % mod;
}

signed main(){
    ios::sync_with_stdio(false), cin.tie(0), cout.tie(0);
    cin >> n >> m;
    q[0] = inv[0] = tr[0].q = tr[0].inv = 1;
    for(int i = 1; i <= n; i++) cin >> a[i];
    for(int i = 1; i <= n; i++) if((a[i] & 1) ^ 1 && a[i]) b[++k] = a[i];
    for(int i = 1; i <= n; i++) cnt0[i] = cnt0[i - 1] + (a[i] == 0);
    for(int i = 1; i <= n; i++) if(a[i] && a[i] != mod) q[i] = q[i - 1] * a[i] % mod; else q[i] = q[i - 1];
    for(int i = 1; i <= n; i++) inv[i] = ksm(q[i], mod - 2);
    for(int i = 1; i <= n; i++) cnt1[i] = cnt1[i - 1] + (a[i] == 1);
    for(int i = 1; i <= n; i++) cnt2[i] = cnt2[i - 1] + ((a[i] & 1) ^ 1 && a[i]);
    for(int i = 1; i <= n; i++) cntmod[i] = cntmod[i - 1] + (a[i] == mod);
    for(int i = 1; i <= n; i++) cnt2mod[i] = cnt2mod[i - 1] + ((a[i] & 1) ^ 1 && a[i] && a[i] <= mod - 2);
    for(int i = 1; i <= n; i++) cnt1mod[i] = cnt1mod[i - 1] + (a[i] == mod - 1);
    sort(b + 1, b + k + 1), k = unique(b + 1, b + k + 1) - b - 1;
    for(int i = 1; i <= n; i++) 
	    if((a[i] & 1) ^ 1 && a[i] && a[i] != (mod - 1)) insert(root[i - 1], root[i], 1, k, lower_bound(b + 1, b + k + 1, a[i]) - b, (a[i] + 1) * ksm(a[i], mod - 2) % mod, a[i] * ksm(a[i] + 1, mod - 2) % mod);
		else root[i] = root[i - 1];
    while(m--){
    	cin >> l >> r;
    	s = min(cnt2[r] - cnt2[l - 1], cnt1[r] - cnt1[l - 1]);
    	if(cnt0[r] - cnt0[l - 1] == r - l + 1 || cntmod[r] - cntmod[l - 1] || cnt2mod[r] - cnt2mod[l - 1] < s && cnt1mod[r] - cnt1mod[l - 1]) cout << 0 << "\n";
    	else if(s) cout << q[r] * inv[l - 1] % mod * query(root[l - 1], root[r], 1, k, s) % mod << "\n";
    	else cout << q[r] * inv[l - 1] % mod << "\n";
	}
	return 0;
}
```
