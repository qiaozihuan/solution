# Solution

线性转移，瓶颈在离散化。

第一问计算最少放置个数是经典贪心，对右端点排序后贪心选择即可。

第二问考虑 dp。强制选择 $i$ 且满足任意 $L\le i$ 的线段合法时，$g_i$ 表示最小放置数量，$f_i$ 表示满足放置数量最小时的方案数。

为满足合法性，可以转移到 $f_i$ 的 $j$ 需满足中间不存在未被覆盖的线段，即 $j\ge \max_{R_k\le i-1} L_k$。显然这是一段后缀区间，我们会选择其中 $g_j$ 最小的求和并更新 $f_i$。$\max L$ 预处理前缀最大值即可。由第一问的贪心，注意到 $g_i$ 单增，因此满足 $g_j$ 最小的是区间中一段前缀。维护 $f$ 前缀和，转移即可做到线性。

# Code

```c++
#include <bits/stdc++.h>
using namespace std;

char BEGIN;
namespace Cherry {
    #define Add(x,y) (x+y<mod?x+y:x+y-mod)
    #define Del(x,y) (x<y?x-y+mod:x-y)
    const int N=1e6+5;
    const long long mod=1e9+7;
    int T,n,m,tot;
    int b[N],mx[N],f[N],g[N],lst[N],sumf[N];

    struct stu {
        int l,r;
    }a[N];
    bool cmp(stu a,stu b) { return a.r<b.r; }

    int main() {
        scanf("%d",&T);
        while(T--) {
            scanf("%d%d",&m,&n),m=0;
            for(int i=1;i<=n;i++) scanf("%d%d",&a[i].l,&a[i].r),b[++m]=a[i].l,b[++m]=a[i].r;
            sort(a+1,a+1+n,cmp);
            sort(b+1,b+1+m);
            m=unique(b+1,b+1+m)-b-1;
            for(int i=1;i<=m;i++) mx[i]=0;
            for(int i=1;i<=n;i++) {
                a[i].l=lower_bound(b+1,b+1+m,a[i].l)-b;
                a[i].r=lower_bound(b+1,b+1+m,a[i].r)-b-1;
                mx[a[i].r]=max(mx[a[i].r],a[i].l);
            }
            for(int i=1;i<=m;i++) mx[i]=max(mx[i-1],mx[i]);
            f[0]=sumf[0]=1,g[0]=lst[0]=0;
            for(int i=1;i<=n;i++) lst[i]=0;
            for(int i=1;i<m;i++) {
                int r=lst[g[mx[i-1]]];
                f[i]=1ll*Del(sumf[r],sumf[mx[i-1]-1])*(b[i+1]-b[i])%mod;
                g[i]=g[mx[i-1]]+1,lst[g[i]]=i;
                sumf[i]=Add(sumf[i-1],f[i]);
            }
            int l=mx[m-1],r=lst[g[l]];
            int ans=Del(sumf[r],sumf[l-1]);
            printf("%d %d\n",g[l],ans);
        }

        return 0;
    }
}
char END;

int main() {
    clock_t begin=clock();
    Cherry::main();
    clock_t end=clock();
    fprintf(stderr,"Time: %.3lf/Limit s\n",(end-begin)/1000.0);
    fprintf(stderr,"Memory: %.3lf/Limit MB\n",abs(&BEGIN-&END)/1024.0/1024.0);
    // A Million Dreams is all it's gonna take.

    return 0;
}
```
