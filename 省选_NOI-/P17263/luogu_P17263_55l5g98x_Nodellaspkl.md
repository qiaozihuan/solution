## 题意简述
给定由 $p,\mu$ 定义的若干函数构成的集合 $\def\mod{\ \text{mod}\ } F=\{f_i|f_i=((x^{i+1}\mod p)+(\mu^{i+1}\mod p))\mod7\ (x\in[0, p-1],i\in[0, p-1])\}$。

找到所有 $F$ 的极大子集 $F'$，使得它们两两不交且 $\forall f_u,f_v\in F'$，存在 $v$ 个 $x$ 满足 $f_u(x)=f_v(x)$，且 $2v>p$。
## 解法

遍历每个函数 $f_i$，然后定义 $a_{i,x}$ 为 $f_i$ 在哪些位置为 $x$。

然后我们枚举 $f_i,f_j$，当 $2\sum^6_{x=0} \text{count}(a_{i,x}\ \text{and}\ a_{j,x})\geq p$ 时，在 $i,j$ 之间连一条边，则我们可以将原问题改写成在一个图中找到所有的极大团。 

由于此题数据规模较小，我们可以使用一种简单的找团算法。即对于每一个点，我们对于每个团依次判断它是否可以加入该团。如果可以加入，那么我们复制一份原团，并在复制品中加上该点。

其中，复制一份原团的原因是我们可能可以通过原团获得一个不同的极大团，所以我们需要保留原本的团。

最后依照获得团的顺序倒序输出。由于靠后的团一定是由某个靠前的团扩展一个点获得的，所以在输出非极大的团之前它对应的极大的团就已经被输出了，同时在扩展团时我们按点从 $0$ 到 $p-1$ 的顺序扩展，这就满足了按照字典序输出且仅输出极大团的条件。

详情见代码。

::::success[Code]
[My Submission](https://www.luogu.com.cn/record/295710556)

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 305;
const int M = 10;
bitset<N> val[N][M];
bitset<N> fun[N][M]; //第i个团全部点都取值为j的位置
int ksm(int x, int y, int P) {
    if(y == 0) return 1;
    if(y == 1) return x;
    int t = ksm(x, y / 2, P);
    if(y & 1) {
        return (((t * t) % P) * x) % P;
    } else {
        return (t * t) % P;
    }
}
int cur = 0;
bitset<N> con[N], f[N];
void Solve() {
    int p, mu;
    cur = 0;
    scanf("%d%d", &p, &mu);
    for(int i = 0; i < p; i++) {
        // 枚举mu
        for(int j = 0; j < 7; j++) {
            val[i][j].reset();
        }
        for(int j = 0; j < p; j++) {
            // 枚举x
            int v = (ksm(j, i + 1, p) + ksm(mu, i + 1, p)) % 7;
            val[i][v].set(j);
        }
    }
    cur = 0;
    for(int i = 0; i < p; i++) {
        con[i].reset();
        for(int j = i + 1; j < p; j++) {
            int v = 0;
            for(int k = 0; k < 7; k++) {
                v += (val[i][k] & val[j][k]).count();
            }
            if(2 * v >= p) {
                con[i][j] = con[j][i] = 1;
            }
        }
    }
    f[0].reset();
    for(int i = 0; i < 7; i++) fun[0][i].set();
    for(int i = p - 1; i >= 0; i--) {
        int curr = cur;
        for(int j = 0; j <= curr; j++) {
            if((con[i] & f[j]) == f[j]) {
                f[++cur] = f[j];
                f[cur].set(i);
                int v = 0;
                for(int k = 0; k < 7; k++) {
                    fun[cur][k] = fun[j][k] & val[i][k];
                    v += fun[cur][k].count();
                }
                if(2 * v < p) cur--;
            }
        }
    }
    for(int i = cur; i; i--) {
        bool ok = 1;
        for(int j = i + 1; j <= cur; j++) {
            if((f[i] & f[j]) == f[i]) {ok = 0; break;}
        }
        if(!ok) continue;
        for(int j = 0; j < p; j++) {
            if(f[i][j]) printf("%d ", j);
        }
        printf("\n");
    }
    printf("END\n");
}
int main() {
    int T;
    scanf("%d", &T);
    while(T--) Solve();
    return 0;
}
```
::::
