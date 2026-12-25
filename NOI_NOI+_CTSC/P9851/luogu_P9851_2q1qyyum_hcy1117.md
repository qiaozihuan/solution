## Sol

好题啊。其实做法和 [@\_Communist](https://www.luogu.com.cn/user/857014) 大佬是一样的，主要是严格证明了步数为什么 $\le 2n$。

#### 构造方法

首先你可以求出每个点的操作次数的奇偶性。具体的因为有 $x_{i - 1} \oplus x_i \oplus x_{i + 1} = s_i \oplus 1$，所以我们只要枚举前两个 $x_1,x_2$ 的值就可以递推出所有 $x_i$。假设已经求出一组可行的 $x$，考虑构造，最终目标是使得所有 $x_i = 0$。

1. 首先若存在 $s_i = 0, x_i = 1$ 的，可以直接点燃 $i$。$x_i \to 0$。
2. 否则若存在 $s_i = 1, x_i = 1$，我们现在不能再一次点燃他，考虑使用额外的步数。可以证明一定存在一个 $s_i = 1, x_i = 1$ 的相邻两个位置中一定存在一个位置满足 $s_j = 0, x_j = 0$。

:::info[证明]
首先若场上不存在 $s_i = 0$ 的，说明当前火把全部点燃。那么说明已经调整完毕了，不用考虑。

否则一定存在一个位置满足 $s_u = 0, x_u = 0$。那么因为 $x_{i - 1} \oplus x_i \oplus x_{i + 1} = s_i \oplus 1$ 这个条件是始终不变的，所以有 $x_{u - 1} \oplus x_{u + 1} = 1$。那么可以发现 $x_{u - 1} = 1$ 或 $x_{u + 1} = 1$。因为不存在 $s_i = 0, x_i = 1$ 的。那么存在的就一定是 $s_i = 1, x_i = 1$ 的。所以证明成立。
:::

那么你可以依次点燃 $j, i, j$，使得 $x_i \to 0$。

#### 步数证明

这个算法看起来可以被卡到 $3 \sum x_i$。但实则不然，考虑证明：

:::success[可以证明每经过一次 $2$ 操作后就可以进行一次 $1$ 操作]{open}
首先你考虑进行 $2$ 操作的 $i$。因为一开始有 $s_i = 1, x_i = 1$。那么根据 $x_{i - 1} \oplus x_i \oplus x_{i + 1} = s_i \oplus 1 \Rightarrow x_{i - 1} \oplus x_{i + 1} = 1$。那么你发现他相邻的两个中一定是一个 $s_u = 0, x_u = 0$ 和一个 $s_v = 1, x_v = 1$。

那么你发现你操作了 $u, i, u$，那么 $s_v \to s_v \oplus 1 = 0$。那么下一步你一定可以用操作 $1$ 直接操作 $v$。

所以总步数最多是 $\frac{\sum x_i}{2} \times (3 + 1) = 2\sum x_i$ 的。
:::

实现的话随便按照这个思路弄一下就可以了。

#### Code

```cpp
#include<bits/stdc++.h>
#define bk(v, i) (v[v.size() - (i)])
#define all(v) v.begin(), v.end()
#define rep(i, l, r) for(int i = (l);i <= (r);i++)
#define per(i, r, l) for(int i = (r);i >= (l);i--)
using namespace std;

const int INF = sizeof(int) == 4 ? (int)1e9 + 1 : (int)1e18 + 1;
template <typename T> inline void chkmax(T& x, T y){ ( x < y ) && ( x = y ); }
template <typename T> inline void chkmin(T& x, T y){ ( x > y ) && ( x = y ); }

namespace my 
{
    const int N = 1e5 + 5;
    int n;
    string _s;
    bool s[N], x[N];

    set<int> st[2][2];

    inline void solve (){
        rep(i, 0, 1) rep(j, 0, 1) st[i][j].clear();
        rep(i, 1, n) st[s[i]][x[i]].insert(i);
        // rep(i, 1, n) cerr << x[i] << " "; cerr << "\n";
        vector<int> ans;
        while(1){
            if(st[0][1].size()){
                int i = *st[0][1].begin(); st[0][1].erase(i);
                s[i] ^= 1, x[i] ^= 1;
                st[s[i]][x[i]].insert(i);
                ans.push_back(i);
                int l = i > 1 ? i - 1 : n, r = i % n + 1;
                st[s[l]][x[l]].erase(l), s[l] ^= 1, st[s[l]][x[l]].insert(l);
                st[s[r]][x[r]].erase(r), s[r] ^= 1, st[s[r]][x[r]].insert(r);
                continue ;
            }
            else if(st[0][0].size()){
                int u = *st[0][0].begin(); st[0][0].erase(u);
                int l = u > 1 ? u - 1 : n, r = u % n + 1;
                int i = x[l] ? l : r;
                st[1][1].erase(i);
                ans.push_back(u);
                ans.push_back(i);
                ans.push_back(u);
                l = i > 1 ? i - 1 : n, r = i % n + 1;
                s[i] ^= 1, x[i] ^= 1;
                st[s[i]][x[i]].insert(i);
                st[s[l]][x[l]].erase(l), s[l] ^= 1, st[s[l]][x[l]].insert(l);
                st[s[r]][x[r]].erase(r), s[r] ^= 1, st[s[r]][x[r]].insert(r);
            }
            else break;
        }
        cout << ans.size() << "\n";
        for(int i : ans) cout << i << " "; cout << "\n"; 
    }
 
    inline void main(){
        cin >> n;
        cin >> _s;
        rep(i, 1, n) s[i] = _s[i - 1] - '0';
        rep(a, 0, 1) rep(b, 0, 1){
            x[1] = a, x[2] = b;
            rep(i, 3, n) x[i] = s[i - 1] ^ 1 ^ x[i - 1] ^ x[i - 2];
            x[1] = s[n] ^ 1 ^ x[n] ^ x[n - 1];
            if(x[1] != a) continue ;
            x[2] = s[1] ^ 1 ^ x[1] ^ x[n];
            if(x[2] != b) continue ;
            solve();
            return ;
        }
        cout << "0\n";
        return ;
    }    
}

int main(){
    ios::sync_with_stdio(false);
    cin.tie(0), cout.tie(0);

    int t; cin >> t; while(t --) my :: main();

    return 0;
}
```
