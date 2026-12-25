退役前写篇题解。

先考虑 $2 \log$ 咋做。

我们尝试去二分答案 $t$，然后两个条件分别考虑。

先考虑第一条限制 $\min \limits_{i \in S}(a_i+x) \le t$，感觉这个 $i \in S$ 很烦啊，咋办呢？

我们发现可以直接去掉，因为 $x \oplus y \le x + y$，所以只要考虑 $\min(a_i+x)$ 即可，言下之意就是前面那部分只要考虑最小的 $a_i$ 就行。

然后后面那部分其实不难处理。考虑在 trie 上面跑一个类似于 dp 的东西，trie 上的节点就表示当前子树的限制还没有处理完，其他都处理完了。

比如说先从根开始以一个类似 BFS 的顺序跑 dp，记录当前的 $x$ 和权值和，然后进行分讨：

- 如果当前答案位为 $1$，那么往其中一棵子树走时另外一棵子树所有的权值都要加上去，然后如果往 $0$ 走，那么 $x$ 这位就是 $1$，反之亦然。

- 如果当前答案位为 $0$，那么往其中一棵子树走时另外一棵子树就不用管了，然后如果往 $0$ 走，那么 $x$ 这位就是 $0$，反之亦然。

于是就轻松的得到了一个 $2 \log$ 的做法。

那么我们现在考虑消除 $\log$，感觉 BFS 的 $\log$ 大概率是省不掉的，尝试去省掉二分答案的那只 $\log$。

我们发现：可以在 BFS 的时候逐位确定答案。

具体来说，我们做到那一层那么答案就确定到哪一层，然后只保留有用的节点。

主要对于一个节点来说，比如说答案确定到了这一层，那么如果当前合法，且子树内全取 $1$ 合法（即加上最小值大于等于答案）那它就是合法的，因为答案后面几位都可以取 $0$，而取 $0$ 必然满足异或的限制。

然后模拟上面的分讨即可。

最后注意特判一下空节点。

时间复杂度 $O(nk)$。

```cpp
#include<bits/stdc++.h>
#define ll __int128
#define L(i, l, r) for (int i = (l); i <= (r); i++)
#define R(i, r, l) for (int i = (r); i >= (l); i--)
using namespace std;
inline ll read() 
{
    ll sum = 0, nega = 1; char ch = getchar(); 
    while(ch > '9' || ch < '0') {if(ch == '-') nega = -1; ch = getchar();}
    while(ch <= '9' && ch >= '0') sum = sum * 10 + ch - '0', ch = getchar();
    return sum * nega; 
}
inline void Write(ll X) 
{
    if(X > 9) Write(X / 10); 
    putchar(X % 10 + '0'); return ;
}
const int N = 1e5 + 9, M = (1e5 + 9) * 121; 
ll n, m, a[N], mn, b[N], k, ans, pown[123];
int ch[M][2], val[M], cnt;
struct node
{
    ll x, y, z; 
}dp[N], lst[N]; 
int ls; 
inline void ins(ll x, int v) 
{ 
    int tt = 0; 
    R(i, k - 1, 0)
    {
        int t = (x >> i) & 1; 
        if(!ch[tt][t]) ch[tt][t] = ++cnt;
        tt = ch[tt][t]; 
        val[tt] = min((int)m + 1, val[tt] + v); 
    }
    return ;
}
inline void init() 
{
    pown[0] = 1; 
    L(i, 1, 122) pown[i] = pown[i - 1] + pown[i - 1]; 
    return ; 
}
ll ss, res; 
inline void solve() 
{
    n = read(), m = read(), k = read();
    L(i, 0, cnt) val[i] = 0, ch[i][0] = 0, ch[i][1] = 0; 
    cnt = 0; ss = 0; ls = 0; ans = 0; res = 0; 
    L(i, 1, n) a[i] = read();
    L(i, 1, n) b[i] = read(), ins(a[i], b[i]), ss = min(ss + b[i], m + 1);
    mn = a[1]; 
    L(i, 1, n) mn = min(mn, a[i]); 
    if(ss <= m) 
    {
        Write(mn + pown[k] - 1); puts(""); return ;
    }
    ls = 1; lst[ls] = node{0, 0, 0}; 
    R(i, k - 1, 0) 
    {
        int cn = 0, u, v, ps; 
        L(j, 1, ls) 
            L(s, 0, 1)
            { 
                u = lst[j].x; v = ch[u][s]; ps = s ^ 1;  
                ll nm = lst[j].y + val[ch[u][ps]], nx = lst[j].z; 
                if(ps) nx += pown[i]; 
                if(nm > m) continue; 
                if(nx + pown[i] - 1 + mn < ans + pown[i]) continue; 
                if(!v) 
                {
                    res = max(res, min(ans + pown[i + 1] - 1, mn + nx + pown[i] - 1)); 
                } 
                dp[++cn] = node{v, nm, nx}; 
            }
        if(cn) ans += pown[i];
        else 
        {
            L(j, 1, ls) 
                L(s, 0, 1)
                { 
                    u = lst[j].x; v = ch[u][s]; 
                    ll nm = lst[j].y, nx = lst[j].z; 
                    if(s) nx += pown[i]; 
                    if(nm > m) continue; 
                    if(nx + pown[i] - 1 + mn < ans) continue; 
                    if(!v) 
                    {
                        res = max(res, min(ans + pown[i] - 1, mn + nx + pown[i] - 1)); 
                    } 
                    dp[++cn] = node{v, nm, nx}; 
            }
        }
        ls = cn; 
        L(j, 1, ls) lst[j] = dp[j];   
    }
    ans = max(ans, res); 
    Write(ans); 
    puts("");
    return ;
}
signed main() 
{
    init(); 
//    freopen("xor.in", "r", stdin);
//    freopen("xor.out", "w", stdout);
    int CC = read(), TT = read();
    L(i, 1, TT) solve(); 
}
```
