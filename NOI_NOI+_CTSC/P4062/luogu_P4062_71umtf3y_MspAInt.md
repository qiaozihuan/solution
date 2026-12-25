[题目传送门](https://www.luogu.com.cn/problem/P4062)

每个区间至多一个绝对众数，那么反着考虑一个数是多少个区间的绝对众数。

两个特殊性质明示了根号分治。

对于数量 $\le B$ 的颜色，考虑到其最多只能是长度为 $2B-1$ 的区间的绝对众数，直接枚举区间预处理即可。

对于数量 $>B$ 的颜色，我们考虑设 $s_i$ 为此颜色的出现次数前缀和，如果此颜色是区间 $[l,r]$ 的绝对众数，则有 $s_r-s_{l-1}>\frac{r-l+1}{2}$，即 $2s_r-r>2s_{l-1}-l+1$。这是一个逆序对的形式，可用树状数组求得满足条件的数对个数即答案，但是这样有个 log 很难过。发现 $2s_i-i=2s_{i-1}-(i-1)\pm1$，开一个桶维护每个 $2s_i-i$ 的出现次数，多了或少了 $1$ 时直接 $\Theta(1)$ 维护这个点的贡献（即 $\sum_{j=0}^{i-1}[2s_i-i>2s_j-j]$），这样就是线性的。这种颜色只会出现最多 $\frac{n}{B}$ 次。

总时间复杂度 $\Theta(\frac{n^2}{B}+nB)$，$B=\sqrt{n}$ 时复杂度为 $\Theta(n\sqrt{n})$。

然而我们可以调参，$B=30$ 时这份代码对于所有测试点均能在 1s 内通过。

Code:

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=5e5+10,B=30;
int n,type,a[N],b[N],t[N<<2],c[N];
ll ans,p[N];
signed main(){
    //freopen(".in","r",stdin);
    //freopen(".out","w",stdout);
    scanf("%d%d",&n,&type);
    for(int i=1;i<=n;i++)scanf("%d",&a[i]),c[a[i]]++;
    for(int i=1;i<=n;i++){
        int cnt=0,val=0;
        for(int j=i;j<=min(n,i+B);j++){
            t[a[j]]++;
            if(t[a[j]]>cnt)cnt=t[a[j]],val=a[j];
            if(cnt>(j-i+1)/2)p[val]++;
        }
        for(int j=i;j<=min(n,i+B);j++)t[a[j]]=0;
    }
    for(int i=0;i<n;i++){
        if(c[i]>B/2+1){
            ll now=0;p[i]=0;
            for(int j=1;j<=n;j++)b[j]=(a[j]==i)+b[j-1];
            for(int j=1;j<=n;j++)b[j]=(b[j]<<1)-j;
            t[1000000]=1;
            for(int j=1;j<=n;j++){
                if(b[j]>b[j-1])now+=t[b[j-1]+1000000];
                else now-=t[b[j]+1000000];
                // now=max(now,0ll);
                t[b[j]+1000000]++;
                p[i]+=now;
            }
            memset(t,0,sizeof(t));
        }
        ans+=p[i];
    }
    printf("%lld\n",ans);
    // system("pause");
    return 0;
}
```

[record](https://www.luogu.com.cn/record/137906807)
