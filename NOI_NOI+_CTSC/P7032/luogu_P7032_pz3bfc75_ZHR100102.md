[Blog](https://www.cnblogs.com/zhr0102/p/19749909)

细节一车，调了一个下午。正赛要是出这种题我就原地爆炸了。

## Sol.1 暴力构造

自己乱捣鼓出的做法，细节一车，很难写。

考虑容斥原理求出两边一男一女的人数 $z$，可知 $z = x+y - n$。

我们尝试刻画这个“两边一男一女”的结构 $\texttt{0X1}, \texttt{1X0}$，容易发现 $\texttt{X}$ 无论是 $\texttt{0}$ 还是 $\texttt{1}$，必然形成一个长度至少为 $2$ 的连续段。

而对于一个长度至少为 $2$ 的连续段而言，对 $z$ 的贡献必然为 $2$（头和尾各贡献一次）。

因此必然有 $z = 2c$ 成立。其中 $c$ 为序列中长度至少为 $2$ 的连续段个数。为了方便构造，我们强制把长度大于 $2$ 的连续段，全部缩小为长度恰好为 $2$ 的连续段。之后如果需要延长的话直接在连续段中间插入相同字符即可。

于是问题被转化为：需要构造一个 $\texttt{01}$ 串，初始时由 $c$ 个长度恰好为 $2$ 的连续段构成，接下来可以进行下列操作：
- 在连续段中间插入一个相同字符，延长连续段。
- 在两个连续段之间，插入一段 $\texttt{01}$ 交替的字符串。

最后需要满足长度为 $n$，且 $\texttt{0X0}$ 的结构有 $x - z$ 个，$\texttt{1X1}$ 的结构有 $y - z$ 个。

发现一种便于构造的结构：左侧是若干个颜色不同的连续段（长度至少为 $2$）拼在一起，而右边是一整段 $\texttt{01}$ 交替的字符串。此时为了保证序列头尾的字符不同，需要对 $c$ 的奇偶性进行分类讨论：
- 若 $c$ 为偶数：
    - 那么左侧连续段部分必然头尾颜色不同，例如 $\texttt{001110011}$。此时右边的交替段长度必然要为偶数，才能使得整个序列头尾颜色不同。例如 $\texttt{001110011} + \texttt{0101}$。
    - 左侧连续段里，一个长度为 $x$ 的连续段能贡献 $x - 2$ 个 $\texttt{0X0}$ 或 $\texttt{1X1}$ 的结构。
    - 右侧交替段里，一个长度为 $2x$ 的交替段能贡献 $x$ 个 $\texttt{0X0}$ 和 $x$ 个 $\texttt{1X1}$ 结构。
    - 这启示我们，可以在左侧连续段里，通过将连续段延长，把 $x, y$ 里更大的那一个变小，直至 $x = y$。后面再利用交替段构造完剩下的即可。
- 若 $c$ 为奇数：
    - 左侧的连续段部分必然头尾颜色相同，例如 $\texttt{001110001100}$。此时右边的交替段长度必然要为奇数，才能使得整个序列头尾颜色不同。例如 $\texttt{001110001100} + \texttt{10101}$。
    - 左侧连续段的贡献是同理的。
    - 右侧交替段里，如果 $\texttt{0}$ 更多，一个长度为 $2x+1$ 的交替段能贡献 $x+1$ 个 $\texttt{1X1}$ 和 $x$ 个 $\texttt{0X0}$ 结构。而 $\texttt{1}$ 更多时同理。
    - 这启示我们，如果连续段里 $\texttt{0}$ 的连续段更多（此时右侧交替段里 $\texttt{1}$ 更多），可以在左侧连续段里，通过将连续段延长，把 $x, y$ 里更大的那一个变小，直至 $x = y + 1$。后面再利用交替段构造完剩下的即可。

可以证明，其余的构造方式一定能转化为这种构造（具体我不会证明，但是我并没有找到反例）。因此上述流程如果遇到无法满足的，即为无解。

最后判掉一些特殊情况，例如 $n = 2, x = 0, y = 0, z = 0$ 之类的 corner case 即可。时间复杂度 $O(n)$。为了不写更多特判，我在 $n \le 10$ 的时候直接暴力求解方案。

```cpp
#include <bits/stdc++.h>
#include <bits/extc++.h>
#define fi first
#define se second
#define eb(x) emplace_back(x)
#define pb(x) push_back(x)
#define lc(x) (tr[x].ls)
#define rc(x) (tr[x].rs)
using namespace std;
using namespace __gnu_pbds;
typedef long long ll;
typedef unsigned long long ull;
typedef unsigned int uint;
typedef long double ldb;
typedef __int128 i128;
using pi = pair<int, int>;
const int N = 1e5 + 10;
int n, x, y, z, a[N];
bool check()
{
    int cntx = 0, cnty = 0;
    if(n == 2)
    {
        if(a[1] == 0) cntx++;
        else cnty++;
        if(a[2] == 0) cntx++;
        else cnty++;     
        return (x == cntx && y == cnty);
    }
    for(int i = 2; i < n; i++)
    {
        if(a[i - 1] == 0 || a[i + 1] == 0) cntx++;
        if(a[i - 1] == 1 || a[i + 1] == 1) cnty++;
    }
    if(a[2] == 0 || a[n] == 0) cntx++;
    if(a[2] == 1 || a[n] == 1) cnty++;
    if(a[1] == 0 || a[n - 1] == 0) cntx++;
    if(a[1] == 1 || a[n - 1] == 1) cnty++;
    return (x == cntx && y == cnty);
}
void Construct3()
{
    for(int i = 1; i <= n; i++) a[i] = (i & 1);
    if(check())
    {
        for(int i = 1; i <= n; i++) cout << (a[i] ? 'G' : 'B');
        exit(0);
    }
    for(int i = 1; i <= n; i++) a[i] = ((i & 1) ^ 1);
    if(check())
    {
        for(int i = 1; i <= n; i++) cout << (a[i] ? 'G' : 'B');
        exit(0);
    }
    cout << "Impossible";
}
void Construct1()
{
    int cnt = 0;
    int ex_x = 0, ex_y = 0;
    if(x > y)
    {
        ex_x = x - y - 1;
        if((n - z - ex_x) & 1) ex_x++;
    }
    else if(y > x)
    {
        ex_y = y - x - 1;
        if((n - z - ex_y) & 1) ex_y++;        
    }
    a[++cnt] = 0; a[++cnt] = 0;
    while(ex_x--) a[++cnt] = 0;
    a[++cnt] = 1; a[++cnt] = 1;
    while(ex_y--) a[++cnt] = 1;
    z /= 2;
    z -= 2;
    while(1)
    {
        if(z == 0) break;
        z -= 2;
        a[++cnt] = 0; a[++cnt] = 0;
        a[++cnt] = 1; a[++cnt] = 1;
    }    
    for(int i = cnt + 1, j = 0; i <= n; i++, j ^= 1) a[i] = j;
    if(check())
    {
        for(int i = 1; i <= n; i++) cout << (a[i] ? 'G' : 'B');
        exit(0);
    }
    cout << "Impossible";
}
void Sub_Construct(int ax, int ay, int x, int y, int az)
{
    int cnt = 0;
    int ex_x = 0, ex_y = 0;
    if(x > y)
    {
        ex_x = x - y - 1;
        if((n - z - ex_x) % 2 == 0) return;
    }
    else if(y > x)
    {
        ex_y = y - x + 1;
        if((n - z - ex_y) % 2 == 0) return;
    }
    else
        ex_y++;
    az /= 2;
    if(az == 1)
    {
        if(ex_y) return;
        a[++cnt] = ax; a[++cnt] = ax;
        while(ex_x--) a[++cnt] = ax;
        az--;
    }
    else
    {
        a[++cnt] = ax; a[++cnt] = ax;
        while(ex_x--) a[++cnt] = ax;
        a[++cnt] = ay; a[++cnt] = ay;
        while(ex_y--) a[++cnt] = ay;
        az -= 2;
    }
    while(1)
    {
        if(az <= 1) break;
        az -= 2;
        a[++cnt] = ax; a[++cnt] = ax;
        a[++cnt] = ay; a[++cnt] = ay;
    }
    if(az >= 1) a[++cnt] = ax, a[++cnt] = ax;
    for(int i = cnt + 1, j = ay; i <= n; i++, j ^= 1) a[i] = j;
    if(check())
    {
        for(int i = 1; i <= n; i++) cout << (a[i] ? 'G' : 'B');
        exit(0);
    }    
}
void Construct2()
{
    Sub_Construct(0, 1, x, y, z);
    Sub_Construct(1, 0, y, x, z);
    cout << "Impossible";
}
void Brute()
{
    for(int i = 0; i < (1 << n); i++)
    {
        for(int j = 0; j < n; j++)
            a[j + 1] = ((i >> j) & 1);
        if(!check()) continue;
        for(int j = 1; j <= n; j++) cout << (a[j] ? 'G' : 'B');
        exit(0);
    }
    cout << "Impossible";
    exit(0);
}
int main()
{
    // freopen("P7032.in", "r", stdin);
    // freopen("P7032.out", "w", stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n >> x >> y;
    if(x + y < n)
    {
        cout << "Impossible";
        return 0;
    }
    if(x == 0)
    {
        for(int i = 1; i <= n; i++) a[i] = 1;
        if(!check()) cout << "Impossible";
        for(int i = 1; i <= n; i++) cout << (a[i] ? 'G' : 'B');
        return 0;
    }
    if(y == 0)
    {
        for(int i = 1; i <= n; i++) a[i] = 0;
        if(!check()) cout << "Impossible";
        for(int i = 1; i <= n; i++) cout << (a[i] ? 'G' : 'B');
        return 0;
    }
    if(n <= 10) Brute();
    z = x + y - n;
    if(z & 1)
    {
        cout << "Impossible";
        return 0;
    }
    if(z == 0) Construct3();
    else if((z / 2) % 2 == 0) Construct1();
    else Construct2();
    return 0;
}
```

## Sol.2 图论转化

其他题解的做法，大概是把 $\texttt{AXB}$ 的结构里，连边 $A\leftrightarrow B$，表示两者之间可以产生贡献。若 $n$ 为奇数，那么连边后形成了一个环；否则形成两个点集不交的环。最后对两个环分别构造即可。
