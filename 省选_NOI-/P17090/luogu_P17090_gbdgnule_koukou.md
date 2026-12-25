怎么像一堆板子套一起。

注意区分下文的队列、序列和区间。

显然队首永远是最大值，也就是区间内所有前缀最大值都会被设为队首。

那么所有这些值的贡献就为 $1$。

如果这个值小于队首 $f$，设这个值为 $x$，如果 $x\le f$，则队列长度 $+1$。如果 $x>f$，则替换，队列长度不变。由此可见，无论是哪一种情况，队列末尾都会变为 $x$。

然后这个区间会被这些前缀最大值分成若干块，如果将这些块拼接成一段数组 $b$（不加入前缀最大值），则答案为：

$$
2+\sum_{i=2}^n [b_i\le b_{i-1}]
$$

考虑怎么对于每一个询问快速回答。

先把前缀最大值处理出来，用 $nxt_i$ 表示序列第 $i$ 个元素后面第一个比它大的元素，直接单调栈处理，这是简单的。

那么块就分出来了，设当前位置为 $p$（要求 $p$ 是一个前缀最大值的位置），则区间范围为 $[p+1,nxt_p-1]$。

先求每一个块内部的答案，处理一个前缀和数组 $pre$（上面那个公式），对于每一个块做差即可。

块之间的合并也是一个板子，$ed_{k,i}$ 表示 $i$ 往后 $2^k$ 个块的第一个数，$sum_{k,i}$ 表示这些块依次拼接后的答案，倍增合并即可。注意要加上两个块之间连接的那一对数的贡献。

查询直接倍增即可。

这里还有一个需要注意的，最后一个块需要单独处理，因为可能不完全包含在这个区间内。使用线段树求出第一个区间最大值出现的位置就是最后一个块的开头了（显然这是区间内最后一个前缀最大值）。

这里我可能做复杂了，不过没有关系它不难写。

然后就是一堆卡常，这里不详细展开。

:::success[代码]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 5e5 + 5;
int len, stk[N];
int n, q, pre[N];
int ed[20][N], sum[20][N];
int a[N], nxt[N], nxt2[N], nxt3[N];
inline int read()
{
	int x = 0;
    bool op = 0;
	char c = getchar_unlocked();
	while(!isdigit(c)) op |= (c == '-'), c = getchar_unlocked();
	while(isdigit(c)) x = (x << 1) + (x << 3) + (c ^ 48), c = getchar_unlocked();
	return op ? -x : x;
}
struct zkw
{
    int bst[N << 1];
    inline int better(int x, int y)
    {
        if(!x) return y;
        if(!y) return x;
        if(a[x] != a[y]) return a[x] > a[y] ? x : y;
        return x < y ? x : y;
    }
    void build()
    {
        for(int i = 1; i <= n; i++) bst[n + i - 1] = i;
        for(int i = n - 1; i; i--) bst[i] = better(bst[i << 1], bst[i << 1 | 1]);
        return;
    }
    int query(int l, int r)
    {
        int x = 0, y = 0;
        for(l += n - 1, r += n; l < r; l >>= 1, r >>= 1)
        {
            if(l & 1) x = better(x, bst[l++]);
            if(r & 1) y = better(bst[--r], y);
        }
        return better(x, y);
    }
}tr;
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
//  freopen(".in", "r", stdin);
//  freopen(".out", "w", stdout);
    n = read(), q = read();
    for(int i = 1; i <= n; i++) a[i] = read();
    for(int i = 2; i <= n; i++) pre[i] = pre[i - 1] + (a[i] <= a[i - 1]);
    for(int i = n; i; i--)
    {
        while(len && a[stk[len]] <= a[i]) --len;
        nxt[i] = len ? stk[len] : n + 1;
        stk[++len] = i;
    }
    for(int i = n; i; i--)
    {
        if(nxt[i] <= n && nxt[i] > i + 1) nxt2[i] = i;
        else if(nxt[i] <= n) nxt2[i] = nxt2[nxt[i]];
        else nxt2[i] = 0;
    }
    for(int i = 1; i <= n; i++)
    {
        if(nxt[i] <= n) nxt3[i] = nxt2[nxt[i]];
    }
    for(int i = 1; i <= n; i++)
    {
        if(nxt2[i] == i) ed[0][i] = i, sum[0][i] = pre[nxt[i] - 1] - pre[i + 1];
    }
    for(int k = 1; k < 20; k++)
    {
        for(int i = 1; i <= n; i++)
        {
            if(!ed[k - 1][i]) continue;
            int x = ed[k - 1][i], y = nxt3[x];
            if(!y || !ed[k - 1][y]) continue;
            ed[k][i] = ed[k - 1][y];
            sum[k][i] = sum[k - 1][i] + sum[k - 1][y] + (a[y + 1] <= a[nxt[x] - 1]);
        }
    }
    tr.build();
    while(q--)
    {
        int l = read(), r = read();
        int cnt = 0, fir = 0, lst = 0;
        int cur = tr.query(l, r), u = nxt2[l];
        if(u)
        {
            for(int k = 19; k >= 0; k--)
            {
                if(!ed[k][u]) continue;
                int v = ed[k][u];
                if(nxt[v] > r) continue;
                int bfir = u + 1, blst = nxt[v] - 1;
                if(!fir) fir = bfir;
                else if(a[bfir] <= a[lst]) cnt++;
                cnt += sum[k][u], lst = blst, u = nxt3[v];
                if(!u) break;
            }
        }
        if(cur < r)
        {
            int bfir = cur + 1, blst = r;
            if(!fir) fir = bfir; 
            else if(a[bfir] <= a[lst]) cnt++;
            cnt += pre[blst] - pre[bfir], lst = blst;
        }
        if(!fir) cout << "1\n";
        else cout << cnt + 2 << "\n";
    }
    return 0;
}
```
:::
