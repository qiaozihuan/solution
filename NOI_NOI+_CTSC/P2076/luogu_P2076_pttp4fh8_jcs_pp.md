这题有非常巧妙的 $O(n \log n)$ 的做法，但我没想到，这里给出一种比较无脑的 $O(n\log^2n)$ 的做法。

这道题天然适合 Boruvka 算法，因为这道题的限制是边数太大，但 Boruvka 算法只用找到最近的点就行了。而这道题的点又是在格点上的，天然适合用线段树树状数组这样的数据结构维护。

考虑如何维护，因为曼哈顿距离在各个方向的计算方式不一样，我们可以将各个方向的边分成四个方向，左上右上左下右下。建立几个树状数组，维护最近点的编号，一个点是否更近可以按 $x_i + y_i$ 这样的值判断。

我们要保证查询到的点的确是在那个方向上，不能出现在记录右上的树状数组中查到左上方的点这种情况。这里可以进行一个类似扫描线的过程，按 $x_i$ 排序，从左往右扫一遍，按 $y$ 值记录，求出左上左下方向答案。再从右往左扫一遍，求出右上右下方向答案。

但是还需考虑一种情况，查询到的点可能是本来就在同一个连通块内的。所以树状数组还需维护一个次值，并且与最值不在同一个连通块。

找点的问题解决了，剩下的就是模板。蓝莓算法套上树状数组时间复杂度 $O(n \log^2n)$，常数较大，我写的代码也比较冗长，是优化常数后过的，这里放没优化常数的代码，可读性强一点。我是第一次写这种题目，代码可读性较差，请理解。

```cpp
#include <bits/stdc++.h>
using namespace std;

#define rep(i, a, b) for(int i = (a); i <= (b); ++i)
#define repb(i, a, b) for(int i = (a); i >= (b); --i)

const int N = 2e5 + 5;

int n;
struct Dot{
	int x, y, id;
}s[N];

int bl[N];
vector<int> sub[N];

int b[N];
int lim = 0;

int aa[N], mm[N];
struct Tree1{
	int mx1[N], mx2[N];
	inline bool cmp(int i, int j){
		if(i == 0) return 1;
		if(j == 0) return 0;
		return aa[i] < aa[j];
	}
	inline void update(int &i, int &j, int k){
		if(i && k && i == k || j && k && j == k) return;
		if(bl[k] == bl[i]){
			if(cmp(i, k)) i = k;
			return;
		}
		if(cmp(i, k)) j = i, i = k;
		else if(cmp(j, k)) j = k;
	}
	inline int lowbit(int x){return x & -x;}
	inline void mdf(int x, int c){
		for(; x <= lim; x += lowbit(x)) update(mx1[x], mx2[x], c);
	}
	inline pair<int, int> qry(int x){
		int a1 = 0, a2 = 0;
		for(; x; x -= lowbit(x)) update(a1, a2, mx1[x]), update(a1, a2, mx2[x]);
		return make_pair(a1, a2);
	}
}t1;
struct Tree2{
	int mx1[N], mx2[N];
	inline bool cmp(int i, int j){
		if(i == 0) return 1;
		if(j == 0) return 0;
		return mm[i] < mm[j];
	}
	inline void update(int &i, int &j, int k){
		if(i && k && i == k || j && k && j == k) return;
		if(bl[k] == bl[i]){
			if(cmp(i, k)) i = k;
			return;
		}
		if(cmp(i, k)) j = i, i = k;
		else if(cmp(j, k)) j = k;
	}
	inline int lowbit(int x){return x & -x;}
	inline void mdf(int x, int c){
		for(; x; x -= lowbit(x)) update(mx1[x], mx2[x], c);
	}
	inline pair<int, int> qry(int x){
		int a1 = 0, a2 = 0;
		for(; x <= lim; x += lowbit(x)) update(a1, a2, mx1[x]), update(a1, a2, mx2[x]);
		return make_pair(a1, a2);
	}
}t2;
struct Tree3{
	int mx1[N], mx2[N];
	inline bool cmp(int i, int j){
		if(i == 0) return 1;
		if(j == 0) return 0;
		return aa[i] > aa[j];
	}
	inline void update(int &i, int &j, int k){
		if(i && k && i == k || j && k && j == k) return;
		if(bl[k] == bl[i]){
			if(cmp(i, k)) i = k;
			return;
		}
		if(cmp(i, k)) j = i, i = k;
		else if(cmp(j, k)) j = k;
	}
	inline int lowbit(int x){return x & -x;}
	inline void mdf(int x, int c){
		for(; x; x -= lowbit(x)) update(mx1[x], mx2[x], c);
	}
	inline pair<int, int> qry(int x){
		int a1 = 0, a2 = 0;
		for(; x <= lim; x += lowbit(x)) update(a1, a2, mx1[x]), update(a1, a2, mx2[x]);
		return make_pair(a1, a2);
	}
}t3;
struct Tree4{
	int mx1[N], mx2[N];
	inline bool cmp(int i, int j){
		if(i == 0) return 1;
		if(j == 0) return 0;
		return mm[i] > mm[j];
	}
	inline void update(int &i, int &j, int k){
		if(i && k && i == k || j && k && j == k) return;
		if(bl[k] == bl[i]){
			if(cmp(i, k)) i = k;
			return;
		}
		if(cmp(i, k)) j = i, i = k;
		else if(cmp(j, k)) j = k;
	}
	inline int lowbit(int x){return x & -x;}
	inline void mdf(int x, int c){
		for(; x <= lim; x += lowbit(x)) update(mx1[x], mx2[x], c);
	}
	inline pair<int, int> qry(int x){
		int a1 = 0, a2 = 0;
		for(; x; x -= lowbit(x)) update(a1, a2, mx1[x]), update(a1, a2, mx2[x]);
		return make_pair(a1, a2);
	}
}t4;

int v[N];
vector<int> st;
pair<int, int> near[N];

inline int dis(int i, int j){
	return abs(s[i].x - s[j].x) + abs(s[i].y - s[j].y);
}

long long ans;
vector<pair<int, int>>e;

int pp[N];

int main(){
	ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
	
	cin >> n;
	rep(i, 1, n){
		cin >> s[i].x >> s[i].y;
		aa[i] = s[i].x + s[i].y;
		mm[i] = s[i].x - s[i].y;
		v[i] = i;
		bl[i] = i;
		sub[i].emplace_back(i);
		st.emplace_back(i);
	}
	
	sort(v + 1, v + 1 + n, [](int a, int b){
		return s[a].x < s[b].x;
	});
	
	
	rep(i, 1, n){
		b[i] = s[i].y;
	}
	sort(b + 1, b + 1 + n);
	lim = unique(b + 1, b + 1 + n) - b - 1;
	
	rep(i, 1, n) pp[i] = lower_bound(b + 1, b + 1 + lim, s[v[i]].y) - b;
	
	while(1){
		for(int i : st){
			near[i] = make_pair(-1, -1);
		}
		rep(i, 1, lim) t3.mx1[i] = t4.mx1[i] = t3.mx2[i] = t4.mx2[i] = t1.mx1[i] = t2.mx1[i] = t1.mx2[i] = t2.mx2[i] = 0;
		rep(w, 1, n){
			int q = v[w];
			int pos = pp[w];
			auto pr1 = t1.qry(pos);
			auto pr2 = t2.qry(pos + 1);
			int p1, p2;
			if(bl[pr1.first] == bl[q]) p1 = pr1.second;
			else p1 = pr1.first;
			if(bl[pr2.first] == bl[q]) p2 = pr2.second;
			else p2 = pr2.first;
			if(p1 || p2){
				int t;
				if(!p1 || !p2) t = p1 ^ p2;
				else if(dis(p1, q) > dis(p2, q)) t = p2;
				else t = p1;
				if(bl[t] != bl[q]){
					if(near[bl[q]].first == -1 || dis(t, q) < dis(near[bl[q]].first, near[bl[q]].second)){
						near[bl[q]] = make_pair(t, q);
					}
					if(near[bl[t]].first == -1 || dis(t, q) < dis(near[bl[t]].first, near[bl[t]].second)){
						near[bl[t]] = make_pair(t, q);
					}
				}
			}
			t1.mdf(pos, q);
			t2.mdf(pos, q);
		}
		repb(w, n, 1){
			int q = v[w];
			int pos = lower_bound(b + 1, b + 1 + lim, s[q].y) - b;
			auto pr1 = t4.qry(pos);
			auto pr2 = t3.qry(pos + 1);
			int p1, p2;
			if(bl[pr1.first] == bl[q]) p1 = pr1.second;
			else p1 = pr1.first;
			if(bl[pr2.first] == bl[q]) p2 = pr2.second;
			else p2 = pr2.first;
			if(p1 || p2){
				int t;
				if(!p1 || !p2) t = p1 ^ p2;
				else if(dis(p1, q) > dis(p2, q)) t = p2;
				else t = p1;
				if(bl[t] != bl[q]){
					if(near[bl[q]].first == -1 || dis(t, q) < dis(near[bl[q]].first, near[bl[q]].second)){
						near[bl[q]] = make_pair(t, q);
					}
					if(near[bl[t]].first == -1 || dis(t, q) < dis(near[bl[t]].first, near[bl[t]].second)){
						near[bl[t]] = make_pair(t, q);
					}
				}
			}
			t3.mdf(pos, q);
			t4.mdf(pos, q);
		}
		for(int t : st){
			if(near[t].first == -1) continue;
			int i = bl[t];
			int j;
			if(bl[near[t].first] != i) j = near[t].first;
			else j = near[t].second;
			j = bl[j];
			if(j == i) continue;
			ans += dis(near[t].first, near[t].second);
			e.emplace_back(near[t]);
			if(sub[i].size() < sub[j].size()) swap(i, j);
			for(int x : sub[j]) sub[i].emplace_back(x), bl[x] = i;
			sub[j].clear();
		}
		st.clear();
		rep(i, 1, n) if(bl[i] == i) st.emplace_back(i);
		if(st.size() == 1) break;
	}
	
	cout << ans << '\n';
	for(auto i : e){
		cout << i.first << ' ' << i.second <<  '\n';
	}
	
	return 0;
}

```
