使用 GPT 优化了表述。

感觉没有紫。

设 $nxt_i$ 表示 $i$ 往后一步最远到哪里，$pre_i$ 表示 $i$ 往前一步最远到哪里。

考虑怎么转化这个恰好两种方案。

对于二元组 $(i,j)$，每次贪心的让 $i$ 到 $\min(nxt,j)$ 可以得到步数最少的方案，同理贪心的从 $j$ 每次走到 $\max(pre,i)$ 得到的方案也满足步数最小。

设两种方案经过的点从小到大分别是 $a_1,a_2,\dots,a_k$，$b_1,b_2,\dots,b_k$。声称这个区间合法当且仅当，只存在一个 $t$ 满足 $a_t\neq b_t$，并且 $a_t=b_t+1$。证明一会再补。

接下来考虑统计答案。设两条最短路在 $u$ 处分叉，在 $v$ 处重新合并，中间经过的两个点分别为 $p-1,p$，那么一定满足 $p=nxt_u$、$pre_v=p-1$。我们只需要枚举这段分叉，再统计左右两侧能接上多少种公共路径。

设 $f_i$ 表示有多少个 $j\ge i$，满足从 $i$ 开始，每次跳到 $\min(nxt,j)$，到达 $j$ 后反过来一直跳 $pre$，恰好能到达 $i$，并且中间经过的位置与正着跳时经过的位置相同。

同理，设 $g_i$ 表示有多少个 $j\le i$，满足从 $i$ 开始，每次跳到 $\max(pre,j)$，到达 $j$ 后反过来一直跳 $nxt$，恰好能到达 $i$，并且中间经过的位置与倒着跳时经过的位置相同。

考虑 $f_i$ 的转移。首先空路径贡献 $1$。如果右端点 $j$ 满足 $i<j<nxt_i$，那么只有 $pre_j=i$ 时才能贡献；如果走到 $nxt_i$，则在 $pre_{nxt_i}=i$ 时，可以接上它的所有合法后缀。因此，当 $nxt_i>i$ 时，有

$$
f_i=1+\sum_{j=i+1}^{nxt_i-1}[pre_j=i]+[pre_{nxt_i}=i]f_{nxt_i}.
$$

若 $nxt_i=i$，则 $f_i=1$。按照下标从大到小计算即可。

同理，当 $pre_i<i$ 时，有

$$
g_i=1+\sum_{j=pre_i+1}^{i-1}[nxt_j=i]+[nxt_{pre_i}=i]g_{pre_i}.
$$

若 $pre_i=i$，则 $g_i=1$。按照下标从小到大计算即可。两个求和都可以利用区间端点的单调性，通过双指针和桶在线性时间内维护。

回到分叉的统计。对于满足 $v>nxt_u$、$pre_v=nxt_u-1$ 的 $(u,v)$，有 $pre_{pre_v}\le u$、$nxt_{nxt_u}\ge v$。按照这两个不等式是否取等，可以分成四类：

| 类别 | 条件 | 贡献 |
|---|---|---|
| 左右均可延伸 | $pre_{pre_v}=u,\ nxt_{nxt_u}=v$ | $g_u f_v$ |
| 仅右侧可延伸 | $pre_{pre_v}<u,\ nxt_{nxt_u}=v$ | $f_v$ |
| 仅左侧可延伸 | $pre_{pre_v}=u,\ nxt_{nxt_u}>v$ | $g_u$ |
| 左右均不可延伸 | $pre_{pre_v}<u,\ nxt_{nxt_u}>v$ | $1$ |

这里“不可延伸”表示这一侧的端点必须就是 $u$ 或 $v$；可以延伸时，则分别使用 $g_u$、$f_v$ 统计所有选择，其中已经包含不延伸的情况。

前两类枚举 $u$，直接令 $v=nxt_{nxt_u}$，检查对应条件后累加即可。第三类枚举 $v$，令 $u=pre_{pre_v}$，同样只需检查条件。

第四类需要统计满足 $nxt_u<v<nxt_{nxt_u}$、$pre_v=nxt_u-1$、$pre_{pre_v}<u$ 的位置 $v$。枚举 $u$，用桶维护当前区间内各个 $pre_v$ 的出现次数，答案增加桶中 $nxt_u-1$ 的出现次数。这个东西也可以双指针和桶维护。

总时间复杂度为 $O(n)$，空间复杂度为 $O(n)$。

注释的是没用双指针优化的 $O(n^2)$ 代码。


```cpp
#include <bits/stdc++.h>
using namespace std;

namespace z {

#define int long long
const int N = 2e6 + 5;
int f[N], g[N], nxt[N], pre[N], a[N], cnt[N];
void solve() {
    int n, d; cin >> n >> d;
    for(int i = 1; i <= n; i++) f[i] = g[i] = nxt[i] = pre[i] = a[i] = cnt[i] = 0;
    for(int i = 1; i <= n; i++) cin >> a[i];
    for(int i = 1, j = 1; i <= n; i++) {
        while(j + 1 <= n && a[j + 1] - a[i] <= d) j++;
        nxt[i] = j;
    }
    for(int i = n, j = n; i >= 1; i--) {
        while(j - 1 >= 1 && a[i] - a[j - 1] <= d) j--;
        pre[i] = j;
    }
    int l = n + 1, r = n;
    for(int i = n; i >= 1; i--) {
        f[i] = 1;
        if(pre[nxt[i]] == i) f[i] += f[nxt[i]];
        while(l > i + 1) cnt[pre[--l]]++;
        while(r > nxt[i] - 1) cnt[pre[r--]]--;
        f[i] += cnt[i];
        // for(int j = i + 1; j < nxt[i]; j++)
            // f[i] += i == pre[j];
    }
    for(int i = 1; i <= n; i++) cnt[i] = 0;
    l = 1, r = 0;
    for(int i = 1; i <= n; i++) {
        g[i] = 1;
        if(nxt[pre[i]] == i) g[i] += g[pre[i]];
        while(l < pre[i] + 1) cnt[nxt[l++]]--;
        while(r < i - 1) cnt[nxt[++r]]++;
        g[i] += cnt[i];
        // for(int j = pre[i] + 1; j < i; j++)
            // g[i] += i == nxt[j];
    }
    int ans = 0;
    for(int i = 1; i <= n; i++) {
        int j = nxt[nxt[i]];
        if(nxt[i] == nxt[nxt[i]]) continue;
        if(pre[j] != nxt[i] - 1) continue;
        if(pre[pre[j]] == i) ans += f[j] * g[i];
        if(pre[pre[j]] < i) ans += f[j];
    }
    for(int i = 1; i <= n; i++) {
        int j = pre[pre[i]];
        if(pre[i] == pre[pre[i]]) continue;
        if(nxt[j] - 1 != pre[i]) continue;
        if(nxt[nxt[j]] > i) ans += g[j];
    }
    for(int i = 1; i <= n; i++) cnt[i] = 0;
    l = 1, r = 0;
    for(int i = 1; i <= n; i++) {
        int x = nxt[i];
        while(r < nxt[x] - 1 && pre[pre[r + 1]] < i) cnt[pre[++r]]++;
        while(l < x + 1 && l <= r) cnt[pre[l++]]--;
        ans += cnt[x - 1];
        // for(int j = x + 1; j < nxt[x]; j++) 
            // ans += pre[j] == x - 1 && pre[pre[j]] < i;
    }
    cout << ans << '\n';
}
void main() {

    ios::sync_with_stdio(false);
    cin.tie(nullptr);cout.tie(nullptr);
    int C, T; cin >> C >> T;
    while(T--) solve();

}

#undef int

}


int main()
{
    z::main();
    return 0;
}
```
