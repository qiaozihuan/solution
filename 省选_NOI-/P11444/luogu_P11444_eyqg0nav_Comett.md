2026.8.4upd: ~~我去居然不能保证(i + 1,r - 1)都会被消除~~，感谢指正。

~~本蒟蒻的第一篇题解。~~

很有意思的区间 dp 题，居然还可以交题解，赶紧来水一发。

首先对于这道题，肯定是记忆化搜索更好写一点吧~


我们考虑设计状态。将原正整数序列设为 $a$，使用数组 $dp[l][r][k]$ 表示处理从 $l$ 到 $r$ 的一段区间，并且在区间的右侧有 $k$ 个小球与 $a[r]$ 颜色相同。

然后我们就可以开始记忆化搜索了。

搜索的 $solve$ 函数有三个参数 $l,r,k$，每次 $solve$ 返回的 $dp$ 的值表示计算区间 $[l,r]$，且在 $a[r]$ 的右侧有 $k$ 个球与其颜色相同时的最大得分。

不难注意到，我们需要考虑两种情况。
1. 立即删除 $a[r]$ 及其右边 $k$ 个同色球，共 $k+1$ 个。
2. 不动 $a[r]$，尝试将其与前面的同色位置合并。

即要不就不删，要删就一次把一段全删掉（不能全删掉就删 $X_{\text{max}}$）个最优。

搜索环节就这么愉快地结束了。

那么在主函数里，我们只需要去枚举一下 $l,r$ 就可以了~ ~~我是绝对不会告诉你我以为序列肯定会删空然后没有枚举区间导致卡在 65pts 的唐诗经历的。~~

最后附上带注释的 AC 代码，请放心食用 qwq
```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 105;
int n, xmin, xmax;
int a[N];
int dp[N][N][N];
bool vis[N][N][N];
int f[N];

// 返回 -1 表示 [l, r] 和右侧 k 个同色球无法完全消除
int solve(int l, int r, int k) {
    if (l > r) return 0;
    if (vis[l][r][k]) return dp[l][r][k];
    vis[l][r][k] = true;
    int res = -1;
    //情况1：直接把 a[r] 和右侧 k 个同色球一起删掉
    int total = 1 + k;
    if(total >= xmin && total <= xmax){
        int left = solve(l, r - 1, 0);
        if (left != -1) {
            res = max(res, left + total * total);
        }
    }
    //情况2：把 a[r] 和前面同色的 a[i] 合并
    for(int i = l; i < r; i++){
        if(a[i] != a[r]) continue;
        int mid = solve(i + 1, r - 1, 0);
        if(mid == -1) continue;
        int right = solve(l, i, k + 1);
        if(right == -1) continue;
        // 先消除 (i+1, r-1)，再将 a[r] 和 k 个球附加到 i 上（变成 k+1），消不了就寄了
        res = max(res, mid + right);
    }
    return dp[l][r][k] = res;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
    cin >> n;
    for(int i = 1; i <= n; i++) cin >> a[i];
    cin >> xmin >> xmax;
    for(int i = 0; i < N; i++){
        for(int j = 0; j < N; j++){
            for(int k = 0; k < N; k++){
                dp[i][j][k] = -1;
                vis[i][j][k] = false;
            }
        }
    }
    f[0] = 0;
    for(int i = 1; i <= n; i++){
        //第 i 个位置可以保留不删，所以继承 f[i - 1]
        f[i] = f[i - 1];
        for(int j = 1; j <= i; j++){
            int val = solve(j, i, 0);
            if(val != -1){
                f[i] = max(f[i], f[j - 1] + val);
            }
        }
    }
    cout << f[n] << '\n';
    return 0;
}
```

如果你觉得对你有帮助的话请一定要点个赞呀~
