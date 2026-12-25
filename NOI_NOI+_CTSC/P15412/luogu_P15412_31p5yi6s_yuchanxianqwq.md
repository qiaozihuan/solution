## 问候

我愿称之为叶向单调树。

## 析

这个一操作有后缀最值在里面，考虑【想一下用什么】。

:::success[Hint 1]
【想一下用什么】即**单调栈**。
具体的，我们维护二个从尾至头的栈，一个单调不增，一个单调不减，就可以求出每个后缀的最值啦。容斥一下（考虑条件的反面）不就做完了吗。
:::

【想一下用什么】是可以单点端值更新的来着。

然后发现第二个操作来了过后这个做法就伪掉了，因为回滚时空间开销巨大。

:::success[Hint 2]
[P8306 【模板】字典树 / Trie。](https://www.luogu.com.cn/problem/P8306)

开宗明义。
:::

Hint 2 展示题目的本质，便是把字符串们建成一棵树，每一条根到关键结点的简单路径都代表一个字符串。并且可以共用一些字符串的前缀，使得空间开销更俭省。另外，对于前缀的查询，能通过树上统计，倍增，动态规划来便捷快速处理。

一样的。对于单调栈，我们也可以把它建成树（类比字典树）。将修改操作，转化为新增一个关键结点，康康它挂在哪里（这个数在单调栈的哪个位置）。这个是很好用上个版本更新的。直接蹦跳就可以获得较优的时间复杂度。我们发现修改操作要么小幅增加栈的长度，要么减少栈的长度，所以空间上也不会炸炸炸。

询问啷个搞？在单调栈上面通过倍增确定不合法区间的位置就可以了。具体的，等下说。

于是时间复杂度还是炸炸炸。

:::success[Hint 3]
你为什么不倍增弹栈呢？做完了。
:::

## 码

:::success[Code.]
```cpp
#include<bits/stdc++.h>
#define int long long
#define y1 qht_yjx
#define hash ZhaoAk
#define maxn 1000005
#define maxlg 21
#define endl "\n"
#define nullptr 0
#define mod 998244353ll
#define I ios::sync_with_stdio (nullptr);
#define AK cin.tie (nullptr);
#define CSP cout.tie (nullptr);


using namespace std;


int m ,o ,ans ,cnt ,b[maxn] ,p[maxn]; //p 是序列，b_i 是 第 i 个版本的末尾元素在 p 中的下标。


int a1[maxn] ,a2[maxn] ,a1_[maxn] ,a2_[maxn] ,nw1 ,nw2; //a1：不增栈的最近更大元素，a1_：用于跳相等的东西，意义类似，只不过严格。对偶的东西反之。


int mp[maxn] ,pre[maxn] ,p1[maxn] ,p2[maxn] ,dp1[maxn][maxlg] ,dp2[maxn][maxlg]; //mp_i 是 p 中下标为 i 的元素 在何时被加入，pre 为 p 的该版本数值和，p1 是不增栈的前缀和，dp1 为不增叶向单调树的倍增数组。


signed main()
{
	I AK CSP

    cin >> m >> o;
    for (int i = 1 ;i <= m ;i ++)
    {
        int op ,x;
        cin >> op >> x;
        x ^= ans * o;
        if (op == 1)
        {
            nw1 = nw2 = b[i - 1];
            pre[i] = pre[i - 1] + x;
            p[++ cnt] = x;
            
            for (int j = 20 ;~ j ;j --)
                if (dp1[nw1][j] && p[dp1[nw1][j]] < p[cnt])
                    nw1 = dp1[nw1][j];
            if (p[nw1] < p[cnt])
                nw1 = a1[nw1];
            for (int j = 20 ;~ j ;j --)
                if (dp2[nw2][j] && p[dp2[nw2][j]] > p[cnt])
                    nw2 = dp2[nw2][j];
            if (p[nw2] > p[cnt])
                nw2 = a2[nw2];

            dp1[cnt][0] = a1[cnt] = nw1;
            dp2[cnt][0] = a2[cnt] = nw2;
            p1[cnt] = p1[nw1] + p[cnt];
            p2[cnt] = p2[nw2] + p[cnt];
            mp[cnt] = i;
            b[i] = cnt;

            if (p[nw1] == p[cnt])
                a1_[cnt] = a1_[nw1];
            else
                a1_[cnt] = nw1;
            if (p[nw2] == p[cnt])
                a2_[cnt] = a2_[nw2];
            else
                a2_[cnt] = nw2;

            for (int j = 1 ;j <= 20 ;j ++)
                dp1[cnt][j] = dp1[dp1[cnt][j - 1]][j - 1];
            for (int j = 1 ;j <= 20 ;j ++)
                dp2[cnt][j] = dp2[dp2[cnt][j - 1]][j - 1];

            nw1 = a1_[cnt] ,nw2 = a2_[cnt];
            if (! (a1[cnt] && a2[cnt]))
                ans = 0;
            else //把重复的控制区域（该值为最值且端值的区间）跳过去
            {
                if (nw1 < nw2)
                {
                    for (int j = 20 ;~ j ;j --)
                        if (nw1 < dp2[nw2][j])
                            nw2 = dp2[nw2][j];
                    nw2 = a2[nw2];
                    ans = pre[mp[nw1]] - p1[nw1] - p2[nw2];
                    ans %= mod ,ans += mod ,ans %= mod;
                }
                else
                {
                    for (int j = 20 ;~ j ;j --)
                        if (nw2 < dp1[nw1][j])
                            nw1 = dp1[nw1][j];
                    nw1 = a1[nw1];
                    ans = pre[mp[nw2]] - p1[nw1] - p2[nw2];
                    ans %= mod ,ans += mod ,ans %= mod;
                }
            }
            cout << ans << endl;
        }
        else
            b[i] = b[x] ,pre[i] = pre[x];
    }
        
	return !!!!! ("ShZhao" && "SHzhao");
}
//Code by Lyyq.
//wage.
```

:::
