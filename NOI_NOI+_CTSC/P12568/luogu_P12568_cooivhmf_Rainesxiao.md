## 思路

与[这道题](https://www.luogu.com.cn/problem/CF2261D2)类似，但是不同的地方在于没有限制染色，因此我们不能简单的判断相邻的是否相等。

进一步想，本质其实是类似的，对于相同的两个颜色，一定要有一个染色，使得一边被染，一边没有被染。

因此一定可以将每一种颜色剥离处理，按照上面那道题一半分的思路来染色。

但是这样仍然不是最优的，原因在于本来颜色不同的是可以共用一次染色的。

因此我们想到将颜色不同的连续区间分为一块，设分出来有 $k$ 块，那么答案就是 $\left\lceil \frac{k}{2} \right\rceil$。

但是这样也有问题：因为实际上最左边和最右边各有一部分可以不染色，这两部分的要求也是不能有相同的颜色。

那么接下来就要处理两个问题：

:::info[1. 怎么对于快速求出左右的不染色部分]

先全选右边，然后双指针（因为有贪心：不染色的越多答案越小）。

:::

:::info[2. 怎么快速的求一段区间 $\lbrack l,r)$ 的块数]

对于每个 $i$ 可以求出其对应的块的右端点 $\operatorname{nxt}_i-1$，然后倍增处理即可。

:::

时间复杂度 $O(n\log n)$。

## 代码

求 $\operatorname{nxt}$ 用了 ST 表，也可以用双指针等更简单的方法。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long 
#define db double
#define pii pair<int,int>
#define mid ((l+r+1)>>1)
const int N=2e5+5;
int a[N],st[20][N],n,lg[N],now[N],b[N],m,t,cnt[N],nxt[20][N];
int ask(int l,int r){
    int p=lg[r-l+1];
    return min(st[p][l],st[p][r-(1<<p)+1]);
}
int query(int l,int r){
    if(l>=r) return 0;
    int res=0;
    for(int i=19;i>=0;i--) if(nxt[i][l]<r) l=nxt[i][l], res+=1<<i;
    return res+1;
}
int main() {
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin>>n;lg[0]=-1;for(int i=1;i<=n;i++) lg[i]=lg[i>>1]+1;
    for(int i=1;i<=n;i++){cin>>a[i];b[i]=a[i];}
    sort(b+1,b+n+1);m=unique(b+1,b+n+1)-b-1;
    for(int i=1;i<=m;i++) now[i]=n+1;
    for(int i=n;i;i--){
        a[i]=lower_bound(b+1,b+m+1,a[i])-b;
        st[0][i]=now[a[i]],now[a[i]]=i;
    }
    for(int i=1;i<20;i++) for(int j=1;j+(1<<i)-1<=n;j++) st[i][j]=min(st[i-1][j],st[i-1][j+(1<<i-1)]);
    for(int i=1;i<=n;i++){
        int l=i,r=n;
        while(l<r) ask(i,mid)>mid?l=mid:r=mid-1;
        nxt[0][i]=l+1;
    }
    nxt[0][n+1]=n+1;for(int i=1;i<20;i++) for(int j=1;j<=n+1;j++) nxt[i][j]=nxt[i-1][nxt[i-1][j]];
    t=query(1,n+1);
    if(t==1){cout<<0;return 0;}
    if(!(t&1)){cout<<t/2;return 0;}
    int R=n+1;
    while(R>1&&!cnt[a[R-1]]) --R,++cnt[a[R]];
    for(int L=1;L<n&&L<nxt[0][1];L++){
        while(R<=n&&cnt[a[L]]){--cnt[a[R]],++R;}
        if(cnt[a[L]]) break;
        ++cnt[a[L]];
        if(query(L+1,R)<=t-2){cout<<t/2;return 0;}
    }
    cout<<(t+1)/2;
    return 0; 
}
```

> 本文使用 GPT 6.1-Sol 辅助调整 Markdown 排版、公式格式和句末标点。
