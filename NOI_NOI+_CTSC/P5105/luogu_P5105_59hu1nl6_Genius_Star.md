奶龙题。

### 思路：

首先发现只有区间覆盖，于是一眼 ODT 维护颜色段均摊。

现在问题是快速计算插入一段区间后的权值（可能会造成合并），本质上是计算 $\bigoplus_{i = l + 1}^r (2i + 1)$；显然可以异或差分转化成求一个前缀奇数的异或。

容易发现前缀连续四个奇数的异或和一定是 $0$，于是可以 $O(1)$ 快速计算，可以拆位证明，但是在如此显然的规律下，打表是最快发现的方式。

注意要考虑两个段之间前段末和后段首之间的贡献，且中间插入新的段后记得撤销再算上新的贡献。

时间复杂度为 $O(n \log n)$。

喜提目前最优解。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define mkp(x, y) make_pair(x, y)
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define lowbit(x) x & (-x)
#define fi first
#define se second
#define popcnt(x) __builtin_popcount(x)
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
inline ll read(){
	ll x = 0, f = 1;
	char c = getchar();
	while(c < '0' || c > '9'){
		if(c == '-')
			f = -1;
		c = getchar();
	}
	while(c >= '0' && c <= '9'){
		x = (x << 1) + (x << 3) + (c ^ 48);
		c = getchar();
	}
	return x * f;
}
inline void write(ll x){
	if(x < 0){
		putchar('-');
		x = -x;
	}
	if(x > 9)
		write(x / 10);
	putchar(x % 10 + '0');
}
ll ans;
int q, op, l, r;
set<pair<int, int>> S;
inline ll f(ll x){
	if(x % 4 == 0) 
		return 0;
	if(x % 4 == 2)
		return 2;
	if(x % 4 == 3)
		return 2 * x + 1;
	return 2 * x - 1;
}
inline ll sum(ll l, ll r){
	return f(r) ^ f(l);
}
int main(){
	q = read();
	while(q--){
		op = read();
		if(op == 1){
			l = read(), r = read();
			int pre = 0;
			bool f1 = 0, f2 = 0, ck = 0;
			auto L = S.lower_bound(mkp(l, 0));
			if(L != S.begin()){
				--L;
				ck = 1;
				pre = (*L).se;
				if((*L).se >= r)
					continue;
				if((*L).se >= l)
					f1 = 1;
			}
			auto x = S.lower_bound(mkp(l, 0));
			auto R = x;
			for(; R != S.end(); ++R){
				if(pre)
					ans ^= 1ll * ((*R).fi - pre) * ((*R).fi + pre);
				if((*R).se > r)
					break;
				ans ^= sum((*R).fi, (*R).se);
				pre = (*R).se;
			}
			S.erase(x, R);
			if(R != S.end() && (*R).fi <= r)
				f2 = 1;
			if(!f1 && !f2){
				ans ^= sum(l, r);
				if(ck)
					ans ^= 1ll * (l - (*L).se) * (l + (*L).se);
				if(R != S.end())
					ans ^= 1ll * ((*R).fi - r) * ((*R).fi + r);
				S.insert(mkp(l, r));
			}
			else if(f1 && !f2){
				ans ^= sum((*L).fi, (*L).se);
				ans ^= sum((*L).fi, r);
				if(R != S.end())
					ans ^= 1ll * ((*R).fi - r) * ((*R).fi + r);
				int Lfi = (*L).fi;
				S.erase(L);
				S.insert(mkp(Lfi, r));
			}
			else if(!f1 && f2){
				ans ^= sum((*R).fi, (*R).se);
				ans ^= sum(l, (*R).se);
				if(ck)
					ans ^= 1ll * (l - (*L).se) * (l + (*L).se);
				int Rse = (*R).se;
				S.erase(R);
				S.insert(mkp(l, Rse));
			}
			else{
				ans ^= sum((*L).fi, (*L).se);
				ans ^= sum((*R).fi, (*R).se);
				ans ^= sum((*L).fi, (*R).se);
				int Lfi = (*L).fi, Rse = (*R).se;
				S.erase(L);
				S.erase(R);
				S.insert(mkp(Lfi, Rse));
			}
		}
		else{
			write(ans);
			putchar('\n');
		}
	}
	return 0;
}

```
