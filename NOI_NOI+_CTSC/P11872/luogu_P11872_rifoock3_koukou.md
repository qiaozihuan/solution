看到异或，显然跟二进制有关，无非就两种做法：线性基和 0-1 Trie。

线性基显然不是干这些东西的，考虑 0-1 Trie。

普通的 0-1 Trie 是从高位到低位插入，那是因为我们要计算从中选出一个数 $y$，求 $y\oplus x$ 的最值。但是这个题不需要，考虑从低位到高位插入。

考虑这个时候全局 $+1$ 会有什么影响，从最低位考虑，如果是 $0$ 会变成 $1$，$1$ 会变成 $0$，所以交换一下这两颗子树即可。

然后原来是 $1$ 的会产生进位，继续递归求解即可。

可以顺便维护一下子树的异或和，这个是容易的。

然后我们可以维护一下全局 $+1$ 的次数和 $v_i$ 的值，可以快速的知道改删除什么。然后这个删除并不需要真的去单独写个函数，因为我们只关心异或和，所以可以再插入一个相同的数。

因为这题代码是从双倍经验改的，所以有一些没必要的东西。

:::success[代码]{open}
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int DEP = 21;
const int N = 1e5 + 5;
const int M = 5e6 + 5;
int n, q, cnt, val[N];
struct Trie
{
    bool sz[M];
    int nxt[M][2];
    int tot, root, xorsum[M];
    void pushup(int rt, int dep)
    {
        xorsum[rt] = (xorsum[nxt[rt][0]] ^ xorsum[nxt[rt][1]]) | (sz[nxt[rt][1]] * (1 << dep));
        return;
    }
    void insert(int &rt, int dep, int v)
    {
        if(!rt) rt = ++tot;
        sz[rt] ^= 1;
        if(dep == DEP) return;
        insert(nxt[rt][(v >> dep) & 1], dep + 1, v);
        pushup(rt, dep);
        return;
    }
    void update(int rt, int dep)
    {
        if(!rt || dep == DEP) return;
        swap(nxt[rt][0], nxt[rt][1]);
        update(nxt[rt][0], dep + 1);
        pushup(rt, dep);
        return;
    }
}tr;
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0); 
//	freopen(".in", "r", stdin);
//	freopen(".out", "w", stdout);
    cin >> n >> q;
    for(int i = 1; i <= n; i++)
    {
        cin >> val[i];
        tr.insert(tr.root, 0, val[i]);
    }
    while(q--)
    {
        int op;
        cin >> op;
        if(op == 0) 
        {
            int x, p;
            cin >> x >> p;
            tr.insert(tr.root, 0, val[x] + cnt);
            val[x] = p - cnt;
            tr.insert(tr.root, 0, val[x] + cnt);
        }
        else if(op == 1) 
        {
            ++cnt;
            tr.update(tr.root, 0);
        }
        else cout << tr.xorsum[tr.root] << "\n";
    }
    return 0;
}
```
:::
