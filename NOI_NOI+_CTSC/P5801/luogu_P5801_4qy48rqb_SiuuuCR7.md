### 题目大意：
有一棵根为 $1$ 的树，每个节点初始都是白色，Alice 能在这棵树的某个节点放下一个棋子，并使得该节点变为黑色，然后从 Bob 开始，两人能轮流移动这个棋子到当前所在节点的任意一个白色的祖先或者后代节点（不需要相邻的节点），并且将移动到的节点染为黑色。谁先不能移动就输了。
 
### 思路：

做的时候一直以为他的跳转是只能跳转到当前点的相邻结点，但其实这道题可以跳到任意祖先结点或者后代结点，其实不管是上面说的哪种情况都可以同样用判断图是否存在完美匹配解得。
  
### 两种情况：

1. 存在完美匹配：那么不管 Alice 从哪个点起步， Bob 都可以找到该点的匹配点并染色，这样下来最先无法染色的一定是 Alice。

2. 不存在完美匹配：那么 Alice 可以选择不在最大匹配中的点起步，假设起始点为 $a1$ ，Bob 走的下一步为 $b1,b1$ 其实必在最大匹配中，因为如果不在，那么 $(a,b)$ 又构成一个匹配，与最大匹配矛盾。那么接下来 Alice 就可以采取第一种情况中 Bob 的操作，因为 Bob 接下来是无法到达最大取匹配外的点的(假设 $b3$ 在最大匹配外，那么匹配 $(a1,b1)$ ， $(a2,b2),(a3,b3)$ 一直这样，这样的匹配数一定大于最大匹配 $(b1,a2),(b2,a3)$ ，后边都一样)，所以 Alice 只要走最大匹配外的点，接下来 Bob 只能走最大匹配内的点，类似于第一种情况只不过 Bob 先手，所以 Alice 必赢。

## CODE

```c
#include <bits/stdc++.h>
using namespace std;
#define ms(a, x) memset(a, x, sizeof(a))
#define fore(i, a, n) for (ll ll i = a; i < n; i++)
#define ford(i, a, n) for (ll ll i = n - 1; i >= a; i--)
#define si(a) scanf("%d", &a)
#define sl(a) scanf("%lld", &a)
#define sii(a, b) scanf("%d%d", &a, &b)
#define siii(a, b, c) scanf("%d%d%d", &a, &b, &c)
#define sll(a, b) scanf("%lld%lld", &a, &b)
#define slll(a, b, c) scanf("%lld%lld%lld", &a, &b, &c)
#define debug(a) cout << a << endl
#define pr(a) printf("%d ", a)
#define endl '\n'
#define pi acos(-1.0)
#define tr t[root]
#define IO ios::sync_with_stdio(false), cin.tie(0)
#define ull unsigned long long
#define py puts("Yes")
#define pn puts("No")
#define pY puts("YES")
#define pN puts("NO")
#define re(i, a, b) for (int i = a; i <= b; ++i)
#define de(i, a, b) for (int i = a; i >= b; --i)
#define all(x) (x).begin(), (x).end()
#define ls(x) x.resize(unique(all(x)) - x.begin())
const double eps = 1e-8;
inline int sgn(const double &x) { return x < -eps ? -1 : x > eps; }
typedef long long ll;
const ll inf = 0x3f3f3f3f;
const int MAXN = 1e5 + 5;
template <class T>
inline void cmin(T &a, T b) { ((a > b) && (a = b)); }
template <class T>
inline void cmax(T &a, T b) { ((a < b) && (a = b)); }
const ll mode = 20090126;
int f[MAXN];
vector<int> edge[MAXN];
void dfs(int x, int fa){
	for (auto to : edge[x]){
		if (to == fa)
			continue;
		dfs(to, x);
		f[x] += f[to];
	}
	if (f[x])
		f[x]--;
	else
		f[x] = 1;
}
int main(){
	int n;
	si(n);
	for (int i = 1; i < n; i++){
		int u, v;
		sii(u, v);
		edge[u].push_back(v);
		edge[v].push_back(u);
	}
	dfs(1, 0);
	if (!f[1])
		printf("Bob\n");
	else
		printf("Alice\n");
	return 0;
}
```


### 完结撒花，谢谢！！！
