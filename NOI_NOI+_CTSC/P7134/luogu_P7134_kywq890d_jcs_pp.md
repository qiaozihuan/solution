这道题保证随机数据，可以用珂朵莉树快速解决，比较偏模板。

- 对于修改操作，遍历每段区间修改值，这里注意：尽量在修改后合并相同颜色区间，这样才可以使颜色段均摊的时间复杂度降下来。
- 对于查询操作，遍历区间用快速幂求解，这里注意：由于此题修改的特殊性质，容易出现相间隔的数个区间的颜色相同，所以出现要求同一个快速幂好几次的情况，所以没必要每次都算一遍。可以给快速幂加上记忆化，以进一步降低时间复杂度。

此题时间限制卡的紧，加上珂朵莉树常数较大，再套上快速幂，容易出现超时的情况。但如果按照我提示的优化做，大概率可以通过。

#### Code:
```cpp
#include <bits/stdc++.h>
using namespace std;

#define rep(i, a, b) for(int i = (a); i <= (b); ++i)
#define repb(i, a, b) for(int i = (a); i >= (b); --i)

typedef long long ll;
const int N = 3e5 + 5;

int n, q, p[N];
int op, l, r, a, b, c;

struct ODT{
	struct Line{
		int l, r, c;
		bool operator < (const Line& b) const{
			return l < b.l;
		}
	};
	set<Line> s;
	map<pair<ll,pair<ll,ll>>, int> mp;
	ll ksm(ll a, ll x, ll k){
		pair<ll, pair<ll, ll>> key = make_pair(a, make_pair(x, k));
		if(mp.count(key)) return mp[key];
		a %= k;
		ll ans = 1;
		for(; x; x >>= 1, a = a * a % k) if(x & 1) ans = ans * a % k;
		return mp[key] = ans;
	}
	auto split(int x){
		auto it = s.upper_bound(Line{x, x, 0});
		it--;
		if(it -> l == x) return it;
		Line t = *it;
		s.erase(it);
		s.insert(Line{t.l, x - 1, t.c});
		s.insert(Line{x, t.r, t.c});
		return s.find(Line{x, t.r, t.c});
	}
	void merge(int x){
		auto it1 = s.lower_bound(Line{x, x, 0});
		if(it1 == s.begin()) return;
		auto it2 = it1;
		it1--;
		if(it1 -> c == it2 -> c){
			Line t = Line{it1 -> l, it2 -> r, it1 -> c};
			s.erase(it2), s.erase(it1);
			s.insert(t);
		}
	}
	void assign(int l, int r, int u, int v, int c){
		auto itr = split(r + 1), itl = split(l);
		vector<Line> p;
		Line lst = {l, 0, c};
		for(auto it = itl; it != itr; ++it){
			if(it -> c >= u && v >= it -> c){
				lst.r = it -> r;
			}
			else{
				if(lst.r) p.emplace_back(lst);
				lst.l = it -> r + 1;
				lst.r = 0;
				p.emplace_back(*it);
			}
		}
		if(lst.r) p.emplace_back(lst);
		s.erase(itl, itr);
		for(Line i : p){
			s.insert(i);
		}
		merge(l), merge(r + 1);
	}
	int count(int l, int r, int t, int k){
		auto itl = s.upper_bound(Line{l, l, 0});
		itl--;
		auto itr = s.upper_bound(Line{r, r, 0});
		ll ans = 0;
		for(auto it = itl; it != itr; ++it){
			int tl = max(l, it -> l);
			int tr = min(r, it -> r);
			ans = (ans + (tr - tl + 1) * ksm(it -> c, t, k) % k) % k;
		}
		return ans;
	}
}odt;

ll ans = 0;

/* ---- read() & rlong() - begin ---- */
#define gc() (p0==p1&&(p1=(p0=buf)+fread(buf,1,1048576,stdin),p0==p1)?EOF:*p0++)
char buf[1048576],*p0,*p1;
inline int read() {
	int r=0; char c=gc(); while (c<48||c>57) c=gc();
	while (c>47&&c<58) {r=(r<<3)+(r<<1)+(c^48); c=gc();} return r;
}
#undef gc
/* ---- read() & rlong() -- end ----- */


int main(){
	ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
	
	n = read(), q = read();
	int l = 1;
	rep(i, 1, n){
		p[i] = read();
		if(i > 1 && p[i] != p[l]){
			odt.s.insert({l, i - 1, p[l]});
			l = i;
		}
	}
	odt.s.insert({l, n, p[l]});
	
	while(q--){
		op = read(), l = read(), r = read(), a = read(), b = read();
		if(op){
			ans ^= odt.count(l, r, a, b);
		}
		else{
			c = read();
			odt.assign(l, r, a, b, c);
		}
	}
	
	cout << ans;
	
	return 0;
}
```
