# 题目解析：


本题一开始，我们可以直接发现我们先贪心找出优惠券和原价相比**优惠券永远是最小的**，那么，我们直接排序，然后，取出 $k$ 个优惠券序列的最小值，加入答案。接着，再对原序列排序，同样在保证还有钱的情况下取出剩余的牛，代码，便完成了，吗？

```
#include <bits/stdc++.h>
using namespace std;
#define int long long
int n, k, m;
struct node
{
    int p, c;
    bool b = 0;
} cows[1000009], cow[1000009];
priority_queue<int, vector<int>, greater<int>> q;
bool cmp(node a, node b)
{
    return a.c < b.c;
}
bool cmp1(node a, node b)
{
    return a.p < b.p;
}
int ans = 0;
signed main()
{
    cin >> n >> k >> m;
    for (int i = 1; i <= n; i++)
    {
        cin >> cows[i].p >> cows[i].c;
        cow[i].p = cows[i].p;
        cow[i].c = cow[i].c;
    }
    sort(cows + 1, cows + n + 1, cmp);
    for (int i = 1; i <= k; i++)
    {
        if (m >= cows[i].c && cows[i].b == 0)
        {
            ans++;
            m -= cows[i].c;
            cows[i].b = 1;
        }
    }
    sort(cows + 1, cows + n + 1, cmp1);
    for (int i = 1; i <= n; i++)
    {
        if (m >= cows[i].p && cows[i].b == 0)
        {
            ans++;
            m -= cows[i].p;
            cows[i].b = 1;
        }
        if (m <= 0)
        {
            break;
        }
    }
    cout << ans;
    return 0;
}

```

很好，我们发现，我们可以过原来的数据，但是还不能通过全部，这时，我们就要来分析一下，是否还存在别的情况。

一开始，我们当然要用贪心消耗掉我们手上的优惠券，毕竟我们已经知道优惠券一定与原来相比划算，但是，如果我们遇上这样的数据：

![](https://cdn.luogu.com.cn/upload/image_hosting/2qihizqq.png)

那么，我们原来的代码**会直接选中第二头牛，但是第一头与第三头加起来才是最小的**，面对这种情况，我们就要在第一次贪心完成之后**进行反悔**，具体内容如下。

首先，在第一次贪心的同时，我们用一个**优先队列储存每一只选中的牛的价格差值**，怎么用看下面的解释。

其次，我们要用两个优先队列保存原来的价格与原来的优惠价格（用优先队列的原因是因为无论什么时候我们都要选取最小的原价优惠价格），之后，我们可以在 $k$ 个之后进行比较，当我们发现目前如果我们**扔掉原先选择的牛的最小差值（也就是第一个优先队列的队首），补齐它的差价，也就是反悔了，再加上目前这头牛的优惠价小于这头牛的原价，就说明我们有了比直接买下这头牛更好的选择**。这时，我们就像前面所说的一样，扔点原先选的，补齐差价，再将此时的这头刚被选的牛的差价放入差价队列，就是第一个优先队列。

如果没有这种情况，那么直接扫码付款，毕竟有钱为什么不花呢？

------------


## 注意四个点

一个是在第一次贪心的时候如果已经发现钱不够了，直接输出，毕竟**连优惠价格都买不下还谈什么原价**？

如果优惠券的张数为总共的牛数，直接输出，毕竟，优惠价一定小于原价。

再就是，在第二次遍历的过程中，如果钱不够，直接输出，避免越界。

一定要记得在删牛的时候加上记录是否被删的标签！！！

------------
# 代码如下：

```
#include <bits/stdc++.h>
using namespace std;
#define int long long
int ans = 0;
inline int read()
{
    register int x = 0, f = 1;
    char ch = getchar();
    while (ch < '0' || ch > '9')
    {
        if (ch == '-')
        {
            f = -1;
        }
        ch = getchar();
    }
    while (ch >= '0' && ch <= '9')
    {
        x = x * 10 + ch - '0';
        ch = getchar();
    }
    return x * f;
}
struct node
{
    int p, c;
} cows[1000009];
struct nx
{
    int first, second;
};
priority_queue<int, vector<int>, greater<int>> q;
priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> q1, q2;
int vis[1000009];
bool cmp1(node a, node b)
{
    return a.c < b.c;
}
// bool cmp2(node a, node b)
// {
//     return a.p < b.p;
// }
int n, k, m;
void zzx()
{
    sort(cows + 1, cows + 1 + n, cmp1); // 情况1：当用优惠券买牛时
    int dj = 0;
    for (int i = 1; i <= k; i++)
    {
        dj += cows[i].c;

        if (dj > m)
        {
            cout << i - 1 << endl;
            return; // 用优惠券的情况已经超过了农夫的余额（优惠的不彻底）
        }
        q.push(cows[i].p - cows[i].c); // 为之后在没优惠券的情况下，通过比较之后的优惠价格与现在的差额之和的大小买牛
    }
    if (k == n)
    {
        cout << n << endl;
        return; // 用有限的优惠券买下全部的牛
    }
    ans = k;
    // sort(cows + 1 + k, cows + n + 1, cmp2);
    // for (int i = k + 1; i <= n; i++)
    // {
    //     int dj = q.top();
    //     // cout << dj << endl;
    //     if (dj < cows[i].p - cows[i].c && !q.empty())
    //     {
    //         dj += dj;
    //         dj += cows[i].c;
    //         q.pop();
    //         q.push(cows[i].p - cows[i].c);
    //     }
    //     else
    //     {
    //         dj += cows[i].p;
    //     }
    //     if (dj > m)
    //     {
    //         return;
    //     }

    //     ans++;
    // }历史遗迹
    for (int i = k + 1; i <= n; i++) // 情况2：当用原价买牛时
    {
        q1.push(make_pair(cows[i].c, i));
        q2.push(make_pair(cows[i].p, i));
    }
    for (int i = k + 1; i <= n; i++)
    {
        while (vis[q1.top().second])
        {
            q1.pop();
        }
        while (vis[q2.top().second])
        {
            q2.pop();
        }
        int p1 = q1.top().second;
        int p2 = q2.top().second;
        int xianzai = q1.top().first;
        int chazhi = q.top();
        int xianzaiyuan = q2.top().first;
        if (xianzai + chazhi < xianzaiyuan)//差值+现在的优惠价格
        {
            dj += xianzai + chazhi;
            q.pop();
            q1.pop();
            q.push(cows[p1].p - cows[p1].c);
            vis[p1] = 1;
        }
        else // 有钱且现在付得起就买牛
        {
            dj += xianzaiyuan;
            q2.pop();
            vis[p2] = 1;
        }
        ans++;
        if (dj > m) // 没钱了
        {
            cout << ans - 1 << endl;
            return;
        }
    }
    cout << n << endl;
    return;
}
signed main()
{
    n = read();
    k = read();
    m = read();
    for (int i = 1; i <= n; i++)
    {
        cows[i].p = read();
        cows[i].c = read();
    }
    zzx();

    // cout << ans << endl;
    return 0;
}

```
