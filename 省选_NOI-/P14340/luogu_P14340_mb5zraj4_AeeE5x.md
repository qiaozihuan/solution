## 前言

怎么 $O(nq)$ 能过的。

所以我来水个社贡。

## Description

> 平面上给定 $n$ 个点 $(x,y)$，有 $q$ 次询问，每次询问给定 $a,b,c$，求同时满足 $x\ge a$、$y\ge b$、$x+y\ge c$ 三个条件的点的个数。

## Solution 1

将每个点 $(x,y)$ 写成 $(x,y,x+y)$ 的形式，询问写成 $(a,b,c)$ 的形式，原问题转化为三维偏序问题。

离散化后使用 CDQ 分治或树套树等数据结构即可。

时间复杂度 $O(n\log^2 n)$。

## Code 1

:::info[代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3f
using namespace std;

struct node{
    int x,y,z;
    int qid;
}a[200010];
int cnt;

class BinaryIndexTree{
    private:
        int n;
        vector<int> v;

    public:
        BinaryIndexTree(int _n=0):n(_n),v(_n+1,0){}
        void reset(int _n=0){*this=BinaryIndexTree(_n);}

        void modify(int x,int w){while(x<=n) v[x]+=w,x+=(x&-x);}
        int query(int x){
            int res=0;
            while(x) res+=v[x],x-=(x&-x);
            return res;
        }
        int query(int l,int r){return query(r)-query(l-1);}
}bit;

int n,q;

namespace lsh{
    vector<int> vec;
    
    void insert(int x){vec.push_back(x);}
    void calc(){sort(vec.begin(),vec.end()),vec.erase(unique(vec.begin(),vec.end()),vec.end());}
    int getid(int x){return lower_bound(vec.begin(),vec.end(),x)-vec.begin()+1;}
}
int vmax;

int Ans[100010];

void solve(int l,int r){
    if(l==r) return;
    int mid=(l+r)>>1;
    solve(l,mid),solve(mid+1,r);

    int p=l;
    for(int i=mid+1;i<=r;i++){
        while(p<=mid&&a[p].y>=a[i].y){if(!a[p].qid) bit.modify(a[p].z,1);p++;}
        if(a[i].qid) Ans[a[i].qid]+=bit.query(a[i].z,vmax);
    }
    for(int i=l;i<p;i++) if(!a[i].qid) bit.modify(a[i].z,-1);

    inplace_merge(a+l,a+mid+1,a+r+1,[&](node x,node y){
        if(x.y!=y.y) return x.y>y.y;
        if(x.z!=y.z) return x.z>y.z;
        return x.qid<y.qid;
    });
}


int main(){
    cin.tie(0)->sync_with_stdio(false);
    
    cin>>n>>q;
    for(int i=1;i<=n;i++){
        int x,y;cin>>x>>y;
        a[++cnt]={x,y,x+y,0};
        lsh::insert(x);
        lsh::insert(y);
        lsh::insert(x+y);
    }
    for(int i=1;i<=q;i++){
        int x,y,z;cin>>x>>y>>z;
        a[++cnt]={x,y,z,i};
        lsh::insert(x);
        lsh::insert(y);
        lsh::insert(z);
    }
    lsh::calc();

    for(int i=1;i<=cnt;i++){
        a[i].x=lsh::getid(a[i].x);
        a[i].y=lsh::getid(a[i].y);
        a[i].z=lsh::getid(a[i].z);
    }
    vmax=lsh::vec.size();

    bit.reset(vmax+1);

    sort(a+1,a+1+cnt,[&](node x,node y){
        if(x.x!=y.x) return x.x>y.x;
        if(x.y!=y.y) return x.y>y.y;
        if(x.z!=y.z) return x.z>y.z;
        return x.qid<y.qid;
    });

    solve(1,cnt);
    for(int i=1;i<=q;i++) cout<<Ans[i]<<"\n";
    
    # ifdef TakanashiHoshino
    cerr<<"\nUsed time: "<<clock()*1.0/CLOCKS_PER_SEC<<"s.\n";
    # endif
    return 0;
}
```
:::

## Solution 2

我们把询问的限制画到坐标系上。

![](https://cdn.luogu.com.cn/upload/image_hosting/0n54fjkc.png)

转化一下等于右上角矩形的答案减去三角形 $GEH$ 的答案。

![](https://cdn.luogu.com.cn/upload/image_hosting/ktgs4kos.png)

上面那个三角形再拆成这张图里面的三角形 $ABC$ 加三角形 $DEF$ 加左下角矩形减三角形 $COF$。

然后你发现这是四个二维数点问题，处理一下细节就可以去掉一个 $\log $。

时间复杂度 $O(n\log n)$，带五倍常数。

代码懒得写了就不放了。
