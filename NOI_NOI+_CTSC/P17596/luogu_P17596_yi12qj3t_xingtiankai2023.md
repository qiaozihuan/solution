第一次 div.2 rk1，写一篇题解记录一下（虽然说我赛时是用的 $O(n\log n+q\log^2n)$ 极限过的）。
# 思路
以下定义高 $w$ 位为第 $w\sim 59$ 位，低 $w$ 位为 $0\sim w$ 位。
## 暴力做法
考虑从高到低枚举每一位，假设已经枚举到了第 $w$ 位，使得 $\operatorname{OR}_{i=1}^n (a_i+t)\ge k$ 的高 $w + 1$ 位合法最小值为 $x$，那么我们的目标是找到最小的 $y$ 使得第 $w$ 位也合法。  
### $k$ 的第 $w$ 位为 $1$
若存在一个 $a_i + x$ 的第 $w$ 位为 $1$，则令 $y \gets 0$，否则令 $y \gets \min(2 ^ w - (a_i + x)\bmod2^w)$。
### $k$ 的第 $w$ 位为 $0$
若存在一个 $a_i + x$ 的第 $w$ 位为 $1$，则退出循环。

:::info[代码]
```
int ans = 0;
    for (int i = 1; i <= q; i++) {
        int k = read() ^ (o * ans);
        ans = 0;
        for (int w = 59; w >= 0; w--) {
            if (k >> w & 1) {
                int mn = inf;
                for (int j = 1; j <= n; j++) {
                    if ((a[j] + ans) >> w & 1) {
                        mn = 0;
                        break;
                    }
                    mn = min(mn,(1ll << w) - (a[j] + ans) % (1ll << w));
                }
                ans += mn;
            }
            else {
                bool ok = false;
                for (int j = 1; j <= n; j++) {
                    if ((a[j] + ans) >> w & 1) {
                        ok = true;
                        break;
                    }
                }
                if (ok) break;
            }
        }
        cout << ans << " ";
    }
    cout << "\n";
```

:::
时间复杂度：$O(nq\log V)$。
## 正解
仍旧从高到低枚举每一位，假设已经枚举到了第 $w$ 位，显然所有的操作只跟最低的 $w$ 位有关，所以后文我们默认只考虑低 $w$ 位。  
设 $x$ 的第 $w$ 位为 $u$，$a_i$ 的第 $w$ 位为 $v$，$mx_{0 / 1}$ 为第 $w$ 位是 $0/1$ 时 $a_i$ 的最大值，$mn_{0 / 1}$ 为第 $w$ 位是 $0/1$ 时 $a_i$ 的最小值。  
### $k$ 的第 $w$ 位为 $1$
*  若 $u = v$，则 $a_i+x$ 只与低 $w - 1$ 位相关，令 $y \gets \min(y,max(0,2^w - (mx_u+x)\bmod 2^{w + 1}))$。
*  若 $u \neq v$，则 $a_i + x\in [2^w,2^{w + 1}+2^w-2]$。
    *  若 $\exists a_i,a_i+x\in[2^w,2^{w + 1} - 1]$，即 $mn_v+x$ 的第 $w$ 位为 $1$，令 $y\gets 0$。
    *  否则，令 $y\gets \min(y,2^{w + 1} + 2^w - (mx_v +x))$。
### $k$ 的第 $w$ 位为 $0$
若 $mx_u + x$ 的第 $w$ 位为 $1$，或 $mn_{u\oplus 1} + x$ 的第 $w$ 位为 $1$，则退出循环。  
时间复杂度：预处理 $mn$ 和 $mx$ 的复杂度为 $O(n\log V)$，每次询问的复杂度为 $O(\log V)$，总的时间复杂度 $O((n + q)\log V)$。
# 代码
```
#include<iostream>
using namespace std;
#define int long long
#define inf 0x3f3f3f3f3f3f3f3f
int read() {
	int x=0,f=1;char ch=getchar();
	while (ch<'0'||ch>'9'){if (ch=='-') f=-1;ch=getchar();}
	while (ch>='0'&&ch<='9'){x=x*10+ch-48;ch=getchar();}
	return x*f;
}
const int N = 3e5 + 10,LN = 65;
int T,o;
int n,q;
int a[N];
int mx[LN][2]; // 只考虑0-i位，且第i位为0/1时的最大值
int mn[LN][2]; // 只考虑0-i位，且第i位为0/1时的最小值
void solve() {
    n = read(),q = read();
    for (int i = 1; i <= n; i++) {
        a[i] = read();
    }
    for (int j = 59; j >= 0; j--) {
        int mask = (1ll << (j + 1)) - 1;
        mx[j][0] = mx[j][1] = -inf;
        mn[j][0] = mn[j][1] = inf;
        for (int i = 1; i <= n; i++) {
            int val = a[i] & mask;
            int r = val >> j & 1;
            mx[j][r] = max(mx[j][r],val);
            mn[j][r] = min(mn[j][r],val);
        }
    }
    int ans = 0;
    for (int i = 1; i <= q; i++) {
        int k = read() ^ (o * ans);
        ans = 0;
        for (int w = 59; w >= 0; w--) {
            if (k >> w & 1) {
                int mask = (1ll << (w + 1)) - 1;
                int val = ans & mask;
                int delta = inf;
                if (val >> w & 1) {
                    if (mx[w][1] != -inf) {
                        delta = min(delta,(1ll << (w + 1)) + (1ll << w) - (mx[w][1] + val));
                    }
                    if (mn[w][0] != inf) {
                        if ((mn[w][0] + val) >> w & 1) {
                            delta = 0;
                        }
                        else {
                            delta = min(delta,(1ll << (w + 1)) + (1ll << w) - (mx[w][0] + val));
                        }
                    }
                }
                else {
                    if (mx[w][0] != -inf) {
                        delta = min(delta,(1ll << w) - (mx[w][0] + val));
                    }
                    if (mn[w][1] != inf) {
                        if ((mn[w][1] + val) >> w & 1) {
                            delta = 0;
                        }
                        else {
                            delta = min(delta,(1ll << (w + 1)) + (1ll << w) - (mx[w][1] + val));
                        }
                    }
                }
                delta = max(0ll,delta);
                ans += delta;
            }
            else {
                int mask = (1ll << (w + 1)) - 1;
                int val = ans & mask;
                int r = val >> w & 1;
                if ((mx[w][r] != -inf && ((mx[w][r] + val) >> w & 1)) || (mn[w][r ^ 1] != inf && ((mn[w][r ^ 1] + val) >> w & 1))) {
                    break;
                }
            }
        }
        cout << ans << " ";
    }
    cout << "\n";
}
signed main() {
    T = read(),o = read();
    while (T--) {
        solve();
    }
    return 0;
}
```
