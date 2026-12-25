~~因为学 whk 的原因导致~~没有参赛，赛后补题的时候整出了个 $\mathcal{O}(m \log m + m \alpha(m))$ 的炒鸡复杂的并查集暴力做法，然后看了官解发现被薄纱了，一怒之下怒了一下，于是写篇题解记录一下。

首先如果存在奇数度的点显然直接无解。

接下来考虑把无向边定向并配对。对于点 $u$，把相连的边按对端点编号（即颜色）排个序。为了不出现同色折返，显然只要同色边不超过 $\frac{d}{2}$ 即可。构造是简单的：直接让排好序后的第 $i$ 条边和第 $i + \frac{d}{2}$ 条边配对即可

做完上面的局部配对，相当于我们给每条边强制指定了唯一的出入方向。容易发现原图现在变成了一个所有点出入度均为 $1$ 的图，也就是碎成了若干个互不相交的环。

到这里为止我这个做法和官解都是一样的，就不多说了，详细的请出门右转去看[官解](/article/2n1b4hdg)。接下来不一样的就在于如何把这堆碎掉的环拼成一个大欧拉回路上。

官解给了个非常优雅的 $\mathcal{O}(n+m)$ 线性做法，本质是跑 Hierholzer 算法时，遇到其他子环就走一圈，然后 $\mathcal{O}(1)$ 判断一下正反向，直接把子环塞进主路径里。

然而我太菜了根本想不到这么 nb 的做法，考虑到图既然是碎的，于是我的直觉就是用并查集把它们暴力拼起来。

具体地，把每条边看作集合元素。初始把所有局部配好对的边在并查集里 `unite` 一下。然后外面套一个巨大的 `while` 循环，去遍历原图所有的点。

假设当前在点 $v$，拿出来两对已经配好的边 $(e_1, e_2)$ 和 $(e_3, e_4)$。查一下并查集，如果 `find(e1) != find(e3)`，说明这两对边此时属于两个不同的环。既然不在一个环里，那就暴力拆散重组。重组方案只有两种：
- $(e_1, e_3)$ 配对，$(e_2, e_4)$ 配对；
- $(e_1, e_4)$ 配对，$(e_2, e_3)$ 配对。

因为原先的匹配是合法的（满足 $e_1 \neq e_2$ 且 $e_3 \neq e_4$ 的颜色），容易发现，这两种交叉重组的方案中，必然至少有一种满足重组后依然不会发生同色冲突。

找到这个合法方案后，直接更新这四条边的 `nxt` 指针，然后 `unite(e1, e3)`，并标记全局发生过修改。一直死循环这么干，直到遍历所有点都找不到属于不同集合的边对为止。最后随便找个起点顺着 `nxt` 跑一遍把路径拉出来就行了。

此做法因为有排序，再加上并查集的开销，复杂度带 $\log$ 和 $\alpha(m)$，常数极大，且代码特长，细节还贼多，~~我才不会告诉你我调了好几天才调出来的 /ll~~，可能唯一的优点就是比较好想吧（？

后记：虽然理论复杂度更劣但是实际上跑的还挺快，~~还拿下了目前最优解~~。

### Code

代码太长了，因此懒得写注释，摆了。有空再补吧。

（其实代码长主要是因为到处都是大括号且还换行的勾石码风（？

```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;

const int maxn = 1000005;

int eu[maxn], ev[maxn];
int nxt[maxn][2];
int deg[maxn];
int vis[maxn];
int off[maxn], cur[maxn];
int edg[maxn * 2];

struct pr
{
    int e1, e2;
};

pr ps[maxn];
int poff[maxn];
int pdeg[maxn];
int pa[maxn];
int ans[maxn];
int plen;

void init(int n)
{
    for (int i = 0; i <= n; ++i)
    {
        pa[i] = i;
    }
}

int find(int x)
{
    return pa[x] == x ? x : pa[x] = find(pa[x]);
}

void unite(int x, int y)
{
    x = find(x);
    y = find(y);
    if (x != y)
    {
        pa[x] = y;
    }
}

void setn(int e, int v, int te)
{
    if (eu[e] == v)
    {
        nxt[e][0] = te;
    }
    else
    {
        nxt[e][1] = te;
    }
}

int getn(int e, int v)
{
    if (eu[e] == v)
    {
        return nxt[e][0];
    }
    return nxt[e][1];
}

bool mrg(int v, pr &p1, pr &p2)
{
    int e1 = p1.e1;
    int e2 = p1.e2;
    int e3 = p2.e1;
    int e4 = p2.e2;
    int c1 = (eu[e1] == v ? ev[e1] : eu[e1]);
    int c2 = (eu[e2] == v ? ev[e2] : eu[e2]);
    int c3 = (eu[e3] == v ? ev[e3] : eu[e3]);
    int c4 = (eu[e4] == v ? ev[e4] : eu[e4]);
    if (c1 != c3 && c2 != c4)
    {
        setn(e1, v, e3);
        setn(e3, v, e1);
        setn(e2, v, e4);
        setn(e4, v, e2);
        unite(e1, e3);
        unite(e2, e4);
        p1 = {e1, e3};
        p2 = {e2, e4};
        return 1;
    }
    if (c1 != c4 && c2 != c3)
    {
        setn(e1, v, e4);
        setn(e4, v, e1);
        setn(e2, v, e3);
        setn(e3, v, e2);
        unite(e1, e4);
        unite(e2, e3);
        p1 = {e1, e4};
        p2 = {e2, e3};
        return 1;
    }
    return 0;
}

void solve()
{
    int n, m;
    cin >> n >> m;
    for (int i = 1; i <= n; ++i)
    {
        deg[i] = 0;
    }
    for (int i = 1; i <= m; ++i)
    {
        cin >> eu[i] >> ev[i];
        deg[eu[i]]++;
        deg[ev[i]]++;
        vis[i] = 0;
    }
    for (int i = 1; i <= n; ++i)
    {
        if (deg[i] % 2 != 0)
        {
            cout << -1 << '\n';
            return;
        }
    }
    off[1] = 0;
    for (int i = 2; i <= n; ++i)
    {
        off[i] = off[i - 1] + deg[i - 1];
    }
    for (int i = 1; i <= n; ++i)
    {
        cur[i] = off[i];
    }
    for (int i = 1; i <= m; ++i)
    {
        edg[cur[eu[i]]++] = i;
        edg[cur[ev[i]]++] = i;
    }
    poff[1] = 0;
    for (int i = 1; i <= n; ++i)
    {
        pdeg[i] = deg[i] / 2;
        if (i < n)
        {
            poff[i + 1] = poff[i] + pdeg[i];
        }
    }
    for (int i = 1; i <= n; ++i)
    {
        if (deg[i] == 0)
        {
            continue;
        }
        int st = off[i];
        int en = st + deg[i];
        auto getc = [&](int e)
        {
            return eu[e] == i ? ev[e] : eu[e];
        };
        sort(edg + st, edg + en, [&](int a, int b)
        {
            return getc(a) < getc(b);
        });
        int d = pdeg[i];
        int mxc = 0;
        int curc = 0;
        int lstc = -1;
        for (int j = st; j < en; ++j)
        {
            int c = getc(edg[j]);
            if (c == lstc)
            {
                curc++;
            }
            else
            {
                curc = 1;
                lstc = c;
            }
            if (curc > mxc)
            {
                mxc = curc;
            }
        }
        if (mxc > d)
        {
            cout << -1 << '\n';
            return;
        }
        for (int j = 0; j < d; ++j)
        {
            int e1 = edg[st + j];
            int e2 = edg[st + j + d];
            ps[poff[i] + j] = {e1, e2};
            setn(e1, i, e2);
            setn(e2, i, e1);
        }
    }
    init(m);
    for (int i = 1; i <= n; ++i)
    {
        for (int j = 0; j < pdeg[i]; ++j)
        {
            unite(ps[poff[i] + j].e1, ps[poff[i] + j].e2);
        }
    }
    bool gchg = 1;
    while (gchg)
    {
        gchg = 0;
        for (int v = 1; v <= n; ++v)
        {
            int d = pdeg[v];
            if (d <= 1)
            {
                continue;
            }
            bool lchg = 1;
            while (lchg)
            {
                lchg = 0;
                int r0 = find(ps[poff[v]].e1);
                int didx = -1;
                for (int i = 1; i < d; ++i)
                {
                    if (find(ps[poff[v] + i].e1) != r0)
                    {
                        didx = i;
                        break;
                    }
                }
                if (didx == -1)
                {
                    break;
                }
                bool mgd = 0;
                for (int j = 0; j < didx; ++j)
                {
                    if (find(ps[poff[v] + j].e1) != find(ps[poff[v] + didx].e1))
                    {
                        if (mrg(v, ps[poff[v] + j], ps[poff[v] + didx]))
                        {
                            mgd = 1;
                            lchg = 1;
                            gchg = 1;
                            break;
                        }
                    }
                }
                if (!mgd)
                {
                    for (int j = didx + 1; j < d; ++j)
                    {
                        if (find(ps[poff[v] + j].e1) != find(ps[poff[v] + didx].e1))
                        {
                            if (mrg(v, ps[poff[v] + didx], ps[poff[v] + j]))
                            {
                                mgd = 1;
                                lchg = 1;
                                gchg = 1;
                                break;
                            }
                        }
                    }
                }
            }
        }
    }
    plen = 0;
    int ce = 1;
    int cv = ev[1];
    ans[plen++] = cv;
    for (int step = 0; step < m; ++step)
    {
        if (vis[ce])
        {
            cout << -1 << '\n';
            return;
        }
        vis[ce] = 1;
        int nv = (eu[ce] == cv ? ev[ce] : eu[ce]);
        ans[plen++] = nv;
        int ne = getn(ce, nv);
        ce = ne;
        cv = nv;
    }
    for (int i = 0; i <= m; ++i)
    {
        cout << ans[i] << ' ';
    }
    cout << '\n';
}

int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);
    int c, t;
    cin >> c >> t;
    while (t--)
    {
        solve();
    }
    return 0;
}
```
