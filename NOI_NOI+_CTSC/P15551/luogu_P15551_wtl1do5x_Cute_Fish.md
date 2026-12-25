这也太牛了/bx/bx

根据简单版的道理，我们需要把询问类型为 $2$ 的一次询问留到最后区分 $0,1$。由于这题改为了区间，所以不能用简单版二进制拆分的套路。那咋办/kel。

一个观察就是，你把这个排列劈成两段，那么这两段询问出来的结果是一样的。

还是从次数限制 $2\log n$ 入手，我们依旧考虑二分。

首先，将排列分成两个区间，那么对他们询问出的结果一定是相同的，不妨记为 $x$。考虑继续把分成 $4$ 个小区间，~~不难发现~~对这四个小区间询问，询问结果中最小的 $2$ 个一定相同，且对应的区间中必定有 $0$。

:::info[证明]
不妨设四个区间分别为 $A,B,C,D$，其中 $A,B$ 相邻，钦定 $0$ 在 $A$ 区间中，对四个区间查询出的结果分别为 $a,b,c,d$。

那么显然 $a\le x$。对 $a,x$ 的大小关系进行分讨：

+ $a<x$。 此时说明 $>a$ 的一些数和 $a$ 一定被分到了 $B$ 里，且 $<a$ 的数全都在 $A$ 里， 那么 $b=a<x$，又有 $c,d>x$ 故这种情况符合原命题。

+ $a=x$。此时显然 $b>x$，又由于 $C,D$ 中存在 $x$，故此时一定有 $a=c=x$ 或 $a=d=x$。这种情况也符合原命题。

综上，原命题成立。

:::

那么我们不断的分下去。就可以得到一个询问次数 $4\log n$ 的做法，无法通过。考虑瓶颈在于每次要问 $4$ 个区间，能否只问两个呢？这样询问次数就来到了 $2\log n$ 可以通过了。

答案是可以的，设当前划分的区间分别为 $A,B,C,D$，划分前询问结果为 $x$。

:::info[Tips]
这里的 $A,B,C,D$ 和证明中钦定的不同，此处区间两两相邻，$0$ 也不一定在 $A$ 中。
:::

不妨只问出 $A,D$ 的结果 $a,d$，考虑进行分讨：

+ $a=d=x$。 此时，显然我们要的最小值区间即为 $A,D$。

+ $a=x,d>x$。 此时，最小值区间显然只能是 $A,C$ 或 $A,D$ 又由于 $d>x$ 所以应为 $A,C$。

+ $a>x,d=x$。与上一种情况同理。

+ $a>x,d>x$。根据证明，一定有两个区间询问结果 $\le x$ 那么此时对应的区间即 $B,C$。

+ $a<x$。此时，也是根据证明，最小值区间必为 $A,B$。

+ $d<x$。与上一种情况同理。

在划分区间的同时维护 $x$，即可做到 $2\log n$ 次询问。注意区间退化成点时要特殊处理，最后要用一次询问 $2$ 区分出 $0,1$。

那么总询问次数即 $2\log n+1$，在 $n=10^5$ 时至多 $35$ 次，可以通过。

:::success[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
#define int ll
const int N = 1e5 + 7;
int n;
inline int query1(int l, int r)
{
    cout << "? 1 " << l << " " << r << endl;
    int res;
    cin >> res;
    return res;
}
inline int query2(int l, int r)
{
    cout << "? 2 " << l << " " << r << endl;
    int res;
    cin >> res;
    return res;
}
signed main()
{
    cin >> n;
    if (n == 1)
    {
        cout << "! " << 1 << endl;
        return 0;
    }
    int L = 1, R = (n + 1) / 2;
    int l = R + 1, r = n;
    int lst = query1(L, R);
    while (1)
    {
        int Mid, mid, A, B;
        if (L == R || l == r)
        {
            if (L == R && l == r)
                break;
            if (L == R)
            {
                mid = (l + r) / 2;
                A = query1(l, mid), B = query1(mid + 1, r);
                if (A < B)
                    r = mid;
                else
                    l = mid + 1;
                break;
            }
            mid = (L + R) / 2;
            A = query1(L, mid), B = query1(mid + 1, R);
            if (A < B)
                R = mid;
            else
                L = mid + 1;
            break;
        }
        Mid = (L + R) / 2, mid = (l + r) / 2;
        A = query1(L, Mid), B = query1(mid + 1, r);
        if (A > lst && B > lst)
            L = Mid + 1, r = mid;
        else if (A == lst && B > lst)
            R = Mid, r = mid;
        else if (A > lst && B == lst)
            L = Mid + 1, l = mid + 1;
        else if (A == lst && B == lst)
            R = Mid, l = mid + 1;
        else if (A < lst)
            l = Mid + 1, r = R, R = Mid, lst = A;
        else if (B < lst)
            L = l, R = mid, l = mid + 1, lst = B;
        // cout << L << " " << R << " " << l << " " << r << "\n";
    }
    if (query2(L, L) < 0)
        cout << "! " << L << endl;
    else
        cout << "! " << l << endl;
}
```
:::
