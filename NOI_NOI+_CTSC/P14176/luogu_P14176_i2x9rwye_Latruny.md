upd on 2025/10/30：~~打错名字了，对不起~~

## 前言

看了大佬的文章有点懵，写个题解理一下（雾

这篇题解会讲思路和代码（~~题目意思已经非常的简洁了~~）

## 思路

首先可以想到一个点的颜色只取决于它所在的行或列**最后**被改的一次颜色。

由于题目要求求颜色为红色，且边长为 $k$ 的正方形个数，考虑一个正方形满足的条件：

* 正方形所在的横纵区间最后一次修改全都为红。

* 一个区间都是红色，另一区间有红色，则第一区间中**最早被修改为红色**的时间应大于**第二区间中最晚被修改为白色**的时间。（这点是接下来处理最麻烦的一点）

~~那这里思路就很明显了~~

我们可以用两个树状数组来维护在 $x$ 轴该时间有多少个区间最早被修改为红色，多少个区间被最后修改为白色（其实就是**权值树状数组**），$y$ 轴同理。

~~查询有点难搞，~~
具体可以看代码及其注释

:::success[代码]{open}
```cpp
#include <bits/stdc++.h>
using namespace std;
#define pii std::pair <int,int>
#define se second
#define fi first
#define int long long

const int N=5e5+5;
const int inf=0x3f3f3f3f;

int n,k;
int ans;
int A,B; // A 和 B 分别用以记录 y 轴和 x 轴中权威红色的区间个数
pii a[N],b[N];//fi 为最后一次改变时间点，se 为颜色
//a[] 为行，b[] 为列

struct Bit {
    int c[N];
    int lowbit(int x) { return (x&-x); }
    void add(int x,int k) {
        ++x;
        for(;x<=n+1;x+=lowbit(x)) 
            c[x]+=k;
    }
    int ask(int x) {
        ++x; //第 0 步不好处理，这里直接 ++
        if(x==0) return 0;
        int res=0;
        for(;x;x-=lowbit(x)) 
            res+=c[x];
        return res;
    }
}bit[4];

/*
bit[0] 用来存 x 轴上该时间有多少区间最晚被修改为红色
bit[1] 用来存 y 轴上该时间有多少区间最早被修改为红色
bit[2] 用来存 x 轴上该时间有多少区间最晚被修改为白色
bit[3] 用来存 y 轴上该时间有多少区间最晚被修改为白色
*/

void modify(int y,int x,int c) {
    int mx=-1,mn=inf; //最后白，最先红
    if(y==1) {
        for(int j=x;j<=x+k-1;++j) {
            if(a[j].se==0) mx=std::max(mx,a[j].fi); //取白色的最后一个
            else mn=std::min(mn,a[j].fi); //取红色的第一个
        }
        if(mx<0) { //无白
            A+=c; //多了 c 个完整的红色区间
            bit[1].add(mn,c);//加入树状数组
            ans+=c*bit[2].ask(mn);//统计另一个轴最后一个白色小于该时间的个数加入答案
        }
        else { //有白
            bit[3].add(mx,c); //加入树状数组
            ans+=c*(bit[0].ask(n)-bit[0].ask(mx-1));//统计另一个轴最小的红色大于该事件的个数
        }
    }
    else { //同理，不在赘述
        for(int j=x;j<=x+k-1;++j) {
            if(b[j].se==0) mx=std::max(mx,b[j].fi); 
            else mn=std::min(mn,b[j].fi); 
        }
        if(mx<0) {
            B+=c;
            bit[0].add(mn,c);
            ans+=c*bit[3].ask(mn);
        }
        else {
            bit[2].add(mx,c);
            ans+=c*(bit[1].ask(n)-bit[1].ask(mx-1));
        }
    }
} 

signed main() {
    std::ios::sync_with_stdio(false);
    std::cin.tie(nullptr);

    std::cin>>n>>k;
    for(int i=1;i<=n;++i) 
        a[i]=b[i]={0,1};
    for(int i=1;i<=n-k+1;++i) 
        modify(0,i,1),modify(1,i,1);
    //刚开始都为红色，第 0 步
    for(int i=1;i<=n;++i) {
        int w,y,x;
        std::cin>>w>>y>>x;
        for(int j=std::max(x-k,1ll);j<=std::min(x,n-k+1ll);++j) //枚举起始点删除贡献
            modify(y,j,-1);
        if(y==1) a[x]={i,w}; //更新
        else b[x]={i,w};
        for(int j=std::max(x-k,1ll);j<=std::min(x,n-k+1ll);++j) //枚举起始点增加贡献
            modify(y,j,1);
        std::cout<<ans+1ll*A*B<<'\n';
    }

    return 0;
}
```
代码参考了 [@ty_mxzhn 的实现](https://www.luogu.com.cn/article/2xhsi8h3)

不开```long long```见祖宗。
:::
## 后记

其实细想这题思维并没有紫题的难度，倒是实现比较难。

若有问题可在下面提出。

~~留个赞吧~~
