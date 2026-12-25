## [P5460 IP地址](https://www.luogu.com.cn/problem/P5460)

### 前言

训练赛放 $4 / 6$，被创飞了。赛后听 10circle 讲了半天，没听懂（

### 分析

#### 引理

1. 对于一次规则的修改，能对 IP 地址结果产生影响的必然是位于此规则的 $r$ 到 Trie 树上下一条规则的 $r$ 的 IP 地址。
2. 应当对规则建立 Trie 树，然后对于每一个 IP 地址，令其在规则树上搜索。
3. 对于一次规则的修改，必然会会对于该规则的 $r$ 到 Trie 树上下一条规则的 $r$ 的 IP 地址产生影响。

#### 对于引理的证明

引理 1：

考虑插入规则什么时候能产生贡献。当且仅当比当前的匹配串更优或者删除了当前的匹配串。

由于题目要求最优，所以如果该规则为另一个规则的前缀，那么该规则的变动对于后一个规则之后的 IP 地址是没有贡献的。

至于对于该规则前面的 IP，该规则并非其前缀，所以也不会产生贡献。

引理 2：

意会即可。考虑进行修改，定然是对于规则 Trie 匹配 IP 地址。

~~引理 2证毕。~~

引理 3：

同引理 1，思考产生贡献的必要条件，反应到 Trie 树上就是该规则的 $r$ 到 Trie 树上下一规则的 $r$。

考虑对于目前匹配规则长度小于该规则的 IP，必然会匹配当前串，故是定然会匹配的。

#### 实现

上述的操作再朴素的 Trie 上肯定是不能实现的。

加入一点线段树的下放思想，给 Trie 树打 $lazytag$， 这样就可以解决向下跳的复杂度问题。

至于答案，就是一次询问在 Trie 树按顺序插入时插入 $r$ 的答案减去插入 $l$ 时的答案。

```cpp
struct Node
{
    int op;
    string w;
};

struct nodee
{
    string ip;
    int w;
};

struct node
{
    int s[2];
    int ans, tag, vis;
};

/*...*/

void pushdown(int x)
{
    if (!t[x].s[0]) t[x].s[0] = ++stamp;
    if (!t[x].s[1]) t[x].s[1] = ++stamp;
    if (!t[t[x].s[0]].vis) t[t[x].s[0]].tag += t[x].tag, t[t[x].s[0]].ans += t[x].tag;
    if (!t[t[x].s[1]].vis) t[t[x].s[1]].tag += t[x].tag, t[t[x].s[1]].ans += t[x].tag;
    t[x].tag = 0;
}

void modify(string s, int op)
{
    int x = 0;
    for (auto i : s)
    {
        pushdown(x);
        x = t[x].s[i - '0'];
    }
    t[x].vis += op;
    t[x].tag++;
    t[x].ans++;
}

int query(string s)
{
    int x = 0;
    for (auto i : s)
    {
        pushdown(x);
        x = t[x].s[i - '0'];
    }
    return t[x].ans;
}

int main()
{
    cin >> n >> q;
    for (int i = 1; i <= n; i++)
    {
        string op;
        cin >> op >> add[i].w;
        if (op == "Add") add[i].op = 1;
        else add[i].op = -1;
    }
    for (int i = 1, l, r; i <= q; i++)
    {
        cin >> ip[i].ip >> l >> r;
        ip[i].w = i;
        L[l].push_back(i);
        R[r].push_back(i);
    }
    for (int i = 1; i <= n; i++)
    {
        modify(add[i].w, add[i].op);
        for (auto j : L[i]) ans[ip[j].w] -= query(ip[j].ip);
        for (auto j : R[i]) ans[ip[j].w] += query(ip[j].ip);
    }
    for (int i = 1; i <= q; i++) cout << ans[i] << "\n";
    return 0;
}
```
