求由给定的 $n$ 个点中的 $4$ 个为顶点组成的矩形的面积的最大值。$n\le 1500$。

只允许 $O(n^2\operatorname{polylog}n)$ 的做法。考虑枚举矩形的中心，熟知矩形的两条对角线长度相等，且它们的中点均为矩形的中心。

直接求出所有 $\dfrac{n(n-1)}{2}$ 条线段的中点，将它们按照中点坐标与长度分组。于是有且仅有在同一组内的两条线段可能成为同一个矩形的两条对角线。

假设正在考虑的一组线段，它们的长度均为 $l$。设组成的矩形 $ABCD$ 的对角线 $AC,BD$ 交于 $O$，则 $AC=BD=l$，$AO=BO=CO=DO=\dfrac{l}{2}$。

由正弦定理，$S_{ABCD}=4S_{\triangle AOB}=4(\dfrac{1}{2}\times AO\times BO\times \sin\theta)=\dfrac{l^2}{2}\sin\theta$，其中 $\theta$ 为 $AC$ 与 $BD$ 之间的夹角。希望这个值尽可能大，因此要 $\theta$ 尽量接近直角。双指针即可。

以下代码的时间复杂度为 $O(n^2\log n)$，瓶颈是排序。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define db double
#define eps 1e-8
#define N 1504
int n,m,c,l,r;ll x[N],y[N],ans;db a[N*N];
struct segment{ll l2,x,y;db a;}s[N*N];
inline bool sp(const segment&a,const segment&b){
    return a.x==b.x?(a.y==b.y?a.l2<b.l2:a.y<b.y):a.x<b.x;
}
inline bool eq(const segment&a,const segment&b){
    return a.x==b.x&&a.y==b.y&&a.l2==b.l2;
}
const db pi=acos(-1);
int main(){
    scanf("%d",&n);
    for(int i=1;i<=n;++i)scanf("%lld%lld",&x[i],&y[i]);
    for(int i=1;i<=n;++i)for(int j=1;j<i;++j){
        ++m;
        s[m].x=x[i]+x[j];s[m].y=y[i]+y[j];
        s[m].l2=(x[i]-x[j])*(x[i]-x[j])+(y[i]-y[j])*(y[i]-y[j]);
        s[m].a=(x[i]==x[j]?0:pi/2-atan(1.*(y[j]-y[i])/(x[j]-x[i])));
    }
    sort(s+1,s+m+1,sp);
    for(int i=1,j=1;j<=m;++j,i=j){
        ++j;
        while(eq(s[j-1],s[j]))++j;
        --j;
        c=j-i+1;
        if(c==1)continue;
        for(int k=i;k<=j;++k)a[k-i+1]=s[k].a;
        sort(a+1,a+c+1);
        l=1,r=2;
        while(r<=c){
            ans=max(ans,(ll)(s[i].l2*sin(a[r]-a[l])/2.+0.5));
            if(a[r]-a[l]<pi/2-eps)++r;
            else ++l;
        }
    }
    printf("%lld\n",ans);
    return 0;
}
```
