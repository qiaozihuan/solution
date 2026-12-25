超级好题啊。

首先显然我们想要当前这个回文串的右端点尽量小，而一个回文串以回文中心向外延展出去的都是回文串，所以长度显然只会是 $k$ 或 $k+1$。

一遍 Manacher 就可以判断任意字符串是否是回文串，以及回文串长度。

观察到答案上界为 $\frac{r-l+1}k$，提示我们可以根号分治。

- $k\le\sqrt n$

  考虑对于每个 $k$ 求出答案。
  
  显然这个过程是不断找到下一个满足条件的回文串并且跳过去，可以倍增处理。

  但是这样太慢了会被卡常，我们注意到预处理时间大与询问时间，考虑平衡复杂度。

  你做过弹飞绵羊就知道，可以将序列分块，维护每个点跳出这个块之后的位置和步数，这样时间复杂度就是 $O(n\sqrt n+q\sqrt n)$ 的。

- $k>\sqrt n$

  答案不超过 $\sqrt n$，可以暴力往后跳。

  问题变为如何快速找到下一个可以跳的字符串。

  考虑离线，按照 $k$ 升序排序，此时满足条件的回文半径单调不减，也就是说如果在小的 $k$ 不满足条件，之后一定不会满足条件，可以永久删除。

  类似白雪皑皑的套路，用并查集维护即可。

代码写了一托，这就是神秘缝合怪吗。

:::success[Code]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int S = 5e2;
const int B = 450;
const int N = 2e5 + 5;
string s;
char c[N << 1];
int nxt[N], to[N], cnt[N];
int n, q, tot, ans[N], p[N << 1];
struct Query
{
    int l, r, k, id;
}Q[N];
vector<int> qs[B + 1], bigq;
struct Center
{
    int pos, r;
    bool operator < (const Center& other) const
    {
        return r < other.r;
    }
};
vector<Center> oddc, evenc;
struct DSU
{
    int fa[N];
    void init(int n)
    {
        iota(fa + 1, fa + n + 2, 1);
        return;
    }
    int find(int x)
    {
        if(fa[x] == x) return x;
        return fa[x] = find(fa[x]);
    }
    void del(int x)
    {
        fa[x] = find(x + 1);
        return;
    }
}odd, even;
void Manacher()
{
    c[++tot] = '%', c[++tot] = '#';
    for(int i = 0; i < n; c[++tot] = s[i], c[++tot] = '#', i++);
    int maxr = 0, mid = 0;
    for(int i = 2; i <= tot; i++)
    {
        if(i <= maxr) p[i] = min(p[2 * mid - i], maxr - i + 1);
        else p[i] = 1;
        while(c[i - p[i]] == c[i + p[i]]) ++p[i];
        if(i + p[i] - 1 > maxr) maxr = i + p[i] - 1, mid = i;
    }
    return;
}
void solve1(int k, vector<int>& ids)
{
    for(int i = 1; i <= n + 2; nxt[i] = n + 2, i++);
    for(int i = 1, half; i <= n; i++)
    {
        half = p[2 * i + 1] / 2;
        if(k & 1)
        {
            if(half >= (k + 1) / 2)
            {
                int L = i - (k - 1) / 2, R = i + (k - 1) / 2;
                if(L >= 1 && R <= n) nxt[L] = min(nxt[L], R + 1);
            }
        }
        else
        {
            if(half >= (k + 2) / 2)
            {
                int L = i - k / 2, R = i + k / 2;
                if(L >= 1 && R <= n) nxt[L] = min(nxt[L], R + 1);
            }
        }
    }
    for(int i = 1, half; i < n; i++)
    {
        half = p[2 * i + 2] / 2;
        if(!(k & 1))
        {
            if(half >= k / 2)
            {
                int L = i - k / 2 + 1, R = i + k / 2;
                if(L >= 1 && R <= n) nxt[L] = min(nxt[L], R + 1);
            }
        }
        else
        {
            if(half >= (k + 1) / 2)
            {
                int L = i - (k + 1) / 2 + 1, R = i + (k + 1) / 2;
                if(L >= 1 && R <= n) nxt[L] = min(nxt[L], R + 1);
            }
        }
    }
    for(int i = n; i >= 1; i--) nxt[i] = min(nxt[i], nxt[i + 1]);
    to[n + 2] = n + 2, cnt[n + 2] = 0;
    for(int i = n + 1, R; i >= 1; i--)
    {
        R = min(n + 2, ((i - 1) / S + 1) * S);
        if(nxt[i] > R) to[i] = nxt[i], cnt[i] = (nxt[i] <= n + 1) ? 1 : 0;
        else to[i] = to[nxt[i]], cnt[i] = cnt[nxt[i]] + ((nxt[i] <= n + 1) ? 1 : 0);
    }
    for(auto id : ids)
    {
        int l = Q[id].l, r = Q[id].r, pos = l, res = 0;
        while(pos <= r)
        {
            if(to[pos] <= r + 1) res += cnt[pos], pos = to[pos];
            else 
            {
                if(nxt[pos] <= r + 1) res++, pos = nxt[pos];
                else break;
            }
        }
        ans[id] = res;
    }
    return;
}
void solve2()
{
    if(bigq.empty()) return;
    for(int i = 1, half; i <= n; i++)
    {
        half = p[2 * i + 1] / 2;
        if(half) oddc.push_back({i, half});
    }
    for(int i = 1, half; i < n; i++)
    {
        half = p[2 * i + 2] / 2;
        evenc.push_back({i, half});
    }
    sort(oddc.begin(), oddc.end());
    sort(evenc.begin(), evenc.end());
    sort(bigq.begin(), bigq.end(), [](int a, int b)
    {
        return Q[a].k < Q[b].k;
    });
    odd.init(n);
    even.init(n - 1);
    int po = 0, pe = 0;
    for(auto id : bigq)
    {
        int k = Q[id].k, oddn = k / 2 + 1, evenn = (k + 1) / 2;
        while(po < oddc.size() && oddc[po].r < oddn) odd.del(oddc[po].pos), ++po;
        while(pe < evenc.size() && evenc[pe].r < evenn) even.del(evenc[pe].pos), ++pe;
        int l = Q[id].l, r = Q[id].r, pos = l, cnt = 0;
        while(pos <= r)
        {
            int _r = n + 1;
            if(k & 1)
            {
                int st = pos + (k - 1) / 2;
                if(st <= n)
                {
                    int c1 = odd.find(st);
                    if(c1 <= n)
                    {
                        int r1 = c1 + (k - 1) / 2;
                        if(r1 <= r) _r = min(_r, r1);
                    }
                }
                if(st <= n - 1)
                {
                    int c2 = even.find(st);
                    if(c2 <= n - 1)
                    {
                        int r2 = c2 + (k + 1) / 2;
                        if(r2 <= r) _r = min(_r, r2);
                    }
                }
            }
            else
            {
                int st = pos + k / 2 - 1;
                if(st <= n - 1)
                {
                    int c1 = even.find(st);
                    if(c1 <= n - 1)
                    {
                        int r1 = c1 + k / 2;
                        if(r1 <= r) _r = min(_r, r1);
                    }
                }
                ++st;
                if(st <= n)
                {
                    int c2 = odd.find(st);
                    if(c2 <= n)
                    {
                        int r2 = c2 + k / 2;
                        if(r2 <= r) _r = min(_r, r2);
                    }
                }
            }
            if(_r > r) break;
            ++cnt, pos = _r + 1;
        }
        ans[id] = cnt;
    }
    return;
}
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    // freopen(".in", "r", stdin);
    // freopen(".out", "w", stdout);
    cin >> n >> q >> s;
    for(int i = 1; i <= q; i++)
    {
        cin >> Q[i].l >> Q[i].r >> Q[i].k;
        Q[i].id = i;
        if(Q[i].k <= B) qs[Q[i].k].push_back(i);
        else bigq.push_back(i);
    }
    Manacher();
    for(int i = 1; i <= B; i++)
    {
        if(!qs[i].empty()) solve1(i, qs[i]);
    }
    solve2();
    for(int i = 1; i <= q; i++) cout << ans[i] << "\n";
    return 0;
}
```
:::
