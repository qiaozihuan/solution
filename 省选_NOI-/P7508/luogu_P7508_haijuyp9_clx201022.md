[隙间](https://www.luogu.com.cn/problem/P7508)

本题的关键在于只有一个点 $t$ 可以进博丽神社，一次最多只能进一个人。

下图是我花重金聘请某不愿透露姓名的知名记者拍下的现场画面，可以看到没有任何 AI 生成的痕迹。

![](https://cdn.luogu.com.cn/upload/image_hosting/5fd4t9kv.png)

$2,3,4,5,6$ 都有人往 $1$ 号点挤。如果要绕路的话 $6$ 号点一定会选择走 $7$ 号点，但此时 $1$ 号点必然已经有人了，所以它还是会和 $1$ 号点的人挤。

所以每个人必定都会走最短路。绕路的话最后必然也要挤，走最短路必然是不劣的。

本题简单权值线段树即可，但有多个 $t$ 的话这题就不能再用这个方法做了。

注意卡常。

:::success[[Accepted](https://www.luogu.com.cn/record/295351083)]

```cpp
// 快读快写
#include<bits/stdc++.h>
using namespace std;
using fastIO::io;
using fastIO::read;
using fastIO::write;
typedef long long ll;
typedef unsigned long long ull;
typedef long double ld;
typedef unsigned int ui;
#define cout io
#define cin io
#define endl '\n'
const int maxn = 1.05e6 + 1;
int n, m, q, t;
vector<int> nie[maxn + 1];
int dis[maxn + 1];
struct node
{
    int ls, rs;
    int mx, lz;
    node() : ls(0), rs(0), mx(0), lz(0) {}
};
node sgt[maxn << 1 | 1];
int tot = 0;
inline int getnode()
{
    sgt[++tot] = node();
    return tot;
}
int root;
inline void psup(int p)
{
    sgt[p].mx = max(sgt[sgt[p].ls].mx, sgt[sgt[p].rs].mx);
}
inline void upd(int p, int v)
{
    sgt[p].mx += v;
    sgt[p].lz += v;
}
inline void psdn(int p)
{
    if (!sgt[p].ls) sgt[p].ls = getnode();
    if (!sgt[p].rs) sgt[p].rs = getnode();
    if (!sgt[p].lz) return;
    upd(sgt[p].ls, sgt[p].lz);
    upd(sgt[p].rs, sgt[p].lz);
    sgt[p].lz = 0;
}
inline void mdf(int p, int l, int r, int ql, int qr, int v)
{
    if (ql > r || l > qr) return;
    if (ql <= l && r <= qr) return upd(p, v);
    int mid = (l + r) >> 1;
    psdn(p);
    mdf(sgt[p].ls, l, mid, ql, qr, v);
    mdf(sgt[p].rs, mid + 1, r, ql, qr, v);
    psup(p);
}
inline int ask(int p, int l, int r, int ql, int qr)
{
    if (ql > qr) return 0;
    if (ql > r || l > qr) return 0;
    if (ql <= l && r <= qr) return sgt[p].mx;
    int mid = (l + r) >> 1;
    psdn(p);
    int res = max(ask(sgt[p].ls, l, mid, ql, qr), ask(sgt[p].rs, mid + 1, r, ql, qr));
    return res;
}
inline void build(int p, int l, int r)
{
	if(l == r) {sgt[p].mx = l; return ;}
    int mid = (l + r) >> 1;
    psdn(p);
	build(sgt[p].ls, l, mid);
    build(sgt[p].rs, mid + 1, r);
	psup(p);
}
bool flag[maxn + 1];
int buc[maxn + 1];
set<int> s;
int mxdis;
int main()
{
    root = getnode();
    read(n, m, q, t);
    for (int i = 1; i <= m; i++)
    {
        int u, v;
        read(u, v);
        nie[v].push_back(u);
    }
    queue<int> qq;
    dis[t] = 1;
    qq.push(t);
    while (qq.size())
    {
        int v = qq.front();
        qq.pop();
        mxdis = max(mxdis, dis[v]);
        for (auto u : nie[v])
        {
            if (!dis[u])
            {
                dis[u] = dis[v] + 1;
                qq.push(u);
            }
        }
    }
    build(root, 1, mxdis);
    for (int i = 1; i <= q; i++)
    {
        int x;
        cin >> x;
        if (!flag[x])
        {
            flag[x] = 1;
            mdf(root, 1, mxdis, 1, dis[x], 1);
            if (!buc[dis[x]]++) s.insert(dis[x]);
        }
        else
        {
            flag[x] = 0;
            mdf(root, 1, mxdis, 1, dis[x], -1);
            if (!--buc[dis[x]]) s.erase(dis[x]);
        }
        write(max(ask(root, 1, mxdis, 1, *s.rbegin()) - 1, 0), '\n');
    }
    return 0;
}
```

:::

## 创作声明

本文遵循 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans) 协议。

坚持原汁原味手工 CCB 一百年，没有 AI 辅助。

转载例如下：

> ```py
> [原文](https://www.luogu.com.cn/article/haijuyp9)作者为 [clx201022](https://www.luogu.com.cn/user/552688)，转载人保证会遵循 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans) 协议：以适当的方式署名，不以盈利为目的进行转载，并以相同方式共享。
> ```
