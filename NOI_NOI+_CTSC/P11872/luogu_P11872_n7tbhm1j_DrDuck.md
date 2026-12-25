**前置芝士：字典树**

我们使用 $01$ 字典树来解决这个问题。

在 $01$ 字典树的每一个节点，记录两个值：一个是以它为根的子树内存的数的个数，记为 $sz$，还有一个是以它为根的子树的权值和（存在这个子树里的数在子树代表数位上的异或和），记为 $val$。每次插入数的时候**从低位向高位插入，也就是说节点深度越深，所代表的二进制位越高**。这个是下面的 `add` 函数有效的前提。

首先是 `pushup` 函数，也就是把左右儿子的信息上传给根节点。对于根节点对应的那一位二进制位，由于是异或，因此只有当子树中那一位是 $1$ 的数的个数是奇数时那一位才有贡献。因此这里可以只记 $sz$ 的奇偶性。
```cpp
void pushup(int p)
{
    val[p] = sz[p] = 0;
    if (ch[p][0])
    {
        sz[p] ^= sz[ch[p][0]];
        val[p] ^= val[ch[p][0]] << 1;
    }
    if (ch[p][1])
    {
        sz[p] ^= sz[ch[p][1]];
        val[p] ^= (val[ch[p][1]] << 1) | sz[ch[p][1]];
    }
}
```
其次是 `insert` 函数，也就是把一个数插入字典树。一路递归至底，如果遇到字典树还没有建出来的节点就新建一个，然后回溯的时候一路 `pushup` 就好了。
```cpp
void insert(int &cur, int x, int dep)
{
    if (!cur)
    {
        cur = ++tot;
    }
    sz[cur] ^= 1;
    if (!dep)
    {
        return;
    }
    insert(ch[cur][x & 1], x >> 1, dep - 1);
    pushup(cur);
}
```
然后是 `erase` 函数，也就是删除字典树中的一个数。几乎是一模一样的，因为把一个数异或两遍相当于消除了这个数的影响，所以本质上就是插入，不过遇到字典树还没有建出来的节点不用新建。
```cpp
void erase(int cur, int x, int dep)
{
    if (!cur)
    {
        return;
    }
    sz[cur] ^= 1;
    if (!dep)
    {
        return;
    }
    erase(ch[cur][x & 1], x >> 1, dep - 1);
    pushup(cur);
}
```
最后是 `add` 函数，也就是全局加 $1$。对于一个数而言，加 $1$ 实际上是找出这个数为 $0$ 且最低的位，然后将这一位和比它还低的位一起取反。对于字典树而言就是不停递归下一位为 $1$ 的子树，并且交换路径上节点的左右子树。这样就做到了低位取反的效果。
```cpp
void add(int cur)
{
    if (!cur)
    {
        return;
    }
    add(ch[cur][1]);
    swap(ch[cur][0], ch[cur][1]);
    pushup(cur);
}
```
有了这四个函数，做这道题就手到擒来了。

时间复杂度 $O(n \log V + q \log V)$，其中 $V$ 为值域上界。
# CODE
```cpp
#include<bits/stdc++.h>
#define int long long
#define void inline void
using namespace std;
const int maxn = 1e+5 + 5, kMaxN = maxn * 64, N = 20;
int tot, n, q, rt, sum;
int val[kMaxN], ch[kMaxN][2], a[maxn];
bool sz[kMaxN];
void pushup(int p)
{
    val[p] = sz[p] = 0;
    if (ch[p][0])
    {
        sz[p] ^= sz[ch[p][0]];
        val[p] ^= val[ch[p][0]] << 1;
    }
    if (ch[p][1])
    {
        sz[p] ^= sz[ch[p][1]];
        val[p] ^= (val[ch[p][1]] << 1) | sz[ch[p][1]];
    }
}
void insert(int &cur, int x, int dep)
{
    if (!cur)
    {
        cur = ++tot;
    }
    sz[cur] ^= 1;
    if (!dep)
    {
        return;
    }
    insert(ch[cur][x & 1], x >> 1, dep - 1);
    pushup(cur);
}
void erase(int cur, int x, int dep)
{
    if (!cur)
    {
        return;
    }
    sz[cur] ^= 1;
    if (!dep)
    {
        return;
    }
    erase(ch[cur][x & 1], x >> 1, dep - 1);
    pushup(cur);
}
void add(int cur)
{
    if (!cur)
    {
        return;
    }
    add(ch[cur][1]);
    swap(ch[cur][0], ch[cur][1]);
    pushup(cur);
}
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n >> q;
    for (int i = 1; i <= n; i++)
    {
        int x;
        cin >> x;
        insert(rt, x, N);
        a[i] = x;
    }
    while (q--)
    {
        int op, x, p;
        cin >> op;
        if (op == 0)
        {
            cin >> x >> p;
            erase(rt, a[x] + sum, N);
            a[x] = p - sum;
            insert(rt, p, N);
        }
        else if (op == 1)
        {
            add(rt);
            sum++;
        }
        else
        {
            cout << val[rt] << '\n';
        }
    }
    return 0;
}
```
