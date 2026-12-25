AC 自动机板子。

显然是一个多模式匹配问题，题目给的字符集又很少，直接放 ACAM 上匹配即可。因为这个字符串又很特殊，前面是字母后面是数字，所以直接拼接是对的，不需要加特殊分隔符。

:::info[快速理解 AC 自动机的思想]
主要是讲失配指针的思想以及求法，想要熟练掌握还是需要大量的练习。

考虑暴力匹配是如何匹配的：把所有字符串丢到一个 Trie 种，暴力在树上走。

观察到如果每次匹配失败都要回到根，非常慢，因为我前面这一段是匹配成功的，这个信息没有利用。

考虑对每一个点求出一个指针 $\operatorname{fail}$，表示这个点匹配失败可以直接跳到哪里去。

首先我要跳的位置肯定 $v$ 肯定要满足从根节点到 $v$ 的路径已经被匹配完了，而现在这个点被匹配完了的部分为根节点到 $u$ 的路径，我只能接在当前匹配部分的后缀，所以又 $\operatorname{fail}$ 的定义：从根节点到 $u$ 所表示的字符串的一个最长的后缀，满足这个后缀在 Trie 中是一个存在的前缀，这个前缀的结尾位置。

这东西怎么求呢？显然 $\operatorname{fail}$ 一定比当前节点浅，所以考虑从根开始 bfs。

忽略掉当前节点和 $\operatorname{fail}$ 指针的最后一个字母，必然也满足 $\operatorname{fail}$ 的定义，所以直接继承父亲的答案即可。也就是父亲的 $\operatorname{fail}$ 所指向的节点对应的儿子节点。

于是在 Trie 上匹配失败的时候可以直接跳 $\operatorname{fail}$。顺便统计一下每个节点被覆盖了多少次，最后需要按照 bfs 序逆序把贡献传给 $\operatorname{fail}$。

时间复杂度是字符串长度总和。
:::

:::success[Code]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int S = 23;
const int N = 2e3 + 5;
const int K = 1e6 + 5;
int n, m;
string name[N];
struct ACAutomaton
{
    int num, ord[K];
    int tot, nxt[K][S];
    int vis[K], cnt[K], pos[N], fail[K];
    void init()
    {
        tot = 0;
        vis[0] = cnt[0] = fail[0] = 0;
        memset(nxt[0], 0, sizeof(nxt[0]));
        return;
    }
    int to(char c)
    {
        if(c == 'K') return 0;
        if(c == 'Q') return 1;
        if(c == 'B') return 2;
        if(c == 'N') return 3;
        if(c == 'R') return 4;
        if(c == 'P') return 5;
        if(c == 'x') return 6;
        if('a' <= c && c <= 'h') return c - 'a' + 7;
        return c - '0' + 14;
    }
    void insert(const string& s, int id)
    {
        int rt = 0;
        for(char ch : s)
        {
            int c = to(ch);
            if(!nxt[rt][c])
            {
                nxt[rt][c] = ++tot;
                cnt[tot] = vis[tot] = fail[tot] = 0;
                memset(nxt[tot], 0, sizeof(nxt[tot]));
            }
            rt = nxt[rt][c];
        }
        ++cnt[rt], pos[id] = rt;
        return;
    }
    void build()
    {
        queue<int> q;
        for(int c = 0; c < S; c++)
        {
            if(nxt[0][c])
            {
                q.push(nxt[0][c]);
                fail[nxt[0][c]] = 0;
            }
        }
        while(!q.empty())
        {
            int u = q.front();
            q.pop();
            ord[++num] = u;
            for(int c = 0, v; c < S; c++)
            {
                v = nxt[u][c];
                if(v)
                {
                    q.push(v);
                    fail[v] = nxt[fail[u]][c];
                }
                else nxt[u][c] = nxt[fail[u]][c];
            }
        }
        return;
    }
    void query(const string& t)
    {
        for(int i = 0; i <= tot; vis[i] = 0, i++);
        int rt = 0;
        for(char ch : t) rt = nxt[rt][to(ch)], ++vis[rt];
        for(int i = num; i >= 1; vis[fail[ord[i]]] += vis[ord[i]], i--);
        for(int i = 1; i <= n; i++)
        {
            if(vis[pos[i]]) cout << name[i] << "\n";
        }
        return;
    }
}acam;
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    // freopen(".in", "r", stdin);
    // freopen(".out", "w", stdout);
	cin >> n >> m;
    for(int i = 1, k; i <= n; i++)
    {
        cin >> k;
        getline(cin, name[i]);
        getline(cin, name[i]);
        string s = "";
        while(k--)
        {
            string x;
            cin >> x;
            s += x;
        }
        acam.insert(s, i);
    }
    acam.build();
    string s = "";
    while(m--)
    {
        string x;
        cin >> x;
        s += x;
    }
    acam.query(s);
    return 0;
}
```
:::
