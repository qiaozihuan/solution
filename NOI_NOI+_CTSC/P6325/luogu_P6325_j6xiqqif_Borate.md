提供一种奇怪的做法。


------------


首先，做这道题的时候我在学莫队，然后就想到带修莫队的操作。

> 普通莫队是不能带修改的。

> 我们可以强行让它可以修改，就像 DP 一样，可以强行加上一维时间维，表示这次操作的时间。

（以上来自 OI-Wiki。）

那么，很容易就可以想到，把询问操作和加人操作分别存起来，对加进来的人打上时间戳，再按照题意，把人以能力系数 $B$ 为第一关键字，$A$ 为第二关键字降序排序（__注意这里是把人排序，而不是把操作排序__），就可以暴力查询了。

注意排序前和排序后人的标号变化。

放代码可能会没那么抽象？

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 2e5 + 5;
int n;
struct Stu 
{
    int a, b, num, t;
    inline bool operator < (const Stu& o) const
    {
        if(a > o.a && b > o.b)
            return 1;
        if(b == o.b)
            return a > o.a;
        return b > o.b;
    }
} p[N];
struct query {
    int num, tim;
} ask[N];
int pnt, ant, mp[N];

int main()
{
    ios::sync_with_stdio(0);
    cin>>n;
    for(int i = 1;i <= n;i ++)
    {
        char opt;
        int a, b;
        cin>>opt>>a;
        if(opt == 'D')
        {
            cin>>b;
            p[++ pnt].a = a;
            p[pnt].b = b;
            p[pnt].num = pnt;
            p[pnt].t = ant;
        }
        else
            ask[++ ant].num = a, ask[ant].tim = ant;
    }
    sort(p + 1,p + 1 + pnt);
    for(int i = 1;i <= pnt;i ++)
        mp[p[i].num] = i;
    for(int i = 1;i <= ant;i ++)
    {
        int now = mp[ask[i].num];
        for(int j = now - 1;j;j --)
        {
            if(p[now].a <= p[j].a && p[now].b <= p[j].b && ask[i].tim > p[j].t)
            {
                cout<<p[j].num<<endl;
                now = -1;
                break;
            }
        }
        if(now == mp[ask[i].num])
            cout<<"NE"<<endl;
    }
    return 0;
}
```

事实上我觉得这种做法可以很轻松地被卡到 $O(N{^2})$ 级别，但是还是能过这题，可能是题目年代久远数据有点弱吧 qnq。
