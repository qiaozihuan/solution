独立切了一道紫，写篇题解纪念一下。

我们看到题目，应该考虑如何记录状态。我们可以每次考虑合并 $\rm [L,R]$ 和前面的数 $\rm pre$ 求出新的 $\rm [L',R']$。

那么状态就自然出来了：$\rm dp_{i,l,r,pre}$ 表示考虑前 $i$ 个数，当前的最小数和最大数的限制是 $\rm [L,R]$，而当前末尾的数是 $\rm pre$。

状态转移方程细节比较多，建议在草稿纸上再次手模一下，便于理解。

:::info[状态转移方程]{open}
我们设更新完后新的 $\rm pre$ 为 $\rm cur$。

当 $\rm pre$ 在 $\rm (L,R)$ 范围内中，会对 $\rm cur$ 进行贡献：

> 限制为 $\rm [pre,R]$ 的 $\rm cur$，其中 $\rm cur \gt pre$
>
> 限制为 $\rm [L,pre]$ 的 $\rm cur$，其中 $\rm cur \lt pre$
>
> 限制为 $\rm [pre,pre]$ 的 $\rm cur$，其中 $\rm cur = pre$

当 $\rm L,R = pre$ 时，会对区间 $\rm [pre,pre]$ 的 $\rm cur$ 作出贡献，其中 $\rm cur=pre$。
:::

**要把 $\rm L,R = pre$ 的情况特判掉，否则会算重。**

~~我一开始没特判调了半天。~~

我们发现，一个 $\rm pre$ 对 $\rm [L,R]$ 合并后对 $\rm dp$ 数组的贡献是若干个区间，所以自然想到了维护差分。

由于 $\rm dp$ 数组有点大，所以需要滚动数组。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long LL;
#define JC(i,j) (((i)+=(j))>=mod?((i)-=mod):(i))
const int mod=998244353;
int n,r[55],mx=0,dp[2][155][155][155],ans=0;
bool pos=0;
int main(){
    scanf("%d",&n);
    for (int i=1;i<=n;++i){scanf("%d",r+i);mx=max(mx,r[i]);}
    for (int cur=1;cur<=r[1];++cur){dp[0][0][mx+1][cur]=1;}
    for (int t=2,tmp;t<=n;++t){
        pos=(!pos);
        memset(dp[pos],0,sizeof dp[pos]);
        for (int L=0;L<=r[t-1];++L){
            for (int R=L;R<=mx+1;++R){
                for (int pre=max(1,L);pre<=min(R,r[t-1]);++pre){
                    if (!(tmp=dp[!pos][L][R][pre])){continue;}//常数优化
//cerr<<t<<" "<<L<<" "<<R<<" "<<pre<<" DP\n";
                    if (pre>L&&pre<R){
                        //[L,R] pre <- cur
                        //[pre,R] cur cur>pre
                        //[L,pre] cur<pre
                        //[pre,pre] cur==pre
                        JC(dp[pos][L][pre][L],tmp);
                        JC(dp[pos][L][pre][pre],mod-tmp);
                        JC(dp[pos][pre][pre][pre],tmp);
                        JC(dp[pos][pre][pre][pre+1],mod-tmp);
                        JC(dp[pos][pre][R][pre+1],tmp);
                        JC(dp[pos][pre][R][R+1],mod-tmp);
                    }else if (pre==L){
                        JC(dp[pos][L][L][L],tmp);
                        JC(dp[pos][L][L][L+1],mod-tmp);
                        //JC(dp[pos][L][R][L+1],tmp);
                        //JC(dp[pos][L][R][R+1],mod-tmp);
                    }else if (pre==R){
                        JC(dp[pos][R][R][R],tmp);
                        JC(dp[pos][R][R][R+1],mod-tmp);
                        //JC(dp[pos][L][R][L],tmp);
                        //JC(dp[pos][L][R][R],mod-tmp);
                    }//不要算重了
                }
            }
        }
        for (int L=0;L<=mx+1;++L){
            for (int R=L;R<=mx+1;++R){
                for (int i=1;i<=r[t];++i){JC(dp[pos][L][R][i],dp[pos][L][R][i-1]);if (t==n){JC(ans,dp[pos][L][R][i]);}}
            }
        }
    }
    printf("%d\n",ans);
    return 0;
}
```
