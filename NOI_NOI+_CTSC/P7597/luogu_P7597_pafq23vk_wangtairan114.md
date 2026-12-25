[题目传送门](https://www.luogu.com.cn/problem/P7597)

### 致谢
感谢 @[sunzihang](https://www.luogu.com.cn/user/290784) 教我证明。
### 思路
首先，很显然的一个想法是花 $O(n)$ 的时间确定所有节点的深度，然后逐层确定树的结构。

我们使用操作 $2$ 来确定。我们已经知道当前节点的所有儿子。假设我们有一个重儿子，那么我们可以通过询问所有轻儿子内树的结构，并用当前节点子树减去所有轻儿子的子树来推出重儿子的子树。考虑在子树内随机一个节点，那么我们认为这个点所在的子树即为重子树。可以证明，这样做期望是 $O(n\log n)$ 的。

~~OIer 不需要证明。~~

考虑证明这件事。实际上，答案的期望形如 $\sum_u \sum_{v\in son u} \frac{sz_v(sz_u-1-sz_v)}{sz_u-1}$。

将这棵树三度化，那么它儿子的答案只会变大，因为子树大小变大。因此，我们的树可以转化为二叉树形式。

设 $f(n)$ 表示子树大小为 $n$ 时的答案和，则 $f(n+1)=f(x)+f(n-x)+\frac{2x(n-x)}{n}$，$x$ 表示其中一棵子树的大小。

考虑用数学归纳法证明。设 $f(x)=x\ln x$，那么 $f(n+1)=x\ln x + (n-x) \ln (n-x) +\frac{2x(n-x)}{n}$。其中，$x\in (0,n)$。

发现 $f(n+1)$ 是一个关于 $x$ 的函数，记 $g(x)=f(n+1)$。对 $g(x)$ 求导，得 $g'(x)=\ln x+1 -\ln(n-x) -1 +2-\frac{4x}{n}=\ln x-\ln (n-x)+2-\frac{4x}{n}$，有零点 $\frac{n}{2}$。

试图证明当 $x=\frac{n}{2}$ 时，函数有最小值。对 $g'(x)$ 求导，得 $g''(x)=\frac{1}{x}+\frac{1}{n-x}-\frac{4}{n}=\frac{n}{x(n-x)}-\frac{4}{n}$。我们发现，在定义域内，当 $x=\frac{n}{2}$ 时 $g''(x)$ 有最小值 $0$，因此 $g''(x)$ 恒非负。

于是，我们知道 $g'(x)$ 在 $(0,\frac{n}{2})$ 为负，在 $(\frac{n}{2},n)$ 为正。换而言之，$g(x)$ 在 $(0,\frac{n}{2}]$ 单调递减，在 $[\frac{n}{2},n)$ 单调递增。于是，我们可以很方便计算 $g(x)$ 的范围。

在 $x=\frac{n}{2}$ 时求出 $g(x)$ 的最小值 $n\ln \frac{n}{2}+\frac{n}{2}$。

同时，有 $\lim_{x\to 0} g(x)=n\ln n$。

因此，我们证明了 $f(n+1)$ 是 $O(n\log n)$ 级别的，可以通过此题。
### 代码
```
#include <bits/stdc++.h>
using namespace std;
#define INF 0x3f3f3f3f3f3f3f3fll
#define IINF 0x3f3f3f3f
#define DINF 100000
#define ll long long
#define sc scanf
#define pr printf
#define v1 first
#define v2 second
#define lowbit(x) ((x)&(-(x)))
#define cl fflush(stdout)
const int N=5e3+5;
int dep[N];
mt19937 wtr(time(0));
vector<int> g[N];
vector<int> v[N];
vector<int> tr[N];
bool b[N];
int fa[N];
void dfs(int k,int f) {
    fa[k]=f;
    for (auto y:g[k])dfs(y,k);
}
int main() {
    int n;
    sc("%d",&n);
    int mx=0;
    for (int i=2; i <= n; i++) {
        pr("? 1 1 %d\n",i);cl;
        sc("%d",&dep[i]);
        if (dep[i]>mx)mx=dep[i];
        v[dep[i]].push_back(i);
    }
    v[0].push_back(1);
    for (int i=1; i <= n; i++) {
        if (dep[i]==1)g[1].push_back(i);
    }
    for (int i=2; i <= n; i++)
        tr[1].push_back(i);
    for (int i=0; i < mx; i++) {
        for (auto y:v[i]) {
            if (!tr[y].size())continue;
            int x=tr[y][wtr()%tr[y].size()];
            int sn=0;
            for (auto z:g[y]) {
                pr("? 1 %d %d\n",x,z);cl;
                int dis;
                sc("%d",&dis);
                if (i+1+dis==dep[x]) {
                    sn=z;
                    break;
                }
            }
            for (auto z:tr[y])b[z]=1;
            for (auto z:g[y]) {
                if (z==sn)continue;
                pr("? 2 %d\n",z);cl;
                int len;
                sc("%d",&len);
                for (int l=1; l <= len; l++) {
                    sc("%d",&x);
                    b[x]=0;
                    if (x==z)continue;
                    tr[z].push_back(x);
                    if (dep[x]==dep[z]+1)g[z].push_back(x);
                }
            }
            for (auto z:tr[y]) {
                if (!b[z])continue;
                b[z]=0;
                if (z==sn)continue;
                tr[sn].push_back(z);
                if (dep[z]==dep[sn]+1)g[sn].push_back(z);
            }
        }
    }
    dfs(1,0);
    pr("! ");
    for (int i=2; i <= n; i++)pr("%d ",fa[i]);
    cl;
    return 0;
}
```
