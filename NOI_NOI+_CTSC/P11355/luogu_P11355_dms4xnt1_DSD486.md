update：12/21，14:10，修改了证明的问题。

update：12/21，14:30，继续修复笔误。

题目看错了，喜提 `0` 分。

首先 $A,B$ 的同时移动，可以看作 $B$ 不动，$A$ 一次移动两步。设 $A$ 这次移动第一个选择的传送器为 $c_0$，第二次为 $c_1$，初始位置为 $x$，有最终位置 $x`=2c_1-(2c_0-x)=x+2(c_1-c_0)$。那么我们就可以通过反复传送，获得任意个 $2(c_1-c_0)$ 的距离。

根据 [裴蜀定理的推广](https://oi.wiki/math/number-theory/bezouts/#%E5%A4%9A%E4%B8%AA%E6%95%B4%E6%95%B0%E7%9A%84%E6%83%85%E5%BD%A2)（如果你有一堆整数 $v_1, v_2, \dots, v_k$，你能通过加减组合出来的最小正整数，就是它们的最大公约数 $G = \gcd(|v_1|, |v_2|, \dots, |v_k|)$。所有能凑出来的数，都是 $G$ 的倍数。）。得：$A,B$ 可达的充要条件是 $\frac{|A-B|}{2}$ 能被 $\gcd(|c_i - c_j|)$ 整除。

之后，根据“整个过程的疲劳值为每次经历的疲劳值的最大值。”（要求最大值最小）和稍加思考可得结果具有单调性。

考虑最暴力的做法为对每个询问二分答案，暴力枚举 $i,j$，若 $|f_i-f_j|\le mid$，记录 $\gcd$，时间复杂度 $QN^2\log^2 N$。

`check` 的复杂度太高了，考虑优化。注意到处理 $\gcd$ 只需要相邻两个数即可。

证明：任意的 $c_j-c_i=(c_j-c_{j-1})+(c_{j-1}-c_{j-2})+\dots +(c_{i+1}-c_{i})（i<j）$，设 $g=\gcd(|c_{k+1}-c_k|)$，则显然 $g|(c_j-c_i)$。

按 $f$ 从小到大排序，则相邻两数的差值最小，$f_j-f_i$ 满足条件，则拆开后也满足条件。

`check` 时间复杂度 $N\log^2 N$，加个整体二分即可，总时间复杂度 $(Q+N)\log^2 N$。

::::info[代码]
```cpp
#include <bits/stdc++.h>
#define int long long
#define lowbit(x) ((x) & -(x))
#define PII pair < int , int >
#define x first
#define y second
#define ls(p) ((p) << 1)
#define rs(p) ((p) << 1 | 1)
using namespace std ; 
const int N = 5e4 + 5 ; 
int n , m , Q , ans[N] , t[N << 2] , ff[N] ; 
struct PIII{ int x , y , z ; }f[N] , g[N] ; 
bool cmp(PIII x , PIII y){
	if(x.x == y.x) return x.y == y.y ? x.z < y.z : x.y < y.y ; 
	return x.x < y.x ; 
}
struct Query{ int u , v , len , id ; }q[N] , q2[N] ; 
int gcd(int a , int b){ return b ? gcd(b , a % b) : a ; }
void update(int p , int l , int r , int x , int val){
	if(l == r){ t[p] = val ; return ; }
	int mid = (l + r) >> 1 ; 
	if(x <= mid) update(ls(p) , l , mid , x , val) ; 
	else update(rs(p) , mid + 1 , r , x , val) ; 
	t[p] = gcd(t[ls(p)] , t[rs(p)]) ; 
}
int query(int p , int l , int r , int L , int R){
	if(L <= l && r <= R) return t[p] ; 
	int mid = (l + r) >> 1 , res = 0 ; 
	if(L <= mid) res = query(ls(p) , l , mid , L , R) ; 
	if(R > mid) res = gcd(query(rs(p) , mid + 1 , r , L , R) , res) ; 
	return res ; 
}
void solve(int l , int r , int L , int R){
	if(L > R) return ; 
	if(l == r){
		int res = l < n ? g[l].x : -1 ; 
		for(int i = L ; i <= R ; i++) ans[q[i].id] = res ; 
		return ; 
	}
	int mid = (l + r) >> 1 ; vector < Query > ql , qr ; 
	for(int i = l ; i <= mid ; i++) update(1 , 1 , n - 1 , g[i].z , g[i].y) ; 
	for(int i = L ; i <= R ; i++){
		int g = query(1 , 1 , n - 1 , q[i].u , q[i].v - 1) ; 
		if(g && q[i].len % g == 0) ql.push_back(q[i]) ; 
		else qr.push_back(q[i]) ; 
	}
	int i = L ; 
	for(auto p : ql) q[i++] = p ; 
	int j = i - 1 ; 
	for(auto p : qr) q[i++] = p ; 
	solve(mid + 1 , r , j + 1 , R) ; 
	for(int i = l ; i <= mid ; i++) update(1 , 1 , n - 1 , g[i].z , 0) ; 
	solve(l , mid , L , j) ; 
}
signed main(){
//	freopen(".in" , "r" , stdin) ; 
//	freopen(".out" , "w" , stdout) ; 
	ios::sync_with_stdio(0) ; 
	cin.tie(0) ; cout.tie(0) ; 
	cin >> n >> Q ; 
	for(int i = 1 ; i <= n ; i++) cin >> f[i].y , f[i].z = i ; 
	for(int i = 1 ; i <= n ; i++) cin >> f[i].x ; 
	sort(f + 1 , f + n + 1 , cmp) ; 
	for(int i = 1 ; i <= n ; i++) ff[i] = f[i].x ; 
	for(int i = 1 ; i < n ; i++) g[i] = {f[i + 1].x - f[i].x , abs(f[i + 1].y - f[i].y) , i} ; 
	sort(g + 1 , g + n , cmp) ; 
	for(int i = 1 ; i <= Q ; i++){
		int a , b , l , r ; cin >> a >> b >> l >> r ; 
		ans[i] = -2 ; 
		int u = lower_bound(ff + 1 , ff + n + 1 , l) - ff , v = upper_bound(ff + 1 , ff + n + 1 , r) - ff - 1 ; 
		if(u < v && abs(a - b) % 2 == 0) q[++m] = {u , v , abs(a - b) / 2 , i} ; 
		else ans[i] = -1 ; 
	}
	solve(1 , n , 1 , m) ; 
	for(int i = 1 ; i <= Q ; i++) cout << (ans[i] == -2 ? -1 : ans[i]) << " " ; 
	return 0 ; 
}
/*

*/
```
::::
