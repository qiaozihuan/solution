细节好多。

考虑先建出图论模型：若 $a$ 可以一步转化为 $b$，则连有向边 $a\to b$。并对该图缩强连通分量。

枚举 $d$，考虑何时答案为 $\inf$，发现若存在一组 $i,j,k$ 使得 $i$ 可以同时转化为 $j,k$，$j$ 能转化为 $i$ 并且 $k$ 能到达 $d$ 且 $i$ 可以通过某种转化后使得 $c_i\not=0$ 则答案为 $\inf$。否则我们可以对于 $i$ 选择一种贡献最大的转移方式统计进答案。

具体的，我们按照拓扑逆序一次考虑每个强连通分量，对于每个强连通分量记录 $sumc=\sum_{i\in s}c_i$ 与 $maxf = \max_{i\in s}f_i$，$f_i$ 表示将 $i$ 点转化的方案中，能转化出 $d$ 的数量的最大值（此处我们不计入将 $i$ 转化为其同强连通分量内的点的贡献）。

我们称一个强连通分量是必杀的，当且仅当该强连通分量内存在某个点 $i$ 使得存在一种将 $i$ 转化的方案满足能转化出至少一个 $d$ 且能转化出与 $i$ 同强连通分量内的点，或者 $maxf\not=0$ 并存在一个强连通分量内的点 $i$ 的转化方案使得 $i$ 可以转化出至少两个与其在同强连通分量内的点，发现若存在一个强连通分量是必杀的，且可以通过转化使得该强连通分量内至少有一个点 $c\not=0$，则答案为 $inf$。

接下来的判断就是容易的，考虑强连通分量的过程中若其 $sumc\not=0$ 并其是必杀的或其能到达必杀的强连通分量，则答案为 $\inf$，否则其对答案贡献 $sumc\times maxf$。

对于点 $d$ 所在的强连通分量需要有一定的特殊处理，代码中可以体现；答案可以用 __int128 存下。

时间复杂度： $O(n^2m)$。

代码：
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=105,M=1005;
inline int read(){
    int x=0,f=1;char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
    while(ch>='0'&&ch<='9')x=(x<<3)+(x<<1)+(ch^48),ch=getchar();
    return x*f;
}
int n,m,dfn[N],low[N],op[N],scc[N],st[N],cnt,num,top,c[N];
__int128 f[N];
bool in[N];
vector<vector<int>>v[N];
vector<int>s[N];
inline void tarjan(int x){
    dfn[x]=low[x]=++cnt,in[x]=1,st[++top]=x;
    for(auto t : v[x]){
        for(auto y : t){
            if(!dfn[y])tarjan(y),low[x]=min(low[x],low[y]);
            else if(in[y])low[x]=min(low[x],dfn[y]);
        }
    }
    if(low[x]==dfn[x]){
        int z;num++;
        do{
            z=st[top--],in[z]=0,scc[z]=num;s[num].push_back(z);
        }while(z^x);
    }
}
inline void write(__int128 x){
    if(x>=10)write(x/10);
    putchar(x%10^48);
}
int main(){
    n=read(),m=read();
    for(int i = 1;i<=n;i++)c[i]=read();
    for(int i = 1;i<=m;i++){
        int a = read(),k=read();
        v[a].push_back(vector<int>());
        for(int j = 1;j<=k;j++)v[a].back().push_back(read());
    }
    for(int i = 1;i<=n;i++){
        if(!dfn[i])tarjan(i);
    }
    for(int d = 1;d<=n;d++){
        __int128 ans = 0;
        memset(f,0,sizeof f);
        memset(op,0,sizeof op);
        int op1=0,op2=1;
        for(auto j : s[scc[d]])op1|=c[j]>0;
        for(auto j : s[scc[d]]){
            f[j]=1;
            for(auto t : v[j]){
                int op = 0;
                for(auto k : t)op+=scc[k]==scc[d];
                if(op>=2&&op2){
                    if(op1){
                        printf("infinity\n");
                        goto fail;
                    }
                    else ::op[scc[d]]=1;
                }
            }
            ans+=c[j];
        }
        for(int i = scc[d]+1;i<=num;i++){
            int op1=0,op2=0;
            __int128 g=0;
            for(auto j : s[i]){
                for(auto t : v[j]){
                    __int128 sum = 0;
                    for(auto k : t)if(scc[k]!=scc[j])sum+=f[k],op[i]|=op[scc[k]];
                    f[j]=max(f[j],sum);
                    g=max(g,f[j]);
                }
                op1|=c[j]>0,op2|=f[j]>0;
            }
            for(auto j : s[i]){
                for(auto t : v[j]){
                    int o1=0,o2=0;
                    for(auto k : t){
                        if(scc[k]==scc[j])o1++;
                        else if(f[k])o2++;
                    }
                    if(o1&&o2&&op1){
                        printf("infinity\n");
                        goto fail;
                    }
                    if(o1>=2&&op2 || o1&&o2)op[scc[j]]=1;
                    if(op[scc[j]]==1&&op2){
                        if(op1){
                            printf("infinity\n");
                            goto fail;
                        }
                    }
                    
                    
                }
                ans+=c[j]*g;
                f[j]=g;
            }

        }
        write(ans);putchar('\n');
        fail:;
    }
    return 0;
}
```
