本文遵守 [CC BY 知识共享协议](https://creativecommons.org/licenses/by/4.0/)。

---

[题目传送门](https://www.luogu.com.cn/problem/P3081)

前置知识：李超线段树。

## 题目解法 Solution

由题目中“Bessie 不能降落在一条线段的右端点上”这句话，我们可以把每条线段看作区间 $[x1,x2)$。Bessie 经过空心点时会直接掉落至此时 $x$ 坐标中小于等于此时 $y$ 坐标的线段上。

:::align{center}
![](https://cdn.luogu.com.cn/upload/image_hosting/7g3bwpza.png)
:::

为了方便我们找到最大的满足条件的线段，我们想到可以把无法到达的线段剔除掉，然后使用李超线段树维护即可。

例如在样例中我们想要加入一条线段使 Bessie 从 $(7,7)$ 中掉下去时能走上去。容易发现若新加入的线段若其直线与 $x=5$ 的交点大于等于 $6$，那么其必然会与原线段相交，与题意相矛盾。故每当 Bessie 走到右端点 $x2_i$ 时与 $x=x2_i$ 相交的线段中交点 $y$ 坐标大于等于 $y2_i$ 的均需被剔除。

:::align{center}
![](https://cdn.luogu.com.cn/upload/image_hosting/damu3tz9.png)
:::

[Drink\_Assam](https://www.luogu.com.cn/user/1045961) 在[他的题解](https://www.luogu.com.cn/article/ouoz0t99)中给出了一个方法：

> $x2$ 随着时间推移必然是递增的，可以用指针 $p$ 记录 $[1,p]$ 的线段已经处理过，每次处理过直线 $x=x2_i$ 的线段，将第二类线段放入李超线段树，单点查最大值暴力维护 $i$ 即可。

于是这道题就这么做完了。

:::success[代码]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long double ldbl;
const int MAXN=1e5+5,MAXX=1e9+1;
struct line{
    int id;
    int l,r;
    ldbl k,b;
    line(int x1=0,ldbl y1=LLONG_MIN,int x2=0,ldbl y2=LLONG_MIN):id(0),l(x1),r(x2){
        if(x1==x2){
            k=0;
            b=max(y1,y2);
        }else{
            k=(y2-y1)/(x2-x1);
            b=y1-k*x1;
        }
        return ;
    }
    ldbl y(int x){return k*x+b;}
};
struct LiChaoSegmentTree{
    const ldbl eps=1e-9l;
    struct LiChaoSegNode{
        int ls,rs;
        int id;
        LiChaoSegNode(int ls=0,int rs=0,int id=0):ls(ls),rs(rs),id(id){}
    };
    int nodeCnt,lineCnt,len,root,res;
    vector<line> lines;
    vector<LiChaoSegNode> tr;
    LiChaoSegmentTree():nodeCnt(1),lineCnt(0),root(1),res(0){
        lines.emplace_back();
        tr.emplace_back();
        tr.emplace_back();
        return ;
    }
    bool cmp(int i,int j,int x){
        if(lines[i].y(x)-lines[j].y(x)>eps) return true;
        if(lines[j].y(x)-lines[i].y(x)>eps) return false;
        return i<j;
    }
    int newNode(){
        tr.emplace_back();
        return ++nodeCnt;
    }
    void update(int L,int R,int id,int l,int r,int & u){
        if(r<L||R<l) return ;
        if(u==0) u=newNode();
        if(L<=l&&r<=R){
            if(cmp(id,tr[u].id,l)&&cmp(id,tr[u].id,r)){
                tr[u].id=id;
                return ;
            }
            if(cmp(tr[u].id,id,l)&&cmp(tr[u].id,id,r)) return ;
            int mid=(l+r)/2;
            if(cmp(id,tr[u].id,mid)) swap(id,tr[u].id);
            if(cmp(id,tr[u].id,l)) update(L,R,id,l,mid,tr[u].ls);
            if(cmp(id,tr[u].id,r)) update(L,R,id,mid+1,r,tr[u].rs);
        }else{
            int mid=(l+r)/2;
            update(L,R,id,l,mid,tr[u].ls);
            update(L,R,id,mid+1,r,tr[u].rs);
        }
        return ;
    }
    void query(int x,int l,int r,int u){
        if(u==0||r<x||x<l) return ;
        if(cmp(tr[u].id,res,x)) res=tr[u].id;
        if(l==r) return ;
        int mid=(l+r)/2;
        query(x,l,mid,tr[u].ls);
        query(x,mid+1,r,tr[u].rs);
        return ;
    }
    // 调用接口
    void resize(int N,int LEN){
        len=LEN;
        tr.reserve(ceil(log2(len))*N);
        return ;
    }
    void insert(line l){
        lines.push_back(l);
        update(l.l,l.r,++lineCnt,1,len,root);
        return ;
    }
    int query(int x){
        res=0;
        query(x,1,len,root);
        return res;
    }
};
int n,p,ans;
line a[MAXN];
LiChaoSegmentTree tr;
int main(){
    tr.resize(MAXN,MAXX);
    scanf("%d",&n);
    for(int i=1;i<=n;i++){
        int x1,y1,x2,y2;
        scanf("%d%d%d%d",&x1,&y1,&x2,&y2);
        a[i]=line(x1,y1,x2,y2);
        a[i].l++;
        a[i].b-=a[i].k;
    }
    sort(a+2,a+n+1,[](line x,line y){return x.l<y.l;});
    for(int i=1;i<=n;i++) a[i].id=i;
    for(int i=1,p=2;i!=0;i=tr.lines[tr.query(a[i].r+1)].id){
        ans++;
        if(p<=i) p=i+1;
        while(p<=n&&a[i].r+1>=a[p].l){
            if(a[i].y(a[i].r+1)>=a[p].y(a[i].r+1)) tr.insert(a[p]);
            p++;
        }
    }
    printf("%d",ans);
    return 0;
}
```
:::

## 参考文献 Reference

- [题解：P4097 【模板】李超线段树 / \[HEOI2013\] Segment](https://www.luogu.com.cn/article/nt5yv6wd)

- [题解：P3081 \[USACO13MAR\] Hill Walk G](https://www.luogu.com.cn/article/ouoz0t99)
