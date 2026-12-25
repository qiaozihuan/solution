# 题意
$$
 ans = \sum_{i = l}^{r-1} |x-a_i|\times|x-a_{i+1}|
$$
# 分析
当 $x$ 同时大于 $a_i$ 和 $a_{i+1}$，或者同时小于它们时，从 $a_i$ 到 $a_{i+1}$ 的舒适度为 $x^2-(a_i+a_{i+1})x+a_i\times a_{i+1}$，而如果 $x$ 夹在它们中间的话，舒适度为 $-x^2+(a_i+a_{i+1})x-a_i\times a_{i+1}$。

设每一项的系数分别为，$s_1$，$s_2$，$s_3$ 那么求和式就变成了 $ans=x^2\sum_{i = l}^{r-1}s_1+x\sum_{i = l}^{r-1}s_2+\sum_{i = l}^{r-1}s_3$。
# 线段树
显然，最开始时假设查询的数小于所有城市的 $a_i$，以**每个城市的之间的路**的 $s_1$，$s_2$，$s_3$，建立下标线段树。

对输入进行离线操作，然后每读取一组输入，更新比 $x$ 小的**所有**城市的前一条路和后一条路。

然后读题仔细的朋友已经发现，这题强制在线。
# 可持续线段树
虽然不能离线，可是思路已经有了，读取一组数据，更新比这组数据中比   $x$ 小的**所有**城市的前后两条路。

那我们提前处理不就好了，先将所有城市的 $a_i$ 按从小到大进行排序，然后用排序后的下标作为版本号，建立可持续线段树。

在每个版本对其原来序号的点的前后两条路进行更新，也就是 $s_1=-s_1$，$s_2=-s_3$，$s_3=-s_3$。

查询的时候，只需二分的找到比 $x$ 小的最大 $a_i$ 的版本号，查询其  $l$ 到 $r$ 内的和输出即可。

做到这一步你已经具备了 $10$ 分其它全部 mle 的潜质，别慌，具体的坑我会在注释里写出来。
# 代码
```cpp
#include <iostream>
#include <cstdio>
#include <algorithm>
#define lc(x) tr[x].next[0]
#define rc(x) tr[x].next[1]
#define N 300005
#define mod 1000000007
#define ll long long 
using namespace std;
int root[N],data[N],ide,c[N];
struct bb{
    int num,ai;
}b[N];//方便找到排序后原来的序号
bool cmp(struct bb a,struct bb b){
    return a.ai<b.ai;
}
struct node{
    int s1,s2,s3,next[2];
}tr[N*30];
void build(int l,int r,int &x){
    x=++ide;
    if(l==r){
        tr[x].s1=1;
        tr[x].s2=(-data[l]-data[l+1])%mod;
        tr[x].s3=((ll)data[l]*data[l+1])%mod;//这里注意(ll)的位置，千万先转化再取模
        return;
    }//假设x比每一个城市的值都小，作为初始版本
    int m=l+r>>1;
    build(l,m,lc(x));
    build(m+1,r,rc(x));
    tr[x].s1=(tr[lc(x)].s1+tr[rc(x)].s1)%mod;
    tr[x].s2=(tr[lc(x)].s2+tr[rc(x)].s2)%mod;
    tr[x].s3=(tr[lc(x)].s3+tr[rc(x)].s3)%mod;
    return;
}
void insert(int x,int &y,int l,int r,int p){
    if(!y || y==x){
        y=++ide;
        tr[y]=tr[x];
    }
    if(l==r){
        tr[y].s1=-tr[y].s1;
        tr[y].s2=-tr[y].s2;
        tr[y].s3=-tr[y].s3;
        return;
    }
    int m=l+r>>1;
    if(p>m)insert(rc(x),rc(y),m+1,r,p);
    else insert(lc(x),lc(y),l,m,p);
    tr[y].s1=(tr[lc(y)].s1+tr[rc(y)].s1)%mod;
    tr[y].s2=(tr[lc(y)].s2+tr[rc(y)].s2)%mod;
    tr[y].s3=(tr[lc(y)].s3+tr[rc(y)].s3)%mod;
    return;
}
int ans(int l,int r,int l1,int r1,int x,int p){
    if(l1<=l&&r1>=r)
        return ((ll)p*p%mod*tr[x].s1%mod+(ll)p*tr[x].s2%mod+tr[x].s3)%mod;
    int sum=0,m=l+r>>1;
    if(l1<=m)sum+=ans(l,m,l1,r1,lc(x),p);
    if(r1>m)sum=(sum+ans(m+1,r,l1,r1,rc(x),p))%mod;
    return sum;
}
int main()
{
    int n,m,p=-1;
    cin>>n>>m;
    for(int i=1;i<=n;i++){
        scanf("%d",&data[i]);
        b[i].num=i;
        b[i].ai=data[i];
    }
    build(1,n-1,root[0]);//以边建树，范围到n-1
    sort(b+1,b+n+1,cmp);
    for(int i=1;i<=n;i++){
        if(b[i].num!=n)
            insert(root[i-1],root[i],1,n-1,b[i].num);
        if(b[i].num!=1)
            insert(root[i-1],root[i],1,n-1,b[i].num-1);
        c[i]=b[i].ai;
    }//第一个和最后一个城市只有一条路，记得特判一下
    int x,l,r;
    for(int i=0;i<m;i++){
        scanf("%d%d%d",&x,&l,&r);
        if(p!=-1){
            x^=p;
            l^=p;
            r^=p;
        }
        printf("%d\n",p=(ans(1,n-1,l,r-1,root[upper_bound(c+1,c+n+1,x)-c-1],x)+mod)%mod);//最后结果可能是负数，不能直接取模
    }
    return 0;
}


```
