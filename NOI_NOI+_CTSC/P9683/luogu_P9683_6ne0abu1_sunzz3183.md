# P9683 A Certain Forbidden Index 题解

## 题意

交互题

给定一个 $k$，对于一个长度为 $2^k$ 的序列建立一棵线段树。

有一个节点被标记了，现在你需要通过区间询问找到这个节点。

询问方法：像线段树一样，询问的是有返回值的的节点，返回有没有被标记的节点，比如：

当 $k=2$ 时，$[1,1]$ 被标记，询问 $[1,3]$ 即询问节点 $[1,2],[3,3]$ 返回值为 $0$，询问 $[1,1]$ 返回值为 $0$。

## 分析

首先 $[1,2^k]$ 不用询问，把下面的都询问完答案如果没有标记，答案显然是 $[1,2^k]$。

显然一次询问能询问的节点个数最多，且每次询问不重复是最优的。

假设一次询问返回 $1$ ，那么可以通过二分来 $\log$ 次找到答案，如下：

```cpp
inline pair<int,int> Getans(){
    int l=0,r=vt.size()-1;
    while(l<r){
        int mid=(l+r)>>1;
        if(query(vt[l].first,vt[mid].second))r=mid;
        else l=mid+1;
    }
    return vt[l];
}
```

然后考虑如何使节点个数最多，容易想到是找到一段区间节点长度构成为这样：

$$2^i,2^{i-1},2^{i-2},\dots,1$$

然后对着 $2^4$ 手模一下，可以得到这样一张图（每种颜色代表一种询问）：

![](https://cdn.jsdelivr.net/gh/sunzz3183/szzphoto@img/img/202312011550269.png)

注意，图中一些相邻询问可以连接起来，比如图中粉色，灰色等部分。

然后观察规律，发现每一段的特点是：

1. 若不是连接起来的询问，最大的点一定是最左或最右，可以通过递推求得每一个节点的左右端点，且最大点的层数如果是 $i$，那么询问遍历到的点的个数一定是 $k+1-i$。

2. 若是连接起来的，可以分别考虑两个相邻的最大点，转化为特点 $1$，点个数为 $2(k+1-i)$。

但是还有个问题。

发现找到区间进行二分的时候，节点个数少的区间二分次数一定会更少（废话。

那么会产生什么影响呢？假设我们把所有区间都询问，最后的询问是节点个数最多的，那么就会比最后的询问是节点个数最少的多出近一个 $\log$，所以我们要将每次询问的节点个数从大到小排序后排序（也可以通过特定的顺序询问）。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
int query(int, int);
int nnn,kkk;
pair<int,int>ans;
vector<pair<int,int> >vt;
inline void lft(int l,int r,int len){
    vt.push_back({l,r});
    if(len==1)return;
    r=l-1;len>>=1;l=r-len+1;
    lft(l,r,len);
    return;
}
inline void rght(int l,int r,int len){
    vt.push_back({l,r});
    if(len==1)return;
    l=r+1;len>>=1;r=l+len-1;
    rght(l,r,len);
    return;
}
inline pair<int,int> Getans(){
    int l=0,r=vt.size()-1;
    while(l<r){
        int mid=(l+r)>>1;
        if(query(vt[l].first,vt[mid].second))r=mid;
        else l=mid+1;
    }
    return vt[l];
}
struct node{
    int l,r,d,cnt,id;
};
vector<node>num;
inline void Main(){
    for(int d=1ll<<(kkk-1),i=kkk;d;i--,d>>=1){
        num.push_back({1,d,d,i,1});
        num.push_back({nnn-d+1,nnn,d,i,2});
        for(int l=d*3+1,r=5*d;r<=nnn;l+=d*4,r+=d*4)
            num.push_back({l,r,d,i<<1,3});
    }
    sort(num.begin(),num.end(),[](node x,node y){return x.cnt>y.cnt;});
    return;
}
pair<int,int> solve(int k){
    num.clear();
    kkk=k;
    nnn=1ll<<k;
    Main();
    for(node i:num){
        if(i.id==3){
            int mid=(i.l+i.r)>>1;
            vt.clear();
            lft(i.l,mid,i.d);reverse(vt.begin(),vt.end());
            rght(mid+1,i.r,i.d);
            if(query(vt[0].first,vt.back().second))return Getans();
        }
        else if(i.id==1){
            vt.clear();
            rght(i.l,i.r,i.d);
            if(query(vt[0].first,vt.back().second))return Getans();
        }
        else if(i.id==2){
            vt.clear();
            lft(i.l,i.r,i.d);reverse(vt.begin(),vt.end());
            if(query(vt[0].first,vt.back().second))return Getans();
        }
    }
    return {1,nnn};
}
```
