求赞 /kel

### [luogu - P10612 [BalticOI 2001] Box of Mirrors](https://www.luogu.com.cn/problem/P10612)
> 一个 $n \times m$ 的网格图，每个格子可以插一个从左下到右上的镜子，每个边界有个编号（编号方式见题中的例子）。
>
> 给从每个边界打光需要射出来的边界，构造一个放镜子方案。
>
> 题目保证有解，$1 \le n,m \le 100$。

关于有无解，一个上面的边界要到下面的边界显然是无解的，不过题目保证有解。

光路可逆，所以考虑左下方的 $n+m$ 个边界即可。

------------

$m=1$ 或 $n=1$ 时做法显然。

考虑推广式，先考虑编号 $n+m$ 的边界，可以得到第 $m$ 列最下面的镜子的位置，可上面怎么搞？如果全部填镜子会怎样。

这是一个归纳形式，每次减掉右边一列，然后所有边界的目标都下移了一位，可是边界与边界目标平行怎么办？这一行直接提前删掉即可。

这是一种推广式的做法，还有种贪心做法（个人感觉这两种做法难度差不多）：

- 贪心地，从 $1$ 到 $n+m$ 枚举边界编号，到某一列，能往上拐就往上拐。
- 感性理解就是给后面留更多的可能性，严谨证明考虑归纳法：
	- 考虑当前情况是一些列存在镜子，且这个镜子的位置随着列编号增加而上升。如图：![image](https://img2024.cnblogs.com/blog/3232771/202510/3232771-20251025181809942-1974462255.png)
	- 发现操作之后镜子的位置还是单调的。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ALL(x) (x).begin(),(x).end()
#define rALL(x) (x).rbegin(),(x).rend()
#define srt(x) sort(ALL(x))
#define rev(x) reverse(ALL(x))
#define rsrt(x) sort(rALL(x))
#define szsz(x) (int)(x.size())
#define lb(v,x) (int)(lower_bound(ALL(v),x)-v.begin())
#define ub(v,x) (int)(upper_bound(ALL(v),x)-v.begin())
#define uni(v) v.resize(unique(ALL(v))-v.begin())
using LL =  long long;
using DD = double; // 可改 long double 
using ULL = unsigned long long;
using UI = unsigned int;
using PII = pair<int, int>;
using i128 = __int128_t;

int n, m, a[403], b[403], _b[403], ans[403][403];

bool check() {
    for (int i = 1; i <= 2 * (n + m); i++) {
      int x = (i <= n? i: (i <= n + m? n + 1: (i <= n + m + n? n + m + n - i + 1: 0)));
      int y = (i <= n? 0: (i <= n + m? i - n: (i <= n + m + n? m + 1: n + m + n + m - i + 1)));
      int dx = (i <= n? 0: (i <= n + m? -1: (i <= n + m + n? 0: 1)));
      int dy = (i <= n? 1: (i <= n + m? 0: (i <= n + m + n? -1: 0)));
      do {
        x += dx; y += dy;
        if (ans[n - x + 1][y]) swap(dx, dy), dx = -dx, dy = -dy;
      } while (x >= 1 && x <= n && y >= 1 && y <= m);
      int cur = y == 0? x: (x == n + 1? y + n: (y == m + 1? n - x + 1 + n + m: m - y + 1 + n + m + n));
      if (cur != a[i]) return 0;
    } return 1;
  }

int main(){
  ios::sync_with_stdio(0), cin.tie(0);
//   freopen("test.in", "r", stdin);
//   freopen("test.out", "w", stdout);
  cin >> n >> m;
  for(int i = 1; i <= 2 * (n + m); i++) cin >> a[i];
  for(int i = n + m + 1; i <= n + m + n; i++){
    b[i - n - m] = (a[i] > n ? a[i] : n - a[i] + 1);
  }
  for(int i = n + m; i > n; i--){
    int p = 0;
    
    for(int j = 1; j <= n; j++) if(b[j] == i) p = j;
    if(!p) continue;
    ans[p][i - n] = 1;
//    cout << p << "\n";
    for(int j = 1; j <= n; j++) _b[j] = b[j];
    
    int _i = n + m + n + (n + m - i + 1), _I = (a[_i] > n ? a[_i] : n - a[_i] + 1);
    int la = p;
    for(int j = p + 1; j <= n; j++){
      if(b[j] == j){
        continue;
      }
      _b[la] = b[j], ans[j][i - n] = 1, la = j;
    }
    _b[la] = _I;
    for(int j = 1; j <= n; j++) b[j] = _b[j];
//    for(int j = 1; j <= n; j++) cout << b[j] << " ";
//    cout << "\n";
  }
//  cout << "&& " << check() << "\n";
  for(int i = n; i >= 1; i--){
    for(int j = 1; j <= m; j++) cout << ans[i][j] << " ";
    cout << "\n";
  }
  return 0;
}
```
