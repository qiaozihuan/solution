# [JAG 2026 Summer Camp #2] Take Many ABA

我不会组合数学。

[[JAG 2026 Summer Camp #2] Take Many ABA](https://www.luogu.com.cn/problem/P17551)。

::::info[简述题面]

定义只有 `A` 和 `B` 的字符串 $T$ 的权值 $f(T)$ 为，最多的不重叠的 `ABA` **子序列**的个数。

给定字符串 $S$，包含 `A`、`B` 和 `?`。求将每一个 `?` 替换成 `A` 或者 `B` 后，$f(S)$ 的和。答案对 $998244353$ 取模。

::::

考虑刻画 $f(T)$：显然的，我们应该贪心的选择前面 $i$ 个 `A` 和 后面的 $i$ 个 `A`，然后用中间的 `B` 凑出 `ABA`。

那么题目的式子就变为了类似于 $\sum \max$ 之类的东西。这是一个计数题，带 $\max$ 当然是不好的，因此我们需要把 $\max$ 转换掉。注意到 $f(T)$ 刻画过程中的 $i$ 具有单调性，因此可以将 $\max$ 转化为 $\sum [f(T)\ge i]$。

现在就变为了一个纯正的计数题目。显然的，我们需要在 DP 过程中记录 `A` 子序列的个数和 `AB` 子序列的个数。然后我们还需要记录当前的阶段：到底是在填充前面的 `A` 还是在用后面的 `A` 收尾。

定义 $f_{i,j,k,0/1}$ 表示考虑前 $i$ 个字符，有 $j$ 个 `A` 子序列，$k$ 个 `AB` 子序列，且当前为第 $0/1$ 个阶段的答案。转移是显然的。最终的答案即为 $f_{n,0,0,1}$。

::::success[Code]

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=1010,P=998244353;
int f[N][N][2],g[N][N][2],n;
char s[N];
int main(){
    scanf("%s",s+1);
    n=strlen(s+1);
    f[0][0][0]=1;
    for(int i=1;i<=n;i++){
        memcpy(g,f,sizeof(g));
        memset(f,0,sizeof(f));
        if(s[i]!='B'){
            for(int j=0;j<=i;j++)for(int k=0;j+(k<<1)<=i;k++){
                (f[j+1][k][0]+=g[j][k][0])%=P;
                (f[j+1][k][1]+=g[j][k][0])%=P;
                if(k)(f[j][k-1][1]+=g[j][k][1])%=P;
                else (f[j][k][1]+=g[j][k][1])%=P;
            }
        }
        if(s[i]!='A'){
            for(int j=0;j<=i;j++)for(int k=0;j+(k<<1)<=i;k++){
                if(j){
                    (f[j-1][k+1][0]+=g[j][k][0])%=P;
                    (f[j-1][k+1][1]+=g[j][k][1])%=P;
                }
                else{
                    (f[j][k][0]+=g[j][k][0])%=P;
                    (f[j][k][1]+=g[j][k][1])%=P;
                }
            }
        }
    }
    printf("%d",f[0][0][1]);
    return 0;
}
```

::::
