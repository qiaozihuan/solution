神奇小题目。

首先我们注意到，假定已经确定被购买的奶牛的集合 $S$，则必然存在一个最优解，使得 $S$ 中 $P_i - C_i$ 前 $k$ 大的奶牛使用了优惠券，证明如下：

$\qquad$ 假设使用优惠券的集合为 $S'$，$|S'| = k$，则花费为：

$$
\begin{aligned}
& \sum_{i \in S \land i \notin S'} P_i + \sum_{i \in S'} C_i\\
= & \sum_{i \in S} P_i - \sum_{i \in S'} P_i + \sum_{i \in S'} C_i\\
= & \sum_{i \in S} P_i - \sum_{i \in S'} (P_i - C_i)
\end{aligned}
$$

$\qquad$ 其中 $\sum_{i \in S} P_i$ 为定值，则 $\sum_{i \in S'} (P_i - C_i)$ 需最大，即 $S$ 中 $P_i - C_i$ 前 $k$ 大的在 $S'$ 中。

现在我们假设 $S = \{1, 2, \cdots, N\}$，调整 $S$ 使得其最小花费 $\le m$，考虑从 $S$ 中删除一个元素 $x$ 对最小花费的贡献：

1. $x \notin S'$，则最小花费减小 $P_x$。
2. $x \in S'$，此时 $x$ 被删除后，满足 $P_i - C_i$ 最大的 $i\ (i \notin S')$ 被并入 $S'$，则最小花费减小 $C_x + P_i - C_i$。

则欲使最终 $|S|$ 最大，则需要每次选取对最小花费减小的贡献最大的 $x$ 删除，即删除 $\max_{x \notin S'} P_x$ 或 $\max_{x \in S'} C_x + \max_{i \notin S'}(P_i - C_i)$，直至最小花费 $\le m$ 时结束。

代码如下：

```cpp
#include <cstdio>
#include <cstdlib>
#include <algorithm>
#include <queue>

#define MAXN 50005

using namespace std;

typedef long long ll;

struct pr {
    int p, c, id;

    bool operator < (const pr& o1) const {
        return p - c < o1.p - o1.c;
    }
} cow[MAXN];

struct pr0 {
    int c, id;

    bool operator < (const pr0& o1) const {
        return c < o1.c;
    }
};

struct pr1 {
    int p, c, id;

    bool operator < (const pr1& o1) const {
        return p < o1.p;
    }
};

int n, k;
ll m; bool vis[MAXN];
priority_queue <pr, vector <pr>, less <pr> > q;
priority_queue <pr0, vector <pr0>, less <pr0> > q1;
priority_queue <pr1, vector <pr1>, less <pr1> > q2;

bool cmp(const pr& o1, const pr& o2) {
    return o1.p - o1.c > o2.p - o2.c;
}

int main() {
    scanf("%d %d %d", &n, &k, &m);
    for(int i = 1; i <= n; i++) {
        scanf("%d %d", &cow[i].p, &cow[i].c);
        cow[i].id = i;
    }
    int ans = n;
    ll cost = 0LL;
    sort(cow + 1, cow + n + 1, cmp);
    for(int i = 1; i <= k && i <= n; i++) {
        q1.push((pr0){cow[i].c, cow[i].id});
        cost += (ll)cow[i].c;
    }
    for(int i = k + 1; i <= n; i++) {
        q.push((pr){cow[i].p, cow[i].c, cow[i].id});
        q2.push((pr1){cow[i].p, cow[i].c, cow[i].id});
        cost += (ll)cow[i].p;
    }
    while(cost > m) {
        while(!q.empty() && vis[q.top().id]) q.pop();
        while(!q2.empty() && vis[q2.top().id]) q2.pop();
        if(q.empty() || q2.empty()) {
            pr0 cmax = q1.top();
            q1.pop();
            cost -= (ll)cmax.c;
            --ans;
        }
        else {
            pr1 pmax = q2.top();
            pr0 cmax = q1.top();
            pr decmax = q.top();
            if(pmax.p > cmax.c + decmax.p - decmax.c) {
                cost -= (ll)pmax.p;
                --ans;
                vis[pmax.id] = true;
                q2.pop();
            }
            else {
                cost -= (ll)(cmax.c + decmax.p - decmax.c);
                --ans;
                vis[decmax.id] = true;
                q.pop();
                q1.pop();
                q1.push((pr0){decmax.c, decmax.id});
            }
        }
    }
    printf("%d\n", ans);
    return 0;
}
```
