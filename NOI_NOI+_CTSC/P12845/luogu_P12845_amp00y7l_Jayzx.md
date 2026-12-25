这里给出一种树状数组优化 dp 的做法。

首先我们可以预处理出来 $le_i$ 与 $ri_i$，分别表示 $i$ 可以连锁到的最左侧位置和最右侧位置。具体操作可以参考[这道题目](https://www.luogu.com.cn/problem/P5025)的神奇做法。

设 $dp_i$ 为前 $i-1$ 枚炸弹已经爆炸，使得第 $i$ 枚炸弹爆炸的最少引爆次数。

1. $i$ 连锁到了左边。那么更新 $dp_i \leftarrow dp_{le_i-1}+1$。

2. **主动**引爆 $i$，使它连锁到右边。那么更新 $dp_i \leftarrow dp_{i-1}+1$。

3. $i$ 为**被动**爆炸，使它连锁到右边。我们要找到最小的 $dp_j$，满足 $i\le ri_j$ 且 $1\le j\le i$。用线段树优化，每次取出可以覆盖到 $i$ 的 $dp_j$ 来更新 $dp_i$，然后把 $dp_i$ 更新到线段树的 $[i,ri_i] $。

可以把线段树变成树状数组。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+5;
const int inf=0x3f3f3f3f;
struct node{int p,l,r;}a[N];
int n,p[N],l[N],r[N];
int le[N],ri[N],dp[N];
int tr[N];
void add(int x,int k){for(;x<=n;x+=x&-x) tr[x]=min(tr[x],k);} 
int ask(int x){int res=inf;for(;x;x-=x&-x) res=min(res,tr[x]);return res;} 
int main(){
	scanf("%d",&n);
	for(int i=1;i<=n;++i) scanf("%d %d %d",&a[i].p,&a[i].l,&a[i].r);
	sort(a+1,a+n+1,[](node a,node b){return a.p<b.p;});
	for(int i=1;i<=n;++i) p[i]=a[i].p,l[i]=a[i].l,r[i]=a[i].r,tr[i]=inf;
    le[1]=1,ri[n]=n;
    for(int i=2;i<=n;++i){
        int j=i;
        while(j>1&&p[i]-p[j-1]<=l[i]) l[i]=max(l[i],l[j-1]-p[i]+p[j-1]),j=le[j-1];
        le[i]=j;
    }
    for(int i=n-1;i>=1;--i){
        int j=i;
        while(j<n&&p[j+1]-p[i]<=r[i]) le[i]=min(le[i],le[j+1]),j=ri[j+1];
        ri[i]=j;
    }
    for(int i=1;i<=n;++i){
        dp[i]=min({dp[le[i]-1]+1,dp[i-1]+1,ask(n-i+1)});
        add(n-ri[i]+1,dp[i]);
    }
    printf("%d\n",dp[n]);
    return 0;
}
```

~~其实现在还不知道有没有 bug。。。~~
