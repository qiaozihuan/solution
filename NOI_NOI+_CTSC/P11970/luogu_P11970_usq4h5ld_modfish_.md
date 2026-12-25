本来懒得写了，看到答疑帖里说我的做法不是线性做法是卡过去的，这我当然不能忍。

## 思路
考虑每次删掉一个边角三角形（例如题目描述中的多边形，它的左上、左下、右下个有一个边角三角形），这样经过若干次删除后一定会只剩下一个三角形。

每走一步一定会跨过一个三角形，所以不妨通过这些三角形来更新答案。具体地，考虑如下的一个多边形：

![](https://cdn.luogu.com.cn/upload/image_hosting/sxh6prj8.png)

显然点 $B$、$C$、$D$ 构成边角三角形。那么考虑计算所有走过这个三角形的路径会对某些边答案贡献的权值。

对于边 $BC$，它可能有两种经过这个三角形的路径：一种是走向边 $CD$，另一种是走向边 $AB,DE,EF,FA$ 中的一条。于是边 $CD$ 会对以 $BC$ 为起点的路径贡献一个 $\tt L$，也就是对 $l_{2,3}$ 贡献一个 $1$；而对于边 $AB,DE,EF,FA$，它们会对以 $BC$ 为起点的路径贡献一个 $\tt R$，也就是对 $r_{2,1},r_{2,4},r_{2,5},r_{2,6}$ 各贡献一个 $1$。

记 $ansl_u=\sum_{u\ne v}vl_{u,v},ansr_u=\sum_{u\ne v}vr_{u,v}$，容易推出这个三角形对 $ansl_2$ 贡献了 $3$，对 $ansr_2$ 贡献了 $1+4+5+6=16$。

当然，这只是一种非常特殊的情况，也就是我们删掉的三角形是**原多边形**的一个边角。然而删除的过程中多边形会发生变化，例如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/zhp8to58.png)

图中的虚线代表已经被删去的边。注意到此时 $B$、$D$、$F$ 构成边角三角形，这个三角形并不是原多边形的一个边角了，它的边 $BD$ 和 $BF$，实际上代表着原多边形上的边 $BC$、$CD$ 和 $BA$、$AF$，也就是原多边形上的一个边的区间。

让我们具体描述一下如何更新答案：考虑从 $BD$ 边出发，有两种路径：走向 $BF$ 或走向 $DF$。对于走向 $DF$ 的情况，和上一种一样计算即可。而对于走向 $BF$，我们不仅要统计这一步对 $BC$ 和 $CD$ 答案的贡献，还要顺带算上走过 $BF$ 之后的路径对答案的贡献。

至于如何处理走过 $BF$ 之后的贡献，容易发现这相当于把多边形从 $BF$ 处割开，然后处理被割下的那一部分的一个子问题，所以在删去三角形的过程中进行维护即可。

易知每次更新答案时，都是对一个区间内的边整体更新，使用差分维护即可。

至于如何判断边角三角形，它实际上和度数为 $2$ 的点一一对应，只要维护点的度数即可。

时间复杂度 $O(n)$。

## 代码

```cpp
#include <bits/stdc++.h>
#define ll long long
#define dis(x, y) ((x < y) ? (sum[y - 1] - sum[x - 1]) : (sum[y - 1] + sum[n] - sum[x - 1]))

using namespace std;

const int maxn = 1e6 + 5;

namespace IO {
    constexpr int BUFSIZE = 1 << 20;
    char ibuf[BUFSIZE], *is = ibuf, *it = ibuf, obuf[BUFSIZE];
    int cnt = 0;
    void flush() {
        fwrite(obuf, 1, cnt, stdout);
        cnt = 0;
    }
    inline char get() {
        if (is == it) it = (is = ibuf) + fread(ibuf, 1, BUFSIZE, stdin);
        return is == it ? EOF : *is++;
    }
    inline void put(char c) {
        obuf[cnt++] = c;
        if (cnt == BUFSIZE) flush();
    }
    struct AutoFlush {
        ~AutoFlush() { flush(); }
    } flusher;
    int read() {
        int c = get(), x = 0;
        while (!isdigit(c)) c = get();
        do x = (x << 1) + (x << 3) + (c & 15);
        while (isdigit(c = get()));
        return x;
    }
    template<typename Tp>
    void write(Tp x, char c = '\0') {
        static int top, wr[50];
        do wr[++top] = x % 10; while (x /= 10);
        while (top) put(wr[top--] | 48);
        if (c) put(c);
    }
}
using IO::read;
using IO::write;

int n;
int q[maxn << 1], hd = 1, tl = 0;
int pre[maxn], nxt[maxn], deg[maxn];
ll ansl[maxn], ansr[maxn], vall[maxn], valr[maxn], sum[maxn];

int main(){
    n = read();
    for(int i = 1; i <= n - 3; ++ i){
        int u = read(), v = read();
        deg[u] ++, deg[v] ++;
    }
    for(int i = 1; i <= n; ++ i){
        deg[i] += 2;
        pre[i] = (i - 1) ? (i - 1) : n;
        nxt[i] = (i % n) + 1;
        sum[i] = sum[i - 1] + i;
        if(deg[i] == 2) q[++ tl] = i;
    }
    for(int t = n; t > 3; -- t){
        int x = q[hd ++];
        int a = pre[x], b = nxt[x];
        ll out = dis(b, a), ax = dis(a, x), xb = dis(x, b);
        ll dl = out + vall[a], dr = ax + valr[a];
        ansl[x] += dl, ansl[b] -= dl;
        ansr[x] += dr, ansr[b] -= dr;
        if(x > b){
            ansl[1] += dl;
            ansr[1] += dr;
        }
        dl = xb + vall[x], dr = out + valr[x];
        ansr[a] += dr, ansr[x] -= dr;
        ansl[a] += dl, ansl[x] -= dl;
        if(a > x){
            ansr[1] += dr;
            ansl[1] += dl;
        }
        vall[a] += ax + vall[x], valr[a] += xb + valr[x];
        pre[b] = a, nxt[a] = b;
        deg[a] --, deg[b] --;
        if(deg[a] == 2) q[++ tl] = a;
        if(deg[b] == 2) q[++ tl] = b;
    }
    int x = q[hd];
    for(int i = 1; i <= 3; ++ i, x = nxt[x]){
        int a = pre[x], b = nxt[x];
        ll ax = dis(a, x), ba = dis(b, a), dl = ba + vall[a] + vall[b], dr = ax + valr[a] + valr[b];
        ansl[x] += dl, ansl[b] -= dl;
        ansr[x] += dr, ansr[b] -= dr;
        if(x > b){
            ansl[1] += dl;
            ansr[1] += dr;
        }
    }
    for(int i = 1; i <= n; ++ i){
        ansl[i] += ansl[i - 1], ansr[i] += ansr[i - 1];
        write(ansl[i], ' '), write(ansr[i], '\n');
    }
    return 0;
}
```

## 辩解
场上交的代码确实是 $O(n\log n)$ 的，但那是因为我当时的 $O(n)$ 做法常数较大，还没 $O(n\log n)$ 跑得快，所以我就对着 $O(n\log n)$ 的代码卡常卡了很久。

之后我发现有一种更简单的、小常数的 $O(n)$ 的写法，当然核心思想是一样的。
