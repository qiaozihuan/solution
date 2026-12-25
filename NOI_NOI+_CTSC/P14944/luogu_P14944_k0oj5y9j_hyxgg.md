# 分析

### 1

一个简单结论是锐角数小于 $3$。

证明也很简单，考虑所有内角度数必须小于 $180$，锐角度数小于 $90$，把所有限制联立起来算一下就行。

### 2

想一想很多个钝角可以认为是由很多个斜率递减的首尾相接的直线组成。

# 思路

结合分析1，我们可以先特判锐角数大于 $3$。

同时 $n=3$ 比较特殊，枚举所有情况特判一下即可。

考虑到我们会需要很多个钝角，也就是很多个斜率递减的首尾相接的线段，我们可以直接先枚举起终点坐标差，把斜率排序来做出这个弧状的东西（这里不够清楚的话看代码就知道我在说什么），多长的弧自定，我使用了两个 $45$ 度拼成的 $90$ 度。

然后我们可以在这弧状的一堆钝角的基础上拼上需要的锐角。构造方法很多也不难想，如果要现成也可以看代码。

# 代码

很清晰不写注释了，有问题可以私信我。

```cpp
#include<iostream>
#include<cstdio>
#include<algorithm>
#define ll long long

using namespace std;
struct xd{
    ll a,b;
}yx[100005];
ll yd=0;
bool cmp(xd a,xd b){
    return a.a*b.b>a.b*b.a;
}
ll gcd(ll a,ll b){
    return b==0?a:gcd(b,a%b);
}
ll T,n,m;
int main(){
    ll N=5e4+50;
    for(ll i=1;i<=5e3;i++){
        for(ll j=1;j<=i;j++){
            if(gcd(i,j)!=1)continue;
            yx[++yd]={i,j};
            if(yd>=N)break;
        }
        if(yd>=N)break;
    }
    sort(yx+1,yx+1+yd,cmp);
    // cout<<yd<<endl;
    ll qz1=0,qz2=0;
    for(ll i=1;i<=N;i++){
        qz1+=yx[i].a,qz2+=yx[i].b;
        // cout<<yx[i].a<<' '<<yx[i].b<<"|:"<<i<<endl;
    }
    // cout<<qz1<<' '<<qz2<<endl;
    scanf("%lld",&T);
    while(T--){
        scanf("%lld%lld",&n,&m);
        if(n<3){
            printf("scare\n");
            continue;
        }
        if(m>3){
            printf("scare\n");
            continue;
        }
        if(n==3){
            if(m<2){
                printf("scare\n");
            }
            if(m==2){
                printf("1 1\n2 1\n1 2\n");
            }
            if(m==3){
                printf("1 1\n3 2\n2 3\n");
            }
            continue;
        }
        if(m==0){
            printf("0 0\n100000000 0\n100000000 1\n");
            n-=4;
            ll dx=100000000,dy=1;
            for(ll i=1;i<=min(n,N);i++){
                dx-=yx[i].b,dy+=yx[i].a;
                printf("%lld %lld\n",dx,dy);
            }
            n-=N;
            for(ll i=1;i<=n;i++){
                dx-=yx[N-i].a,dy+=yx[N-i].b;
                printf("%lld %lld\n",dx,dy);
            }
            printf("0 %lld\n",dy);
            continue;
        }
        if(m==1){
            printf("0 0\n100000000 0\n");
            n-=3;
            ll dx=100000000,dy=1;
            for(ll i=1;i<=min(n,N);i++){
                dx-=yx[i].b,dy+=yx[i].a;
                printf("%lld %lld\n",dx,dy);
            }
            n-=N;
            for(ll i=1;i<=n;i++){
                dx-=yx[N-i].a,dy+=yx[N-i].b;
                printf("%lld %lld\n",dx,dy);
            }
            printf("0 %lld\n",dy);
            continue;
        }
        if(m==2){
            printf("0 0\n100000000 1\n");
            n-=3;
            ll dx=100000000,dy=1;
            for(ll i=1;i<=min(n,N);i++){
                dx-=yx[i].b,dy+=yx[i].a;
                printf("%lld %lld\n",dx,dy);
            }
            n-=N;
            for(ll i=1;i<=n;i++){
                dx-=yx[N-i].a,dy+=yx[N-i].b;
                printf("%lld %lld\n",dx,dy);
            }
            printf("0 %lld\n",dy);
            continue;
        }
        if(m==3){
            printf("0 0\n100000000 1\n");
            n-=3;
            ll dx=100000000,dy=1;
            for(ll i=1;i<=min(n,N);i++){
                dx-=yx[i].b,dy+=yx[i].a;
                printf("%lld %lld\n",dx,dy);
            }
            n-=N;
            for(ll i=1;i<=n;i++){
                dx-=yx[N-i].a,dy+=yx[N-i].b;
                printf("%lld %lld\n",dx,dy);
            }
            printf("0 %lld\n",dy+1);
            continue;
        }
    }
    return 0;
}
```
