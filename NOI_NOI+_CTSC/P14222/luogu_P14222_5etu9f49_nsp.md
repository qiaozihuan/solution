一天晚上开了两道水紫。太爽了。

---

先特判无解情况，同时存在 $\ge 3$ 个 $t$ 相等的硬币一定无解，否则一定有解。

经典套路二分最小答案 $V$，对于两个机器人分别储存其可能出现的区间。$[l_1,r_1]$ 和 $[l_2,r_2]$。按照 $t$ 递增的顺序依次处理硬币。当更新到新的 $t$ 时要先更新 $[l_1,r_1]$ 和 $[l_2,r_2]$。具体的，设上一个硬币出现在时间 $s$，则 $l_1 \leftarrow l_1 - (t-s) \times V,l_2 \leftarrow l_2 - (t-s) \times V,r_1 \leftarrow r_1 + (t-s) \times V,r_2 \leftarrow r_2 + (t-s) \times V$。

设当前硬币在 $c$ 位置。有三类分讨。如果都不满足则当前 $V$ 不合法。

1. $c \in [l_1,r_1] \cap [l_2,r_2]$，此时不能确定用哪个机器人吃它，则可以钦定一个机器人吃它，另一个机器人处于原来两个机器人可以出现位置的叠加态。分别将 $l_2,r_2$ 赋值为 $\min(l_1,l_2),\max(r_1,r_2)$，并将 $l_1,r_1$ 赋值为 $c$。
2. $c \in [l_1,r_1]$ 且 $c \not \in [l_2,r_2]$，此时一定是第一个机器人吃这枚硬币，将 $l_1,r_1$ 赋值为 $c$ 即可。
3. $c \in [l_2,r_2]$ 且 $c \not \in [l_1,r_1]$。与上一种类似，不多加赘述。

如果能将所有硬币捡完即合法。代码出奇地好写。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ull unsigned long long
#define N 1000010
#define maxn 1000000000ll
#define INF 0x3f3f3f3f
#define lowbit(x) (x&-x)
#define pii pair<int,int>
#define cpx complex<double>
#define poly vector<ll>
ll l,r,mid;int T,n;
int t[N],c[N];

bool check(){
    ll l1 = 1,r1 = maxn,l2 = 1,r2 = maxn;
    for(int i = 1;i <= n;++i){ll tm = 1ll * (t[i]-t[i-1]) * mid;ll now = c[i];
        l1 = max(1ll,l1-tm),r1 = min(maxn,r1+tm),l2 = max(1ll,l2-tm),r2 = min(maxn,r2+tm);
        if(l1 <= now && now <= r1){
            if(l2 <= now && now <= r2)l2 = min(l1,l2),r2 = max(r1,r2);
            l1 = r1 = now;
        }else if(l2 <= now && now <= r2)l2 = r2 = now;
        else return 0;
    }
    return 1;
}

// 主函数
int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin >> T;
    while(T--){cin >> n;for(int i = 1;i <= n;++i)cin >> t[i] >> c[i];
        bool flag = 0;
        for(int i = 3;i <= n;++i)if(t[i] == t[i-2]){flag = 1;break;}if(flag){cout << "-1\n";continue;}
        l = 0,r = maxn;
        while(l < r){mid = l + (r-l>>1);
            if(check())r = mid;else l = mid + 1;
        }
        cout << l << '\n';
    }
    return 0;
}
```
