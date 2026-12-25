## 题解：P14568 【MX-S12-T3】排列

感谢出题人给的每一档部分分。

首先，题目限制既有前缀又有后缀，这不太好做，于是考虑能否将后缀的限制转化为对前缀的限制。

假设当前已经考虑到 $i$ 位置，已用的数字集合为 $S$，那么对应的后缀中出现的数集为 $S$ 的补集。如果此时要满足第三种限制，那么 $a_i$ 要小于后缀中的每一个数，所以 $a_i$ 必须选 $S$ 补集中的最小值；第四种限制同理。

接下来可以通过指数级暴力算法对特殊性质进行分析，发现当在特殊性质 B 中（$op_i \in \{0,2\}$） 时，答案不为零，当且仅当所有满足 $op_i=0$ 的位置是 $op$ 的一个前缀，满足 $op_i=2$ 的位置是 $op$ 的一个后缀。稍加分析，其实是显然的：如果在 $op$ 序列中有 $op_i=2,op_j=0(i<j)$，那么 $a_i$ 就是后缀最大值，$a_j$ 不可能大于 $a_i$，所以无合法方案。对于 $opt_i \in \{1,3\}$ 是类似的。

注意到特殊性质 C 出现了两次，想必是关键性质，于是先来分析它。观察发现限制一只和前缀最小值相关，限制四的取数方案唯一。因此定义 $f_{i,j}$ 表示已经考虑了前 $i$ 个数且前缀最小值为 $j$ 的方案数。转移不难：

$$
f_{i,j}=
\begin{cases}
\sum\limits_{l=1}^{n-i-j+2} f_{i-1,j+l}&,op_i=0\\
f_{i-1,j}&,op_i=3 \land j\neq n-i+1\\
f_{i-1,j}+f_{i-1,j-1}&,op_i=3 \land j=n-i+1
\end{cases}
$$

最后一个转移是因为此时大于等于前缀最小值的数都已经出现过了，只能选择比前缀最小值小的数。第一个转移可以前缀和优化。时间复杂度为 $O(n^2)$。

接下来继续观察特殊性质：注意到在特殊性质 A 中（$op_i \in \{0,1\}$），答案恒为 $1$。尝试证明：将 $op_i=1$ 和 $op_i=0$ 的位置分别抽出来，会发现前者是一段递增序列，后者是一段递减序列，它们总长度为 $n$，与值域相同，所以存在唯一解。

注意到上述观察可以推广到一般情况，那么其实可以把 $op$ 序列分成三段：第一段满足 $op_i \in \{0,1\}$，第二段满足 $op_i \in \{1,2\}$ 或 $op_i \in \{0,3\}$，第三段满足 $op_i \in \{2,3\}$。

第二段其实就是特殊性质 C，另一种情况稍微改一下就可以了，直接做即可。

第一段类似特殊性质 A，考虑类似证明一样计数。具体地，定义 $g_{i,j}$ 表示序列长度为 $i$ 且最后一个元素和第一个元素的差为 $j$ 的合法方案数和 $h_{i,j}$ 表示序列长度为 $i$ 且最后一个元素和第一个元素的差**至少**为 $j$ 的合法方案数。转移就是 $g_{i,j}=\sum \limits_{l=1}^{n-i-j+2}g_{i-1,j-l}$，$h$ 就是对 $g$ 做一次前缀和。计数时，先统计前缀中 $1$ 和 $0$ 的个数，然后方案数就是对应的上升序列和下降序列的方案数的乘积（Tip：这里不能统计 $op_1$，想想为什么）。

第三段就完全是特殊性质 A。所以可以忽略。

总时间复杂度为 $O(n^2)$。

附上场上丑陋臃肿的代码。

```c++
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define Inf (1ll<<60)
#define For(i,s,t) for(int i=s;i<=t;++i)
#define Down(i,s,t) for(int i=s;i>=t;--i)
#define ls (i<<1)
#define rs (i<<1|1)
#define lowbit(x) ((x)&(-(x)))
#define End {printf("NO\n");exit(0);}
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef pair<int,int> pii;
inline void ckmx(int &x,int y){x=(x>y)?x:y;}
inline void ckmn(int &x,int y){x=(x<y)?x:y;}
inline void ckmx(ll &x,ll y){x=(x>y)?x:y;}
inline void ckmn(ll &x,ll y){x=(x<y)?x:y;}
inline int min(int x,int y){return x<y?x:y;}
inline int max(int x,int y){return x>y?x:y;}
inline ll min(ll x,ll y){return x<y?x:y;}
inline ll max(ll x,ll y){return x>y?x:y;}
char buf[1<<20],*p1,*p2;
#define gc() (p1 == p2 ? (p2 = buf + fread(p1 = buf, 1, 1 << 20, stdin), p1 == p2 ? EOF : *p1++) : *p1++)
#define read() ({\
    int x = 0, f = 1;\
    char c = gc();\
    while(c < '0' || c > '9') f = (c == '-') ? -1 : 1, c = gc();\
    while(c >= '0' && c <= '9') x = x * 10 + (c & 15), c = gc();\
    f * x;\
})
void write(int x){
    if(x>=10) write(x/10);
    putchar(x%10+'0');
}
const int N=5005,M=105,p=998244353;
int n,a[N],b[N],f[N][N],g[N][N],h[N][N],st[5],ed[5];
inline int bmod(int x){return x>=p ? x-p : x;}
//无 0
void solve0(){
    if(a[1]==1)
        For(i,1,n) f[1][i]=1;
    else
        f[1][1]=1;
    For(i,2,ed[1]){
        if(a[i]==1){
            int num=0;
            For(j,i,n){
                num=bmod(num+f[i-1][j-1]);
                f[i][j]=num;
            }
        }
        if(a[i]==2){
            f[i][i]=f[i-1][i-1];
            For(j,i,n)
                f[i][j]=bmod(f[i][j]+f[i-1][j]);
        }
    }
    int ans=0;
    For(i,1,n) ans=bmod(ans+f[ed[1]][i]);
    printf("%d\n",ans);
}
//无 1
void solve1(){
    if(a[1]==0)
        For(i,1,n) f[1][i]=1;
    else
        f[1][n]=1;
    For(i,2,ed[0]){
        if(a[i]==0){
            int num=0;
            Down(j,n-i+1,1){
                num=bmod(num+f[i-1][j+1]);
                f[i][j]=num;
            }
        }
        if(a[i]==3){
            f[i][n-i+1]=f[i-1][n-i+2];
            Down(j,n-i+1,1)
                f[i][j]=bmod(f[i][j]+f[i-1][j]);
        }
    }
    int ans=0;
    For(i,1,n) ans=bmod(ans+f[ed[0]][i]);
    printf("%d\n",ans);
}
int main()
{
#if !ONLINE_JUDGE
    freopen("test.in","r",stdin);
    freopen("test.out","w",stdout);
#endif 
    n=read();
    For(i,1,n){
        a[i]=read();
        if(!st[a[i]]) st[a[i]]=i;
        ed[a[i]]=i;
    }
    if((st[1] && st[3] && ed[1]>st[3]) || (st[0] && st[2] && ed[0]>st[2])){
        printf("0\n");
        return 0;
    }
    if(!st[0] && !st[1]){
        printf("1");
        return 0;
    }
    else if(!st[2] && !st[3]){
        printf("1");
        return 0;
    }
    else if(!st[0]){
        solve0();
        return 0;
    }
    else if(!st[1]){
        solve1();
        return 0;
    }
    g[0][0]=h[0][0]=1;
    For(i,1,n){
        int num=0;
        For(j,1,n){
            num=bmod(num+g[i-1][j-1]);
            g[i][j]=num;
        }
    }
    For(i,0,n)
        For(j,1,n)
            h[i][j]=bmod(g[i][j]+h[i][j-1]);
    //剩下的是 0
    if(ed[0]>ed[1]){
        int c0,c1;
        c1=c0=0;
        For(i,2,ed[1]){
            if(a[i])
                ++c1;
            else
                ++c0;
        }
        For(x,c0+1,n-c1)
            For(y,1,x-c0)
                f[ed[1]][y]=bmod(f[ed[1]][y]+1ll*g[c0][x-y]*h[c1][n-x]%p);
        For(i,ed[1]+1,ed[0]){
            if(a[i]==0){
                int num=0;
                Down(j,n-i+1,1){
                    num=bmod(num+f[i-1][j+1]);
                    f[i][j]=num;
                }
            }
            if(a[i]==3){
                f[i][n-i+1]=f[i-1][n-i+2];
                Down(j,n-i+1,1)
                    f[i][j]=bmod(f[i][j]+f[i-1][j]);
            }
        }
        int ans=0;
        For(i,1,n) ans=bmod(ans+f[ed[0]][i]);
        printf("%d\n",ans);
    }
    //剩下的是 1
    else{
        int c0,c1;
        c1=c0=0;
        For(i,2,ed[0]){
            if(a[i])
                ++c1;
            else
                ++c0;
        }
        For(x,c0+1,n-c1)
            For(y,x+c1,n)
                f[ed[0]][y]=bmod(f[ed[0]][y]+1ll*g[c1][y-x]*h[c0][x-1]%p);
        For(i,ed[0]+1,ed[1]){
            if(a[i]==1){
                int num=0;
                For(j,i,n){
                    num=bmod(num+f[i-1][j-1]);
                    f[i][j]=num;
                }
            }
            if(a[i]==2){
                f[i][i]=f[i-1][i-1];
                For(j,i,n)
                    f[i][j]=bmod(f[i][j]+f[i-1][j]);
            }
        }
        int ans=0;
        For(i,1,n) ans=bmod(ans+f[ed[1]][i]);
        printf("%d\n",ans);
    }
    return 0;
}

```
