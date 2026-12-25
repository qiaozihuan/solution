作为蒟蒻的第一篇题解，如果有什么问题，请多海涵。

首先是题意，这道题的题意还是并不好想的，本人自我的想法是：从第 $i$ 个描述的字符串中第 $1$ 到 $j$ 范围的字符串和第  $k$  个描述的字符串中第  $1$  到  $l$  范围的字符串的公共后缀中符合它是所有描述的字符串中一个字符串的前缀。（~~其实完全不简洁啊~~其实就是找给定的两个串公共后缀使其是描述的字符串中任意一个的前缀。）

但其实转化为 AC 自动机就很好想了：将所有字符串构造为字典树，再求出每个字典树节点的 fail 数组，构造 fail 树。（这东西可能不太好懂，可以先去做一下失配树的例题，可能有一些帮助，其实思想都差不多。）

具体步骤就是构造字典树（黑线），求出节点的 fail 数组（红线），保留红线构造 fail 树。（如图，图丑，请骂轻点）

![字典树和 fail 指针](https://cdn.luogu.com.cn/upload/image_hosting/38ewasff.png)

然后构造 fail 树

![ fail 树](https://cdn.luogu.com.cn/upload/image_hosting/ro606fja.png)
我们可以看到，除了 root 节点，其他节点是它子孙的后缀，而两个节点的最近公共祖先就是它们的最大公共后缀。（这里很重要，请多多熟悉）接下来我们就可以求询问的两个字符串的最近公共祖先，说是会卡倍增，其实还是能过。

代码（码风很丑）：
```
//Just Sayori
#include <bits/stdc++.h>
using namespace std;
#define ll long long
const int mod = 1e9+7;
inline ll read()//快读，可以不用，此及后文的 inline 也可以不用。
{
    ll x = 0, f = 1;
    char ch = getchar();
    while (ch < '0' || ch > '9') {
        if (ch == '-') f = -1;
        ch = getchar();
    }
    while (ch >= '0' && ch <= '9') {
        x = x * 10 + ch - 48;
        ch = getchar();
    }
    return x * f;
}
int ch[1200005][26], fail[1200005], p, tot, st[1200005][25], de[1200005];//再开大就会爆的大小。
ll code[1200005];
vector<int> id[1200005];//不开成vector容易爆空间。

inline void insert(string s)//字典树模板。
{
    int len = s.size(), u = 0;
    id[p].resize(len + 1);//不用会卡死。
    for (int i = 0; i < len; i++)
    {
        int v = s[i] - 'a';
        if (!ch[u][v]) code[ch[u][v] = ++tot] = (code[u] * 26 + s[i] - 'a') % mod;//求出每个字符串的编码。
        id[p][i] = u = ch[u][v];//求出的 p 个字符串第 i 位是哪个节点。
    }
}

inline void get_fail()//求 fail 数组模板。
{
    queue<int> q;
    for (int i = 0; i < 26; i++)
        if (ch[0][i]) fail[ch[0][i]] = 0, de[ch[0][i]] = 1, q.push(ch[0][i]);
    while (!q.empty())
    {
        int u = q.front();
        q.pop();
        for (int i = 0; i < 26; i++)//for 循环内的内容很容易写错。
        {
            if (ch[u][i])
            {
                fail[ch[u][i]] = ch[fail[u]][i];
                q.push(ch[u][i]);
                st[ch[u][i]][0] = fail[ch[u][i]];
                de[ch[u][i]] = de[fail[ch[u][i]]] + 1;
            }
            else
                ch[u][i] = ch[fail[u]][i], de[ch[u][i]] = de[ch[fail[u]][i]];
        }
    }

}

inline ll get_lca(int a, int b)//求 LCA。
{
    if (a == b) return code[a];
    if (de[a] < de[b]) swap(a, b);
    if (de[a] != de[b])//加了个特判。
        for (int i = 24; i >= 0; i--)
            if (de[st[a][i]] >= de[b]) a = st[a][i];
    if (a == b) return code[a];
    for (int i = 24; i >= 0; i--)
    {
        if (st[a][i] == st[b][i]) continue;
        a = st[a][i];
        b = st[b][i];
    }
    return code[st[a][0]];//注意返回值。
}

int main()
{
    string s;
    int n = read(), m;
    for (int i = 1; i <= n; i++)
        cin >> s, p = i, insert(s);
    m = read();
    get_fail();
    for (int i = 1; i <= 24; i++)
        for (int j = 1; j <= tot; j++)
            st[j][i] = st[st[j][i - 1]][i - 1];//倍增的预备操作。
    for (int i = 1; i <= m; i++)
    {
        int num1 = read(), r1 = read(), num2 = read(), r2 = read();
        printf("%lld\n", get_lca(id[num1][r1 - 1], id[num2][r2 - 1]));//记得减一，因为题目是从一开始的。
    }
    return 0;
}
```
### 感谢您的观看！
