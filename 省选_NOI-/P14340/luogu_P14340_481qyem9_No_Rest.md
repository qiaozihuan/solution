将 $a_i+b_i$ 作为第三维即可转化为三维偏序。用 cdq 分治即可。

注意到 $a_i$ 和 $b_i$ 都很大，那么 $a_i + b_i$ 无法用树状数组处理，所以还要离散化。

对于 $x_i,y_i,z_i$，同样可以把它们塞进 cdq 里面。只要树状数组加贡献的时候不去加就可以了。

通过考试要求 $a_i \ge x_i,b_i \ge y_i$ 且 $a_i+b_i \ge z_i$。把 $a_i,b_i,a_i+b_i$ 全部变成相反数或者用其他方法都可以转化为 $a_i \le x_i,b_i \le y_i,a_i+b_i \le z_i$。这样就可以愉快地复制板子了。

注意到我们可以避免对三元组去重。只用在排序时对于相同的三元组将只需修改的 $(a_i,b_i,a_i+b_i)$ 放在前面，只需查询的 $(x_i,y_i,z_i)$ 后面即可。

```cpp
#include<iostream>
#include<vector>
#include<unordered_map>
#include<algorithm>
using namespace std;
typedef int ll;
typedef pair <ll, ll> pll;
const ll maxn = 6e5 + 5;
struct st{
	ll a, b, c, id;
}a[maxn], tmp[maxn];
ll n, m, q, N, p, mp[maxn], ans[maxn], cnt[maxn], c[maxn], lsh[maxn], tot, totp, lst, rans[maxn];
unordered_map <ll, ll> ump;
vector <pll> v;
ll lowbit(ll x){ return x & -x; }//树状数组 
void add(ll x, ll v){
	for(ll i = x; i <= m; i += lowbit(i)) c[i] += v;
}
ll query(ll x){
	ll res = 0;
	for(ll i = x; i; i -= lowbit(i)) res += c[i];
	return res;
}
bool cmp(st a1, st a2){
	if(a1.a != a2.a) return a1.a < a2.a;
	if(a1.b != a2.b) return a1.b < a2.b;
	if(a1.c != a2.c) return a1.c < a2.c;
	return a1.id < a2.id;//将需要修改的放在前面（此时id<=n），需要的查询的放在后面（此时id>n） 
}
void cdq(ll l, ll r){//cdq
	if(l == r) return;
	ll mid = (l + r) >> 1;
	cdq(l, mid), cdq(mid + 1, r);
	ll p1 = l, p2 = mid + 1;
	p = l;
	v.clear(); 
	while(p1 <= mid || p2 <= r){
		if(p1 <= mid && ((a[p1].b < a[p2].b || (a[p1].b == a[p2].b && a[p1].c <= a[p2].c)) || p2 == r + 1)){
			tmp[p++] = a[p1];
			add(a[p1].c, (a[p1].id <= n));
			v.push_back({a[p1].c, (a[p1].id <= n)});
			p1++;
		}
		if(p2 <= r && ((a[p2].b < a[p1].b || (a[p2].b == a[p1].b && a[p2].c < a[p1].c)) || p1 == mid + 1)){
			tmp[p++] = a[p2];
			ans[mp[a[p2].id]] += query(a[p2].c);
			p2++;
		}
	}
	for(pll i : v) add(i.first, -i.second);
	for(ll i = l; i <= r; ++i) a[i] = tmp[i];
}
int main(){
	ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
	cin >> n >> q;
	N = n + q;
	for(ll i = 1; i <= n; ++i){
		cin >> a[i].a >> a[i].b;
		a[i].c = a[i].a + a[i].b, a[i].id = i;
		lsh[++tot] = a[i].a;
		lsh[++tot] = a[i].b;
		lsh[++tot] = a[i].c;
	}
	for(ll i = n + 1; i <= N; ++i){
		cin >> a[i].a >> a[i].b >> a[i].c;
		a[i].id = i;
		lsh[++tot] = a[i].a;
		lsh[++tot] = a[i].b;
		lsh[++tot] = a[i].c;
	}
	sort(lsh + 1, lsh + tot + 1);//离散化 
	m = unique(lsh + 1, lsh + tot + 1) - lsh - 1;
	for(ll i = 1; i <= m; ++i) ump[lsh[i]] = i;
	for(ll i = 1; i <= N; ++i) a[i].a = m - ump[a[i].a] + 1, a[i].b = m - ump[a[i].b] + 1, a[i].c = m - ump[a[i].c] + 1;//“取反” 
	sort(a + 1, a + N + 1, cmp);
	for(ll i = 1; i <= N; ++i) mp[a[i].id] = i;
	cdq(1, N);
	for(ll i = 1; i <= N; ++i)
		if(a[i].id > n) rans[a[i].id] = ans[mp[a[i].id]];
	for(ll i = n + 1; i <= N; ++i) cout << rans[i] << '\n';
	return 0;
}
```
