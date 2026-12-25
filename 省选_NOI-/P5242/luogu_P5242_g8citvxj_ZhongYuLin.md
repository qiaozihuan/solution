通过拆解式子，我们不难得到如下朴素代码：

```cpp
for(int i=1;i<=n;++i){
    double f=0,g=1;
    for(int j=i;j<=n;++j){
        f=(1-p[j])*f+p[j]*g;
        g*=1-p[j];
        ans=max(ans,f);
    }
}
```

看起来就很决策单调。拆一下式子：

$$(1-p_i)f+p_ig<f$$

$$f>g$$

也就是说 $f>g$ 时，下一次操作必定使答案变小。

然后我们大胆猜想，这个地方就是决策最优点，然后套一个双指针上去。你会发现你精度爆了，因为你去除区间左端点的时候要除法。然后套个线段树或是倍增，就过了。

~~总感觉能被叉掉。~~

```cpp
#include<bits/stdc++.h>
#define ls p<<1
#define rs p<<1|1
using ll=long long;
using namespace std;
const int N=1e6+3,P=1e6;
struct Mat{
    double a,b,c,d;
    friend Mat operator*(const Mat &x,const Mat &y){
        return {x.a*y.a+x.b*y.c,x.a*y.b+x.b*y.d,
                x.c*y.a+x.d*y.c,x.c*y.b+x.d*y.d};
    }
}t[N<<2];
double p[N];
double ans;
int n;
void push_up(int p){
    t[p]=t[rs]*t[ls];
}
void build(int l=1,int r=n,int p=1){
    if(l==r){t[p]={1-::p[l],::p[l],0,1-::p[l]};return;}
    int mid=l+r>>1;
    build(l,mid,ls);
    build(mid+1,r,rs);
    push_up(p);
}
Mat query(int x,int y,int l=1,int r=n,int p=1){
    if(x<=l&&r<=y)return t[p];
    int mid=l+r>>1;
    if(y<=mid)return query(x,y,l,mid,ls);
    if(x>mid)return query(x,y,mid+1,r,rs);
    return query(x,y,mid+1,r,rs)*query(x,y,l,mid,ls);
}
int main(){
    ios::sync_with_stdio(cin.tie(0));
    cin>>n;
    for(int i=1;i<=n;++i)cin>>p[i],p[i]/=1e6;
    int it=1;double f=0,g=1;build();
    for(int i=1;i<=n;++i){
        for(;it<=n;++it){
            f=(1-p[it])*f+p[it]*g;
            g*=1-p[it];
            ans=max(ans,f);
            if(f>g)break;
        }
        if(i+1>it-1)f=0,g=1;
        else{
            auto x=query(i+1,it-1);
            f=x.b,g=x.d;
        }
    }
    printf("%d\n",(int)(ans*P));
    return 0;
}
```
