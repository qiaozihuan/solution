## 前言

这个题，紫在哪了。

感觉只要对线段树标记的复合有一点理解都能随便爆切吧。

## Solution

搞出来基本操作，顺时针转 $90$ 度。

显然转 $180$ 和 $270$ 就多转几次就行了。

---

先考虑绕原点转的情况。不用画图，直接考虑复数 $z=x+yi$：

$$
-i(x+yi) = y - xi
$$

所以 $(x,y)\overset{(0,0)}{\rightarrow} (y,-x)$。

---

然后考虑绕 $(x_0,y_0)$ 旋转的情况。

我们把 $(x_0,y_0)$ 这个坐标减回去，变成绕原点转之后再加回来，可以得到：

$$
-i(x+yi-x_0-y_0i)+x_0+y_0i=y+x_0-y_0 + (-x+x_0+y_0)i
$$

其实上面这一坨不需要能直接看懂。

反正有 $(x,y)\overset{(x_0,y_0)}{\rightarrow} (y+x_0-y_0,-x+x_0+y_0)$ 就对了。

---

然后分解一下，注意到我们要维护三种操作：

- 交换 $x_i$ 和 $y_i$。
- 对 $x_i$ 取相反数。
- 对 $x_i$ 加上数 $d_x$。

后两种操作省略 $y_i$。

然后直接设计线段树来维护就行了。

## Code

感觉写代码反而是最简单的一步。

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
#define uint unsigned int
#define ulong unsigned long
using namespace std;

struct lazytag{
    long long x_add,y_add;
    bool x_flip,y_flip;
    bool swaped;

    lazytag(long long _x_add=0,long long _y_add=0,bool _x_flip=false,bool _y_flip=false,bool _swaped=false):
        x_add(_x_add),y_add(_y_add),x_flip(_x_flip),y_flip(_y_flip),swaped(_swaped){}

    lazytag &operator+=(lazytag z){
        if(z.swaped) swap(x_add,y_add),swap(x_flip,y_flip),swaped^=1;

        if(z.x_flip) x_add=-x_add,x_flip^=1;
        x_add+=z.x_add;
        
        if(z.y_flip) y_add=-y_add,y_flip^=1;
        y_add+=z.y_add;

        return *this;
    }
};

struct info{
    long long x_min,x_max;
    long long y_min,y_max;

    info(long long _x_min=0,long long _x_max=0,long long _y_min=0,long long _y_max=0):
        x_min(_x_min),x_max(_x_max),y_min(_y_min),y_max(_y_max){}

    friend info operator+(info x,info y){
        info z;
        z.x_min=min(x.x_min,y.x_min);
        z.x_max=max(x.x_max,y.x_max);
        z.y_min=min(x.y_min,y.y_min);
        z.y_max=max(x.y_max,y.y_max);
        return z;
    }

    void update(lazytag lz){
        if(lz.swaped) swap(x_min,y_min),swap(x_max,y_max);

        if(lz.x_flip) swap(x_min,x_max),x_min=-x_min,x_max=-x_max;
        x_min+=lz.x_add,x_max+=lz.x_add;

        if(lz.y_flip) swap(y_min,y_max),y_min=-y_min,y_max=-y_max;
        y_min+=lz.y_add,y_max+=lz.y_add;
    }
};

class segmenttree{
    private:
        struct node{
            info v;
            lazytag lz;
        }t[800010];
    
    public:
        void pushup(int p){
            t[p].v=(t[p<<1].v+t[p<<1|1].v);
        }

        void build(int l,int r,long long *x,long long *y,int p=1){
            t[p].v={},t[p].lz={};
            if(l==r) return t[p].v={x[l],x[l],y[l],y[l]},void();
            int mid=(l+r)>>1;
            build(l,mid,x,y,p<<1),build(mid+1,r,x,y,p<<1|1);
            pushup(p);
        }

        void update(int p,lazytag lz){
            t[p].v.update(lz);
            t[p].lz+=lz;
        }

        void pushdown(int p){
            update(p<<1,t[p].lz);
            update(p<<1|1,t[p].lz);
            t[p].lz={};
        }

        void modify_swaped(int l,int r,int nowl,int nowr,int p=1){
            if(l<=nowl&&nowr<=r) return update(p,{0,0,false,false,true});
            int mid=(nowl+nowr)>>1;
            pushdown(p);
            if(l<=mid) modify_swaped(l,r,nowl,mid,p<<1);
            if(r>mid) modify_swaped(l,r,mid+1,nowr,p<<1|1);
            pushup(p);
        }

        void modify(int l,int r,lazytag lz,int nowl,int nowr,int p=1){
            if(l<=nowl&&nowr<=r) return update(p,lz);
            int mid=(nowl+nowr)>>1;
            pushdown(p);
            if(l<=mid) modify(l,r,lz,nowl,mid,p<<1);
            if(r>mid) modify(l,r,lz,mid+1,nowr,p<<1|1);
            pushup(p);
        }

        long long query(){
            return (t[1].v.x_max-t[1].v.x_min)*(t[1].v.y_max-t[1].v.y_min);
        }
}segt;

int n,m;
long long X[200010],Y[200010];

void rotate(int l,int r,long long x,long long y){
    segt.modify_swaped(l,r,1,n);
    segt.modify(l,r,{x-y,x+y,false,true,false},1,n);
}

int main(){
    cin.tie(0)->sync_with_stdio(false);
    
    cin>>n>>m;
    for(int i=1;i<=n;i++) cin>>X[i]>>Y[i];
    segt.build(1,n,X,Y);

    while(m--){
        int l,r,v;long long x,y;cin>>l>>r>>x>>y>>v;

        if(v>=90) rotate(l,r,x,y);
        if(v>=180) rotate(l,r,x,y);
        if(v>=270) rotate(l,r,x,y);

        cout<<segt.query()<<"\n";
    }
    
    # ifdef KarmaticEnding
    cerr<<"\n\033[1;38;2;234;200;225mUsed time: "<<clock()*1.0/CLOCKS_PER_SEC<<"s.\033[0m\n";
    # endif
    return 0;
}
```
:::
