可以钦定前若干个数 Alice 和 Bob 都会买，然后一部分是 Alice 或 Bob 其中一个人买，最后有些物品不买。

显然任意顺序都可以调整为上述形式。**注**：单买的时候没有钦定先 Alice 还是先 Bob。这个顺序可以混合。

分配一个给 Alice 和 Bob 共同持有的预算 $p$。那么留给 Alice 和 Bob 单买的预算为 $A-p$ 和 $B-p$。

设一个 dp 状态 $f_{o,i,j,p}$ 表示枚举了前 $i$ 个物品，Alice 还有 $i$ 元预算，Bob 还剩 $j$ 元预算，且还有 $p$ 元的共同预算。

初始对于所有 $p$，有 $f_{0,A-p,B-p,p}=0$，其余状态设为 $-\infty$。

记 $v=C_o,a=U_o,b=V_o$，则转移方程：

$$
\begin{aligned}
f_{o+1,i,j,p}&\longleftarrow f_{o,i,j,p}\\
f_{o+1,i,j,p-v}&\longleftarrow\max(f_{o+1,i,j,p-v},f_{o,i,j,p}+a+b)\\
f_{o+1,i-v,j,p}&\longleftarrow\max(f_{o+1,i,j,p-v},f_{o,i,j,p}+a)[i\geq v\gt j]\\
f_{o+1,i,j-v,p}&\longleftarrow\max(f_{o+1,i,j,p-v},f_{o,i,j,p}+b)[j\geq v\gt i]\\
\end{aligned}
$$

这里 $[i\geq v\gt j]$ 的前提是为了保证不可能变成双买。

第一个继承答案可能不好理解。因为有不选的物品，所以需要继承；又因为满意度**非负**，所以就算多继承了也不影响最终的答案。

---

这里 dp 的顺序对 dp 转移是有影响的，具体体现在 Alice 或 Bob 单买的时候。主要表现为可达性方面。

比如随便将样例 $3$ 换个顺序，你就会发现答案不一样。

最终物品顺序中**单买的部分**和我们的 动态规划的顺序 是同构的，所以必须规范一个 DP 的顺序。

如果前面出现了较小的数，那可能本来可以单买的会变成双买，白白丢失状态。于是降序排列显然是不劣的。

**注意**：这里对物品排的序并不直接是最终的物品顺序。

---

钦定最后共同预算 $p$ 会被花完，否则可能出现非法情况：

- 本来必须双买的变成可以单买。

这种情况其实可能会让满意度变大。

:::info[例]{open}
```input
2 4 3
3 1000 2
2 1 100
```

本来无论怎样的顺序，都一定会出现双买，但是这里如果最后剩了 $1$ 元的公共预算，那就可以 Alice 单买物品 $1$，然后 Bob 单买物品 $2$，导致答案变大为 $1100$ 元，实际上正确答案是 $1002$ 元。
:::

---

:::success[代码]
```cpp
/*

Start Code At <DATETIME> .

Code by Bestart (luogu uid : 1062290) .

*/

#include <bits/stdc++.h>
#define chkmax(x,y) x=max(x,y)
#define chkmin(x,y) x=min(x,y)
#define gc() (p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, fread_cnt, stdin), p1 == p2) ? EOF : *p1 ++)

using namespace std ;

using db = double ;
using ll = long long ;
using ldb = long double ;
using uint = unsigned int ;
using ull = unsigned long long ;

#define inline
//#define int long long

mt19937_64 rnd(chrono :: system_clock :: now() .time_since_epoch() .count()) ;
const size_t fread_cnt = 1<<20 ;
const size_t MN = 200 + 10 ;
const size_t MV = 120 + 10 ;
const int mod = 998244353 ;
const ll inf = 1e18 ;

char buf[fread_cnt] , *p1 = buf , *p2 = buf ;

template<typename T=int>
inline T read()
{
	T x = 0 ;  bool f = 0 ;  char ch = gc() ;
	while(ch < '0' || ch > '9')  f ^= ch == '-' , ch = gc() ;
	while(ch >= '0' && ch <= '9')  x = (x << 3) + (x << 1) + (ch ^ 48) , ch = gc() ;
	return f ? -x : x ;
}

struct node {
	int cost , a , b ;
} a[MN] ;


int n , A , B ;
ll f[2][MV][MV][MV] ;

inline bool solve()
{
	
	cin >> n >> A >> B ;
	for(int i = 1 ; i <= n ; ++ i)  cin >> a[i].cost >> a[i].a >> a[i].b ;
	sort(a+1, a+n+1, [](const node &x, const node &y){return x.cost>y.cost;}) ;  // 降序排列 
	for(int o = 0 ; o < 2 ; ++ o) 
		for(int i = 0 ; i <= A ; ++ i) 
			for(int j = 0 ; j <= B ; ++ j) 
				for(int p = 0 ; p <= min(A,B) ; ++ p) 
					f[o][i][j][p] = -inf ;
	for(int i = 0 ; i <= min(A,B) ; ++ i)  f[0][A-i][B-i][i] = 0 ;  // 初始状态 
	for(int o = 1 ; o <= n ; ++ o) {
		for(int i = 0 ; i <= A ; ++ i) {
			for(int j = 0 ; j <= B ; ++ j) {
				for(int p = 0 ; i+p <= A && j+p <= B ; ++ p) {
					f[o&1][i][j][p] = f[(o&1)^1][i][j][p] ;  // 继承答案（可以钦定当前物品不选） 
				}
			}
		}
		for(int i = 0 ; i <= A ; ++ i) {
			for(int j = 0 ; j <= B ; ++ j) {
				for(int p = 0 ; i+p <= A && j+p <= B ; ++ p) {
					if(f[(o&1)^1][i][j][p] == -inf)  continue ;  // 无效的转移边 
					int v=a[o].cost ;
					if(p >= v)  chkmax(f[o&1][i][j][p-v], f[(o&1)^1][i][j][p]+a[o].a+a[o].b) ;  // 共同购买 
					if(i >= v && v > j)  chkmax(f[o&1][i-v][j][p], f[(o&1)^1][i][j][p]+a[o].a) ;  // 只有 Alice 买 
					if(j >= v && v > i)  chkmax(f[o&1][i][j-v][p], f[(o&1)^1][i][j][p]+a[o].b) ;  // 只有 Bob 买 
				}
			}
		}
	}
	ll res = 0 ;
	for(int i = 0 ; i <= A ; ++ i) {
		for(int j = 0 ; j <= B ; ++ j) {
			chkmax(res, f[n&1][i][j][0]) ;  // 只保留最终共同预算为 0 的点 
		}
	}  // 因为存在一些无效点，所以需要枚举每种剩余钱数 
	cout << res << '\n' ;
	
	return 0 ;
}

signed main()
{
//	freopen(".in" , "r" , stdin) ;
//	freopen(".out" , "w" , stdout) ;
	
	cin .tie(0) -> sync_with_stdio(0) ;
	
//	system("fc .out .ans") ;
	
//	int __T_ ;  cin >> __T_ ;  while(__T_ --)  solve() ;
	
//	while(!solve()) ;
	
	solve() ;
	
	return 0 ;
}
```
:::
