[不一样的阅读体验](https://algobeat.online/solution/283)

~~成功成为全谷第 20 个通过本题的人。~~

这是一道 Trie + 哈希题。\
先想一个暴力：把所有 $s_i$ 插入一颗 Trie 中，插入时把遍历到的节点的点权增加 $1$，询问时暴力地把 $t_{a_i}$ 连接起来，之后在 Trie 中查询，遍历到的节点的点权之和就是答案。

这样的复杂度肯定是过不了的，瓶颈在于“在 Trie 中查询”这一个过程，考虑优化。

我们可以在所有询问前，把 Trie 上每一个节点对应字符串的哈希值存入一个容器（比如 `map` 中），询问时二分 $u$ 的一个前缀长度，使得这个前缀最长且在 Trie 上出现过。

那么这个前缀在 Trie 上对应的节点到根的权重之和就是答案。

注意使用双哈希，否则很难通过本题。

```cpp
#include <bits/stdc++.h>
#include <string>

using namespace std;

const int N = 2e5 + 10, b1 = 131, p1 = 1e9 + 7, b2 = 911, p2 = 1e9 + 9;

map<pair<int, int>, int> M;

struct Trie
{
    int nxt[N][26], cnt[N], now = 1;

    void clear() {...} // 清空 Trie
    void modify(string x, int val) {...} // 插入字符串 x，并把经过节点点权加上 val
    
    void dfs(int u, int HA, int HB, int dep)
    {
        M[{HA, HB}] = dep;
        for(int i = 0; i < 26; i++) if(nxt[u][i] != 0) 
        {
            int v = nxt[u][i];
            dfs(v, (1ll * HA * b1 + i + 'a') % p1, (1ll * HB * b2 + i + 'a') % p2, dep + cnt[v]);
        }
    }
};

struct Hasher
{
    int P, len;
    vector<int> H, Pow;

    void Run(int n, const string &s, int b, int p) {...} // 以 b 为基数、p 为模数，对长度为 n 的字符串 s 跑一遍哈希（1-based）。
    size_t size() {return len;}
    int substr(int l, int len){...} // 返回左端点为 l ，长度为 len 的区间的哈希值（1-based）。
};

string s, t[N];

int k, pos[N];
int query(Hasher *H, const int *Pow, int len, int mod)
{
    int siz = 0, res = 0;
    for(int i = 1; i <= k; i++)
    {
        int p = pos[i], lst = min((int)t[p].size(), len - siz);
        res = (1ll * res * Pow[lst] % mod + H[p].substr(1, lst)) % mod;
        siz += lst;
        if(siz == len)
        {
            break;
        }
    }
    assert(siz == len);
    return res;
}

Trie T;
Hasher A[N], B[N];
int PowA[N], PowB[N];

int main() 
{
    ios::sync_with_stdio(false); 
    cin.tie(nullptr);
    cout.tie(nullptr);
    
    PowA[0] = PowB[0] = 1;
    for(int i = 1; i < N; i++)
    {
        PowA[i] = 1ll * PowA[i-1] * b1 % p1;
        PowB[i] = 1ll * PowB[i-1] * b2 % p2;
    } 
    
    int n, m, q, Max;

    cin >> n;
    for(int i = 1; i <= n; i++)
    {
        cin >> s;
        Max = max(Max, (int)s.size());
        T.modify(s, 1);
    }
    cin >> m;
    for(int i = 1; i <= m; i++)
    {
        cin >> t[i];
        int len = t[i].size();
        A[i].Run(len, t[i], b1, p1);
        B[i].Run(len, t[i], b2, p2);
    }
    cin >> q;
    
    T.dfs(1, 0, 0, 0);

    while(q--)
    {
        cin >> k;
        
        int l = 1, r = 0, ans = 0;
        
        for(int i = 1; i <= k; i++)
        {
            cin >> pos[i];
            if(r <= Max)
            {
                r = r + t[pos[i]].size();
            }
        }
         
        while(l <= r)
        {
            int mid = (l + r) / 2;
            // printf("%d %d\n", query(A, PowA, mid, p1), query(B, PowB, mid, p2));
            if(M[{query(A, PowA, mid, p1), query(B, PowB, mid, p2)}] != 0)
            {
                ans = M[{query(A, PowA, mid, p1), query(B, PowB, mid, p2)}];
                l = mid + 1;
            }
            else
            {
                r = mid - 1;
            }
        }

        cout << ans << "\n";
    }

    return 0;
}
```
