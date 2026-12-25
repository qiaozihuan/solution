# P3553 [POI 2013] INS - Inspector 题解
其实一道很好的（毒瘤）二分题。
1.  先转化为一个判定性问题，然后构造方案。
2. check 维护。
- 按时间顺序处理证词。
- 维护当前在场人数 $cur$。
- 维护已完成任务人数 $d$。
- 维护需要但未到场人数 $nt$。
- 检查每个时刻是否满足人数要求。
3. 最后二分最大合法前缀长度 $k$。
```
#include <bits/stdc++.h>
using namespace std;
#define I return
#define love 0
#define Sasuke ;
#define forever ;
#define ios ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
#define ll long long
const int N = 100010;
const int INF = 0x3f3f3f3f;
int n, m, T;
int t[N], u[N], v[N];
int mn[N], mx[N], tot[N], st[N], en[N];
bool ok(int M)
{
    for (int i = 1; i <= n; i++)
        mn[i] = INF, mx[i] = -INF;
    for (int i = 1; i <= m; i++)
        tot[i] = st[i] = en[i] = 0;

    for (int i = 1; i <= M; i++)
    {
        mn[u[i]] = min(mn[u[i]], t[i]);
        mx[u[i]] = max(mx[u[i]], t[i]);
        if (tot[t[i]] && tot[t[i]] != v[i] + 1)
            return false;
        tot[t[i]] = v[i] + 1;
    }

    for (int i = 1; i <= n; i++)
        if (mx[i] != -INF)
            st[mn[i]]++, en[mx[i]]++;

    int sum = 0, cur = 0, d = 0, nt = 0;
    for (int i = 1; i <= m; i++)
    {
        if (tot[i])
        {
            cur += st[i];
            if (cur > tot[i])
                return false;
            if (st[i] <= nt)
                nt -= st[i];
            else
                sum += st[i] - nt, nt = 0;
            if (cur + nt + d < tot[i])
                sum += tot[i] - cur - nt - d, nt = tot[i] - cur - d;
            else
            {
                if (cur + nt > tot[i])
                    nt = tot[i] - cur, d = 0;
                else
                    d = tot[i] - cur - nt;
            }
            cur -= en[i], d += en[i];
        }
    }
    return sum <= n;
}

int main()
{
    ios
            cin >>
        T;
    while (T--)
    {
        cin >> n >> m;
        for (int i = 1; i <= m; i++)
            cin >> t[i] >> u[i] >> v[i];
        int l = 1, r = m + 1, ans = 0;
        while (l < r)
        {
            int mid = (l + r) >> 1;
            if (ok(mid))
                l = mid + 1, ans = mid;
            else
                r = mid;
        }
        cout << l - 1 << '\n';
    }
    I love Sasuke forever
}
```
