出题人题解。

这题似乎有各种奇奇怪怪的做法。

### Subtask #0

暴力 dp，记 $f_{i,j,k}$ 表示第 $i$ 位总和为 $j$ 这个位置填了 $k$。其中第二维范围是 $O(n^2)$ 的，转移 $O(1)$，时间复杂度 $O(n^4)$，空间滚掉 $i$ 那一维就是 $O(n^3)$ 的。

### Subtask #2

以下命题默认 $|x_i| \le i$。

纯初一数学推导。

绝对值有点麻烦，考虑扔掉。两边平方得 $x_i^2=x_{i-1}^2+2x_{i-1}+1$。

把 $n$ 个式子全部加起来得到 $x_n^2=\sum \limits_{i=1}^{n-1} 2x_i+n$，移项得 $\sum x_i=\frac{1}{2}(x_n^2+2x_n-n)=\frac{1}{2}[(x_n+1)^2-(n+1)]$。

于是我们目标让 $x_n$ 接近 $\sqrt {n+1}-1$，考虑什么时候 $x_n$ 是合法的，我们证明当且仅当 $x_n$ 和 $n$ 同奇偶时合法。

必要性：$x_n$ 和 $n$ 显然同奇偶。

充分性：多余的部分只需要一开始不断循环 $[-1,0]$，然后一直加上去即可，$x_n=n$ 显然是可行的。

所以答案就是 $\min \limits_{x+n=2k(k \in \mathbb{Z})} \{\frac{1}{2}|(x+1)^2-n-1|\}$，在  $\sqrt {n+1}-1$ 附近枚举 $x$ 即可。

### Subtask #3

由 Subtask #2 可知 $s(x)$ 只和 $x_n$ 的取值有关，所以我们只关心 $x_n$，记最后一个限制的位置是 $k$ 要求为 $t$。

注意到最后的式子包含 $(x_n+1)^2$，令 $y_i=|x_i+1|$，此时要求 $y_k=|t+1|$，$n-k$ 变化后到 $y_n$，显然每次我们可以让绝对值变化 $\pm 1$（$x_i$ 非负 $+1$，$x_i$ 为负 $-1$，符号是可以自由切换的），而且变化次数不能超过 $n-k$，当然还需要保证奇偶性。

找到最接近 $\sqrt {n+1}$ 且满足条件的 $y_n$ 即可。

### Sol

结合上面的做法只需要判断两个限制之间是否有解，记相邻两个限制是 $x_y=a$ 和 $x_z=b$，$x_0=0$ 同样看作一个限制。

- $y,a$ 和 $z,b$ 两两奇偶性不同显然无解。
- $y=z$，$a \ne b$ 显然无解。
- $y<z$，记 $p=z-y-1$，$|x_{y+1}|$ 是定值，先推一步得可能的集合是 $\{-a-1,a+1\}$，后面的都是没有限制的，对于这两个数推出两个范围 $[-a-1-p,-a-1+p]$，$[a+1-p,a+1+p]$，归纳法易证，判断 $b$ 是否在里面即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define endl '\n'

const int N = 2e5 + 10;
const int inf = 2e18;

int n,m,k;
struct node{ int pos,w; };
node a[N];

bool cmp (node x,node y){ return x.pos < y.pos; }
void solve(){
    cin >> n >> m; 
    int k = 0,t = 0;
    for (int i = 1 ; i <= m ; i++){
        int w,c; cin >> w >> c;
        if (w > k) k = w,t = c;
        a[i] = (node){w,c};
    }
    a[++m] = (node){0,0};
    sort(a + 1,a + m + 1,cmp);
    for (int i = 1 ; i < m ; i++){
    	int y = a[i].pos,aa = a[i].w;
    	int z = a[i + 1].pos,bb = a[i + 1].w;
    	if ((z & 1) != (abs(bb) & 1)) return cout << "-1\n",void();
    	if (y == z){
    		if (aa != bb) return cout << "-1\n",void();
		}else{
			int len = z - y - 1;
			int sl = -aa - 1 - len,sr = -aa - 1 + len;
			int tl = aa + 1 - len,tr = aa + 1 + len;
			if ((bb < sl || sr < bb) && (bb < tl || tr < bb)) return cout << "-1\n",void();
		}
	}
    t = abs(t + 1);
    int ll = max(0ll,t - n + k),rr = t + n - k,g = sqrt(n + 1);
    if (!ll && (t + n - k) & 1) ll++;
    int b[2] = {ll,rr};
    if (ll <= g && g <= rr){
        b[0] = g; b[1] = g + 2;
        if ((ll & 1) != (g & 1)) b[0] = (!b[0] ? ll : b[0] - 1),b[1]--;
        for (int i = 0 ; i < 2 ; i++) if (b[i] < ll || b[i] > rr) b[i] = ll;
    }else{
        b[0] = ll; b[1] = rr;
    }
    int ans = inf;
    for (int i = 0 ; i < 2 ; i++) ans = min(ans,abs(b[i] * b[i] - n - 1) / 2);
    cout << ans << endl;
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);
    int T = 1; cin >> T;
    while (T--) solve();
    return 0;
}
```
