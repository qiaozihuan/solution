不需要 dp，只需要一个记忆化搜索。

# Solution

考虑刻画合法 $(u,v)$ 的充要条件。考虑最短路径，显然每一步贪心走到最右侧的可达点是最优的，因此设 $L_i$ 表示最左侧可达点，$R_i$ 表示最右侧可达点。考虑将这条最优路径拉出来。

容易发现，合法的 $(u,v)$ 点对最优的两条路径点集，一定有且仅有一个位置不同，且两者为相邻位置。

![](https://pic1.imgdb.cn/i/034sKNBwLiKkOVWEbBrbH3.png)

如图所示，**当且仅当有且仅有一个 $i$ 满足 $L_{p_i-1}\ge p_{i-1}\wedge R_{p_i-1}\ge p_{i+1}$ 时合法**，设 $i$ 为【特殊点】。注意 $u,v$ 也包含在 $p$ 中。

现在再考虑计数。显然对相同的 $u$ 得到的 $p$ 是 $(u,n)$ 的前缀，因此考虑枚举 $u$ 并对 $v$ 计数。将 $(u,n)$ 的 $p$ 序列拉出来。当跳到 $p_i$ 时，考虑对在 $(p_i,p_{i+1}]$ 的合法 $v$ 计数。分类讨论以下两种情况：

+ **特殊点为 $p_i-1$**。

![](https://pic1.imgdb.cn/i/034sKnKiaxHkBCzf7vp8oN.png)

显然在 $(p_i,p_{i+1}]$ 中的合法 $v\le R_{p_i-1}$。

若 $R_{p_i-2}=R_i$，则任意 $v>p_i$ 的最优路径都一定可以将 $p_i$ 改为 $p_i-1$ 或 $p_i-2$，后缀不存在合法 $v$，break。

若 $L_{p_i-1}<p_{i-1}\wedge p_{i-1}\neq u$，则从 $p_{i-2}\rightarrow p_{i-1}-1/p_{i-1}\rightarrow p_i-1$ 都是最优走法，因此在 $(p_i,p_{i+1}]$ 中不存在合法 $v$。但如果 $R_{p_i-1}<p_{i+1}$，则 $v>p_{i+1}$ 的最短路径不可能经过 $p_i-1$，也是可能合法的，因此只在 $R_{p_i-1}=R_{p_i}$ 时 break。

否则只需要满足 $p_{i-2}$ 无法一步到 $v$，即 $v\in (R_{p_i-2},R_{p_i-1}]$。

+ **特殊点为 $p_{<i}-1$，即已经出现**。

需要保证 $p_i-1$ 不能一步到 $v$，即 $v\in (R_{p_i-1},p_{i+1}]$。

若 $R_{p_i-1}=p_{i+1}$，任意 $v>p_{i+1}$ 都可以将 $p_i$ 改为 $p_i-1$，存在多个特殊点，后缀不存在合法 $v$，break。

---

按照分讨模拟即可。注意特判 $p_{i-1}=u$ 的情况。实现是简单的，$O(n^2)$。

考虑优化。观察到，除了 $p_{i-1}=u$ 时，其余后续状态的方案数只与 $p_i,p_{i-1}$ 以及是否已经出现特殊点相关。因此考虑 **记忆化搜索**，设 $flag$ 表示是否已经出现特殊点，记 $f_{x,flag}$ 表示 $p_i=x$ 且状态为 $flag$ 时，$>x$ 的合法 $v$ 数量。注意只能在 $L_x>u$ 处记忆化。

一共只有 $2n$ 种状态，时间复杂度 $O(n)$。

# Code

经过润色的考场代码，相当好写。

```c++
#include <bits/stdc++.h>
using namespace std;

char BEGIN;
namespace Cherry {
    const int N=2e6+5;
    int Case,T,n;
    long long D;
    int L[N],R[N],f[N][2];
    bool vis[N][2];
    long long a[N];
    int dfs(int x,int pre,int ti,bool flag) {
        if(x==R[x]) return 0;
        if(ti>1&&vis[x][flag]) return f[x][flag];
        int res=0;
        bool fl=flag;
        if(pre<x-1&&!flag) {
            if(R[x-2]==R[x]) return 0;
            if(ti>1&&L[x-1]<pre) {
                if(R[x-1]==R[x]) return 0;
            }
            else res+=R[x-1]-R[x-2];
            fl|=(R[x-1]==R[x]);
        }
        else if(flag) {
            if(R[x-1]==R[x]) return 0;
            res+=R[x]-R[x-1];
        }
        res+=dfs(R[x],x,ti+1,fl);
        if(ti>1) vis[x][flag]=1,f[x][flag]=res;
        return res;
    }
    int main() {
        scanf("%d%d",&Case,&T);
        while(T--) {
            scanf("%d%lld",&n,&D);
            for(int i=1;i<=n;i++) scanf("%lld",&a[i]);
            for(int i=1,j=1;i<=n;i++) {
                while(j<n&&a[j+1]<=a[i]+D) j++;
                R[i]=j;
            }
            for(int i=n,j=n;i>=1;i--) {
                while(j>1&&a[j-1]>=a[i]-D) j--;
                L[i]=j;
            }
            long long ans=0;
            for(int i=1;i<=n;i++) vis[i][0]=vis[i][1]=0,f[i][0]=f[i][1]=0;
            for(int i=n;i>=1;i--) ans+=dfs(R[i],i,1,0);
            printf("%lld\n",ans);
        }

        return 0;
    }
}
char END;

int main() {
    freopen("migrate.in","r",stdin);
    freopen("migrate.out","w",stdout);
    clock_t begin=clock();
    Cherry::main();
    clock_t end=clock();
    fprintf(stderr,"Time: %.3lf/1.0 s\n",(end-begin)/1000.0);
    fprintf(stderr,"Memory: %.3lf/1024 MB\n",abs(&BEGIN-&END)/1024.0/1024.0);

    return 0;
}
//g++ migrate.cpp -o migrate -std=c++14 -Wall -O2 "-Wl,--stack=2000000000"
```

# 花絮

记忆化搜索是我在考试结束前 20min 想到的，而通过这题是在结束前 1min+，最后只测了几个小样例和最后一个大样例就结束了。只能说通过的还是太幸运了。
