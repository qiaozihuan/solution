# P8349 [SDOI/SXOI2022] 整数序列 题解

## 前言

VP SDOI 2022 Day1 的时候 T2 数位 DP 拿 35pts，T3 平方做法 MLE，这题想到和根号分治有关，但因为算错复杂度连第二档部分分都没想出来，鉴定为纯纯的耻辱。

## 题意回顾

给定长度为 $ n $ 的颜色序列 $ a $ 和数值序列 $ b $，每次询问所有颜色 $ x $ 和 $ y $ 的位置构成的子序列中，满足两种颜色数量相等的所有**非空连续子序列**的最大数值和。

$ 1 \le n \le 3 \times 10^5 $，$ 1 \le q \le 10^6 $，$ 1 \le a_i,x,y \le n $，$ x \ne y $，$ -10^9 < b_i \le 10^9 $，保证每次询问至少存在一个合法的非空连续子序列。

## 分析

* 考虑根号分治，记 $ S $ 为颜色出现次数多和少的分界点。

* 对于每个颜色出现次数都很少的情况，预先把每个颜色的所有位置拎出来，显然可以直接每次询问归并两种颜色的出现位置，以与两种颜色出现次数线性相关的算法解决，复杂度显然是 $ O(Sn) $ 量级。

* 对于两种出现次数很多的颜色，可以发现这些颜色不会很多，所有本质不同的询问的复杂度之和也不过 $ O(\frac{n^2}{S}) $ 量级。

* 注意记忆化本质相同的询问，显然将 $ x,y $ 调换是等价的。

* 以上两种情况均可暴力计算，我们可以拿到前 $ 6 $ 个测试点的合计 $ 30 $ 分。

* 显然，会有两种颜色出现次数一多一少的情况。我们发现对于一个出现少的颜色的每个位置，只有前两个未被标记为对答案有影响和后两个为被标记对答案有影响的出现次数多的位置可以被标记对答案有影响。因为如果连续太多只有多的那种颜色的话，显然这段区间如果被包含在答案里，则少的那种颜色无法与多的那种颜色平衡。故可以把区间长度缩减为 $ O(S) $ 量级。

* 找到最小的大于和最大的小于特定数的位置并标记可以用 `set` 实现，因为要找两次所以可以封装。

* 这里我们取 $ S $ 为一个和 $ \sqrt{n} $ 同阶的量，本代码中我们取 $ S=720 $。

* 因为本质上三类情况都是暴力，所以可以将暴力求解函数封装，注意清空颜色的 $ +1 $ 或 $ -1 $ 构成的前缀和桶子与撤销出现次数多的那种颜色的标记时，不能暴力清空，应该只更改被影响的部分。

* 不开 `long long` 见祖宗。

## AC 代码

```cpp
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <vector>
#include <set>
#include <map>
using namespace std;
const int N = 300005;
const int S = 720;
int n, q;
int a[N];
int b[N];
vector<int> g[N];
long long mp[N * 2];
int tp[N];
int yy[N];
set<int> se[N];
map<int, map<int, long long> > rem;
void solve(int x, int y, int tl) {
    int cur = 300000;
    long long val = 0;
    long long ans = -1e18 - 5;
    for(int i = 1; i <= tl; i++) {
        mp[cur] = min(mp[cur], val);
        if(a[tp[i]] == x) cur++;
        else cur--;
        val += b[tp[i]];
        ans = max(ans, val - mp[cur]);
    }
    cur = 300000;
    for(int i = 1; i <= tl; i++) {
        mp[cur] = 1e18 + 5;
        if(a[tp[i]] == x) cur++;
        else cur--;
    }
    if(x > y) swap(x, y);
    rem[x][y] = ans;
    printf("%lld\n", ans);
}
void gety(int y, int xi, int &ty) {
    set<int>::iterator it = se[y].lower_bound(xi);
    int ya = -1, yb = -1;
    if(it != se[y].end()) ya = yy[++ty] = *it;
    if(it != se[y].begin()) {
        it--;
        yb = yy[++ty] = *it;
    }
    if(ya != -1) se[y].erase(ya);
    if(yb != -1) se[y].erase(yb);
}
int main() {
    for(int i = 0; i <= 600000; i++) mp[i] = 1e18 + 5;
    scanf("%d%d", &n, &q);
    for(int i = 1; i <= n; i++) scanf("%d", &a[i]);
    for(int i = 1; i <= n; i++) scanf("%d", &b[i]);
    for(int i = 1; i <= n; i++) g[a[i]].push_back(i), se[a[i]].insert(i);
    int x, y;
    for(int i = 1; i <= q; i++) {
        scanf("%d%d", &x, &y);
        if(x > y) swap(x, y);
        if(rem.find(x) != rem.end() && rem[x].find(y) != rem[x].end()) {
            printf("%lld\n", rem[x][y]);
            continue;
        }
        if((g[x].size() <= S && g[y].size() <= S) || (g[x].size() > S && g[y].size() > S)) {
            int tl, tx, ty;
            tl = tx = ty = 0;
            for(int i = 1; i <= g[x].size() + g[y].size(); i++) {
                if(tx == g[x].size()) tp[++tl] = g[y][ty++];
                else if(ty == g[y].size()) tp[++tl] = g[x][tx++];
                else if(g[x][tx] < g[y][ty]) tp[++tl] = g[x][tx++];
                else tp[++tl] = g[y][ty++];
            }
            solve(x, y, tl);
            continue;
        }
        if(g[x].size() > S) swap(x, y);
        int ty = 0;
        for(int i = 0; i < g[x].size(); i++) {
            gety(y, g[x][i], ty);
            gety(y, g[x][i], ty);
        }
        sort(yy + 1, yy + ty + 1);
        int tl, tx, tyy;
        tl = tx = 0, tyy = 1;
        for(int i = 1; i <= g[x].size() + ty; i++) {
            if(tx == g[x].size()) tp[++tl] = yy[tyy++];
            else if(tyy > ty) tp[++tl] = g[x][tx++];
            else if(g[x][tx] < yy[tyy]) tp[++tl] = g[x][tx++];
            else tp[++tl] = yy[tyy++];
        }
        solve(x, y, tl);
        for(int i = 1; i <= ty; i++) {
            se[y].insert(yy[i]);
        }
    }
    return 0;
}

```
