**先考虑没有 $p$ 的限制时怎么做**。贪心的考虑，**一个 $b<0$ 的人肯定越靠前越好，一个 $b\ge 0$ 的人肯定越靠后越好**。那么若 $\exists b_{i-1}\ge 0$ 且 $b_i<0$，**这两个人肯定会贴在一起，那就考虑把这两个人合并：$(a_{i-1},b_{i-1})$ 与 $(a_i,b_i)$ 合并为 $(a_{i-1}+a_i,b_{i-1}+b_i)$**。剩下的必定是左边一堆 $b<0$、右边一堆 $b\ge 0$，那直接贪即可。

接下来，考虑 $p$ 的限制：

+ $t_{p_i}<i$
+ $t_{p_i+1}\ge i$

除此以外还有本身的限制：

+ $0\le t_i< i$
+ $t_{i-1}<t_i$

这些限制等价于限制了每个 $t_i$ 必须在一个区间内，合并时判断是否有交、合并出来的值新区间取原区间的交，依旧直接贪即可。

时间复杂度应该是线性的。

### 代码
```cpp
#include <bits/stdc++.h>

using namespace std;
typedef long long ll;
const int MAXN = 1000002;

struct Node
{
    ll a,b; //a + bt
};

int n;
int p[MAXN];
int L[MAXN];
int R[MAXN];
Node node[MAXN];

struct Pos
{
    ll l,r;
    ll a,b;
    ll t;
    ll Val()
    {
        return a + b * t;
    }
};

Pos Merge(Pos s,Pos t)
{
    Pos res = {max(s.l,t.l),min(s.r,t.r),s.a + t.a,s.b + t.b};
    if(res.b >= 0) res.t = res.r;
    else res.t = res.l;
    return res;
}

ll sum,ans;
stack <Pos> sta;
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);

    cin >> n;
    for(int i = 1;i <= n;i++)
        cin >> node[i].a >> node[i].b;
    for(int i = 1;i <= n;i++) cin >> p[i];
    for(int i = 1;i <= n;i++) L[i] = 0,R[i] = i - 1;
    int maxp = -1;
    for(int i = 1;i <= n;i++)
    {
        maxp = max(maxp,p[i]);
        if(p[i] == -1) continue;
        R[p[i]] = min(R[p[i]],i - 1);
        if(p[i] != n) L[p[i] + 1] = max(L[p[i] + 1],i);
    }
    for(int i = 2;i <= n;i++) L[i] = max(L[i],L[i - 1]);
    for(int i = n;i >= 2;i--) R[i - 1] = min(R[i],R[i - 1]);

    // for(int i = 1;i <= n;i++) cout << "[" << L[i] << "," << R[i] << "]  "; cout << '\n';
    ans = -0x3f3f3f3f3f3f3f3fll;
    if(maxp == -1) ans = 0;
    for(int i = 1;i <= n;i++)
    {
        Pos P = {L[i],R[i],node[i].a,node[i].b};
        if(node[i].b >= 0) P.t = R[i];
        else P.t = L[i];
        if(sta.empty())
        {
            sta.push(P);
            sum += P.Val();
            if(i >= maxp)
                ans = max(ans,sum);
            continue;
        }

        while(!sta.empty())
        {
            Pos top = sta.top();
            if(top.b < 0 || P.b > 0)
                break;
            if(top.r >= P.l)
            {
                sta.pop();
                sum -= top.Val();
                P = Merge(top,P);
            }
            else break;
        }

        sta.push(P);
        sum += P.Val();
        if(i >= maxp)
            ans = max(ans,sum);
    }

    cout << ans << '\n';
    return 0;
}
```
