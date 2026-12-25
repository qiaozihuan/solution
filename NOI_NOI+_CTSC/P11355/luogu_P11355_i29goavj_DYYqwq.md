### P11355

好题。

保证本文人类贡献严格大于 ChatGPT 6.2 Sol。

经典 trick，两个人走路刻画为一个人走路。分别使用 $a_1,a_2,\dots,a_n,b_n,b_{n-1},\dots,b_1$ 的传送器，从 $A$ 到 $B$。单步是 $x \leftarrow 2c-x$，两步就是 $x \larr 2(c_2-c_1)+x$。用式子刻画，即 $B-A=2\sum_{i=1}^{2n}(-1)^ic_i$。原问题等价于：选定若干组 $(p,q)$，贡献 $2(c_q-c_p)$，代价 $|f_p-f_q|$，总贡献为 $B-A$，最小化最大代价。对转化后问题考虑。

注意到，问题不关心操作次数，因此大跨度可以拆成若干单位化小跨度。

按 $f_{i}$ 直接排序，只需考虑每一对 $(i,i+1)$ 的贡献即可——若有 $f_{i+1}-f_i \le D$，则贡献 $2(c_{i+1}-c_i)$ 有用。记 $d_i=2(c_{i+1}-c_i)$，则有 $\sum k_id_i=B-A$，$k_i$ 为任意整数，表示每个小单元的使用次数和方向。裴蜀定理判定即可，也就是直接判定 $\gcd d_i \mid (B-A)$。

现在暴力做法非常显然，对于一个询问，二分上界 $D$，将非合法点对 $(i,i+1)$ 置为 $0$，然后统计区间 $\gcd$ 判定即可。

我们一眼看出这可以直接整体二分。


::::info[~~然后我就不会了，给 AI 发了提示词~~（这段不用看）]
现在，问题来了：

```c++
struct operate {int l , r , w;}g[300010];
int n , m;
vector<int> c[300010];
vector<int> vec[300010];
ull tr[300010];
inline int lowbit(int x) {return x & -x;}
void update(int x , ull val) {for(; x <= 300005 ; x += lowbit(x)) tr[x] += val;}
ull query(int x) {ull ans = 0; for(; x ; x -= lowbit(x)) ans += tr[x]; return ans;}
void Clear() {memset(tr , 0 , sizeof(tr));}
struct ASK {int w , l , r , mid , ans;}ask[300010];
int o[300010];
bool done()
{
	int num = 0;
	for(int i = 1 ; i <= n ; i ++) num += (ask[i].l > ask[i].r);
	return num == n;
}
bool check(int j)
{
	ull sum = 0;
	for(auto it : c[j]) sum += query(it);
	return sum >= ask[j].w;
}
signed main()
{
	io >> n >> m;
	for(int i = 1 ; i <= m ; i ++) io >> o[i] , c[o[i]].push_back(i);
	for(int i = 1 ; i <= n ; i ++) io >> ask[i].w;
	int k; io >> k;
	for(int i = 1 ; i <= k ; i ++) io >> g[i].l >> g[i].r >> g[i].w;
	for(int i = 1 ; i <= n ; i ++) ask[i].l = 1 , ask[i].r = k , ask[i].mid = (ask[i].l + ask[i].r) >> 1 , vec[ask[i].mid].push_back(i) , ask[i].ans = -1;
	while(not done())
	{
		Clear();
		for(int i = 1 ; i <= k ; i ++)
		{
			if(g[i].l <= g[i].r) update(g[i].l , g[i].w) , update(g[i].r + 1 , -g[i].w);
			else update(1 , g[i].w) , update(g[i].r + 1 , -g[i].w) , update(g[i].l , g[i].w) , update(m + 1 , -g[i].w);
			while(vec[i].size())
			{
				int j = vec[i].back(); vec[i].pop_back();
				if(ask[j].l > ask[j].r) continue;
				if(check(j)) ask[j].r = ask[j].mid - 1 , ask[j].ans = ask[j].mid;
				else ask[j].l = ask[j].mid + 1;
				ask[j].mid = (ask[j].l + ask[j].r) >> 1;
				vec[ask[j].mid].push_back(j);
//				printf("j:%d ask[j].mid:%d\n" , j , ask[j].mid);
			}
		}
	}
	for(int i = 1 ; i <= n ; i ++)
	{
		if(ask[i].ans == -1) io << "NIE\n";
		else io << ask[i].ans << "\n";
	}
	return 0;
}
```

如你所见，我以前所有整体二分，都不同于网络上流行的递归模板，而是每次扫一遍二分的下界到上界，基于总共扫描次数不超过 $\log$ 来保证时间复杂度的正确性。但是在这道题当中，二分上下界的差来到了惊人的 $10^9$！难道我需要把目前所有查询的 $mid$ 以及 $f_{i+1}-f_i$ 的值全部存入 `set` 并每次遍历这个 `set` 进行求解吗？？还有，这种写法是否能应对全部的整体二分题目，是否有弊端或者不如递归写法的地方？

::::

注意到，只有 $f_{i+1}-f_i$ 是有用的，我们把这些数拿出来二分就可以了，而不用二分整个值域。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
struct node
{
	int c , f;
	bool operator < (const node &qwq) const
	{
		if(f == qwq.f) return c < qwq.c;
		return f < qwq.f;
	}
}a[50010];
struct AskNode {int A , B , L , R , l , r , mid , ans;}ask[50010];
int n , q;
#define lson(root) (root << 1)
#define rson(root) (root << 1 | 1)
struct SegmentNode {int g;}tree[200010];
void pushup(int root) {tree[root].g = __gcd(tree[lson(root)].g , tree[rson(root)].g);}
void update(int root , int l , int r , int pos , int val)
{
	if(l == r) return tree[root].g = val , void();
	int mid = (l + r) >> 1;
	if(pos <= mid) update(lson(root) , l , mid , pos , val);
	else update(rson(root) , mid + 1 , r , pos , val);
	pushup(root);
}
int query(int root , int l , int r , int L , int R)
{
	if(L > R) return 0;
	if(L <= l && R >= r) return tree[root].g;
	int mid = (l + r) >> 1 , ans = 0;
	if(L <= mid) ans = __gcd(ans , query(lson(root) , l , mid , L , R));
	if(R > mid) ans = __gcd(ans , query(rson(root) , mid + 1 , r , L , R));
	return ans;
}
void build(int root , int l , int r)
{
	tree[root].g = 0;
	if(l == r) return;
	int mid = (l + r) >> 1;
	build(lson(root) , l , mid);
	build(rson(root) , mid + 1 , r);
//	pushup(root);
}
unordered_map<int , vector<int>> g;
vector<int> vec[50010];
bool check(int j)
{
	int pos1 = lower_bound(a + 1 , a + n + 1 , (node){-0x3f3f3f3f , ask[j].L}) - a;
	int pos2 = upper_bound(a + 1 , a + n + 1 , (node){0x3f3f3f3f , ask[j].R}) - a;
	if(pos2 - pos1 < 2) return false;
	int GCD = query(1 , 1 , n , pos1 , pos2 - 2);
	return GCD != 0 && (abs(ask[j].B - ask[j].A) % GCD == 0);
}
bool done()
{
	int num = 0;
	for(int i = 1 ; i <= q ; i ++) num += (ask[i].l > ask[i].r);
	return num == q;
}
signed main()
{
	scanf("%lld%lld" , &n , &q);
	for(int i = 1 ; i <= n ; i ++) scanf("%lld" , &a[i].c);
	for(int i = 1 ; i <= n ; i ++) scanf("%lld" , &a[i].f);
	sort(a + 1 , a + n + 1); vector<int> v;
	for(int i = 1 ; i < n ; i ++) v.push_back(a[i + 1].f - a[i].f) , g[a[i + 1].f - a[i].f].push_back(i);
	sort(v.begin() , v.end());
	v.erase(unique(v.begin() , v.end()) , v.end());
	for(int i = 1 ; i <= q ; i ++) scanf("%lld%lld%lld%lld" , &ask[i].A , &ask[i].B , &ask[i].L , &ask[i].R) , ask[i].l = 0 , ask[i].r = v.size() - 1 , ask[i].ans = -1 , ask[i].mid = (ask[i].l + ask[i].r) >> 1 , vec[ask[i].mid].push_back(i);
	while(not done())
	{
		build(1 , 1 , n);
		for(int i = 0 ; i < (int)v.size() ; i ++)
		{
			for(auto j : g[v[i]]) update(1 , 1 , n , j , 2 * abs(a[j + 1].c - a[j].c));
			while(vec[i].size())
			{
				int j = vec[i].back(); vec[i].pop_back();
				if(ask[j].l > ask[j].r) continue;
				if(check(j)) ask[j].r = ask[j].mid - 1 , ask[j].ans = ask[j].mid;
				else ask[j].l = ask[j].mid + 1;
				if(ask[j].l > ask[j].r) continue;
				ask[j].mid = (ask[j].l + ask[j].r) >> 1;
				vec[ask[j].mid].push_back(j);
			}
		}
	}
	for(int i = 1 ; i <= q ; i ++) printf("%lld " , ask[i].ans == -1 ? -1 : v[ask[i].ans]);
	return 0;
}
```
