对于半径 $k$，记 $o_i=1$ 当且仅当 $s_i,s_{i+k}$ 均不为 $?$ 且不同，否则 $o_i=0$。我们只需判断 $o$ 中是否存在长度 $\ge k$ 的全 $0$ 段。

bitset 维护 $s$，$o$ 可位运算求得。设字长 $\omega=64$，对于 $k \le \omega$，直接暴力判断，对于 $k>\omega$，全 $0$ 段一定跨越了若干个整块，直接遍历所有块，对于非全 $0$ 的块，拿它的前缀后缀和前面后面的块拼一下即可。复杂度 $O(\omega n+n^2/\omega)$。

:::success[Code]{open}

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef unsigned long long ull;
const int MAXN = 1e5 + 10;
ull p0[MAXN / 64 + 10], p1[MAXN / 64 + 10];
int n;
string s;
bool check1(int k){
	int len = 0;
	for (int i = 0; i < n - k; i++){
		if ((s[i] == '1' && s[i + k] == '0') || (s[i] == '0' && s[i + k] == '1')){
			len = 0;
		}
		else{
			len++;
			if (len >= k){
				return true;
			}
		}
	}
	return false;
}
bool check2(int k){
	int q = k / 64, r = k % 64, len = 0;
	for (int i = 0; i < (n - k + 63) / 64; i++){
		ull np0 = 0, np1 = 0;
		if (r == 0){
			np0 = p0[i + q];
			np1 = p1[i + q];
		}
		else{
			np0 = (p0[i + q] >> r) | (p0[i + q + 1] << (64 - r));
			np1 = (p1[i + q] >> r) | (p1[i + q + 1] << (64 - r));
		}
		ull st = (p0[i] & np1) | (p1[i] & np0);
		if (i == (n - k + 63) / 64 - 1){
			if ((n - k) % 64){
				st |= (~0ull << ((n - k) % 64));
			}
		}
		if (!st){
			len += 64;
			if (len >= k){
				return true;
			}
		}
		else{
			if (len + __builtin_ctzll(st) >= k){
				return true;
			}
			len = __builtin_clzll(st);
		}
	}
	return false;
}
void solve(){
	cin >> n >> s;
	for (int i = 0; i <= n / 64 + 10; i++){
		p0[i] = p1[i] = 0;
	}
	for (int i = 0; i < n; i++){
		if (s[i] == '0'){
			p0[i / 64] |= (1ull << (i % 64));
		}
		if (s[i] == '1'){
			p1[i / 64] |= (1ull << (i % 64));
		}
	}
	for (int k = n / 2; k >= 1; k--){
		if (k <= 64){
			if (check1(k)){
				cout << k << "\n";
				return;
			}
		}
		else if (check2(k)){
			cout << k << "\n";
			return;
		}
	}
	cout << "0\n";
	return;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	int t;
	cin >> t;
	while (t--){
		solve();
	}
	return 0;
}
```

:::
