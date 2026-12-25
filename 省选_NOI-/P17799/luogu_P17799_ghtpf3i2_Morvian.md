## 题解：P17799 [CXOI R7-C] 晴天
感觉思路是简单的，但是实现有点猎奇？可能是我太菜了。
### 题意
一个括号序列，对于 $i$，$j$ 两个点，它们可以互相跳过去当且仅当 $i$ 到 $j$ 的字串是一个合法的括号序列。  
你要支持一下两个操作：
1. 将区间的括号反转。
2. 询问 $x$ 到 $y$ 的最小跳的次数，不能到达输出 $-1$。

### 思路
这种题我们先观察样，发现这整个序列是不是可以划分成若干个完整的括号序列，就是这样的，比如 `(()())()()` 可以划分成 `(()())` 和 `()` 还有 `()`，然后我初步思考发现如果两个点要互达，要么在同一个块内，要么在不同块的边界且不相邻，然后对于块内变成子任务。  
但是这样说其实不太准确，然后提炼发现，其实就是说它们必须在同一层次，向内嵌套括号层次就增加，不同层次是不可达的。  

这样就判断好无解的情况了，那如何处理次数呢，靠瞪眼法观察样例输出发现，最大只有 $3$，那么大胆猜测答案有上界且为 $3$，这个是好证的。  
首先它们肯定在同层次，然后如果是一个左括号一个右括号，假如左括号在左边，那么可以直接跳过去，答案为 $1$，否则，左括号可以先跳到右边的右括号，再跳到目标右括号左边的左括号，最后再跳到目标右括号，总共三次。如果是相同的括号，那么就可以先跳到目标括号的右边的对应括号再跳到目标括号，总计两次。如下图：  
![](https://cdn.luogu.com.cn/upload/image_hosting/2rkyo047.webp)

现在我们想想要维护些什么，我开始觉得线段树不太好维护，发现平衡树可做，搞了半天发现线段树又可以做了，又回去写线段树了，~~菜菜~~。  
我们用线段树维护前缀和，记左括号贡献为 $1$，右括号为 $-1$。我们考虑反转的本质是什么，记 $pre_{x-1} = vx$，$pre_j = vy$，当 $i \in [x,y]$时，$pre'_i = vx - (pre_i - vx) = 2 \times vx - pre_i$，而这个时候区间的值从 $vy - vx$ 变成了 $vx - vy$，少了 $2 \times (vy - vx)$，所以后面的前缀和减掉这个即可，这样操作一就做完了。  

考虑查询，我们要判断它们在不在同一层次，本质上就是判断前缀和是不是一样的，但是这里要注意的是，左括号会加上一，所以层次是 $i-1$ 的前缀和，而右括号就是它本身，所以你查询一下前一个和当前的取最小值即可。  
然后就是看左括号的右边有没有前缀和比他小的，如果没有的话那一次都跳不了自然不可达，右括号同理看左边，最后再判断两个括号中间有没有前缀和比当前前缀和还小的，如果有说明它需要跳出当前层次到更低的层次，这是不合法的。  
具体边界实现看代码吧。
### Code
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=2e5+5;

int n,q;
int pre[N];
string s;
struct node{
    int l,r;
    int minn,maxx;//因为有反转，那时候的最小值会变成最大值，所以还要记录一下最大值
    int mul,add;
}tree[N*4];

namespace Flower{
    inline int read(){
        int x=0,f=1;char c=getchar();
        while (c<'0'||c>'9') {if (c=='-') f=-1;c=getchar();}
        while (c>='0'&&c<='9') {x=x*10+c-'0';c=getchar();}
        return x*f;
    }
    
    inline void write(int x){
        if (x<0){putchar('-');x=-x;}
        if (x>9) write(x/10);
        putchar(x%10+'0');
        return ;
    }
}using namespace Flower;

inline void pushup(int now){
    tree[now].minn=min(tree[now<<1].minn,tree[now<<1|1].minn);
    tree[now].maxx=max(tree[now<<1].maxx,tree[now<<1|1].maxx);
}

inline void build(int now,int l,int r){
    tree[now].l=l;
    tree[now].r=r;
    tree[now].mul=1;
    tree[now].add=0;
    if (l==r){
        tree[now].minn=pre[l];
        tree[now].maxx=pre[l];
        return ;
    }
    int mid=(l+r)>>1;
    build(now<<1,l,mid);
    build(now<<1|1,mid+1,r);
    pushup(now);
}

inline void change(int now,int k,int b){
    int minx=tree[now].minn,maxn=tree[now].maxx;
    if (k==1){
        tree[now].minn+=b;
        tree[now].maxx+=b;
    }
    else{
        tree[now].minn=-maxn+b;
        tree[now].maxx=-minx+b;
    }
    tree[now].mul*=k;
    tree[now].add=k*tree[now].add+b;
}

inline void pushdown(int now){
    if (tree[now].mul==1&&!tree[now].add)
        return ;
    change(now<<1,tree[now].mul,tree[now].add);
    change(now<<1|1,tree[now].mul,tree[now].add);
    tree[now].mul=1;
    tree[now].add=0;
}

inline void update(int now,int l,int r,int k,int b){
    if (tree[now].l>=l&&tree[now].r<=r){
        change(now,k,b);
        return ;
    }
    pushdown(now);
    int mid=(tree[now].l+tree[now].r)>>1;
    if (l<=mid)
        update(now<<1,l,r,k,b);
    if (r>mid)
        update(now<<1|1,l,r,k,b);
    pushup(now);
}

inline int query1(int now,int x){
    if (tree[now].l==tree[now].r)
        return tree[now].minn;
    pushdown(now);
    int mid=(tree[now].l+tree[now].r)>>1;
    if (x<=mid)
        return query1(now<<1,x);
    else
        return query1(now<<1|1,x);
}

inline int query2(int now,int l,int r){
    if (tree[now].l>=l&&tree[now].r<=r)
        return tree[now].minn;
    pushdown(now);
    int res=1e9;
    int mid=(tree[now].l+tree[now].r)>>1;
    if (l<=mid)
        res=min(res,query2(now<<1,l,r));
    if (r>mid)
        res=min(res,query2(now<<1|1,l,r));
    return res;
}

int main(){
    n=read(),q=read();
    cin >>s;
    s=' '+s;
    pre[0]=0;
    for (int i=1;i<=n;i++)
        pre[i]=pre[i-1]+(s[i]=='('?1:-1);
    build(1,0,n);
    while (q--){
        int opt=read();
        if (opt==1){
            int l=read(),r=read();
            int lx=query1(1,l-1);
            int rx=query1(1,r);
            update(1,l,r,-1,2*lx);
            if (r<n)
                update(1,r+1,n,1,2*(lx-rx));
        }
        else{
            int x=read(),y=read();
            if (x==y){
                puts("0");
                continue;
            }
            int x1=query1(1,x-1);
            int x2=query1(1,x);
            int y1=query1(1,y-1);
            int y2=query1(1,y);
            int lowx=min(x1,x2);
            int lowy=min(y1,y2);
            int optx=(x1<x2);//如果 x1<x2 ：左括号，否则右括号
            int opty=(y1<y2);
            //cout <<"check:: "<<x1<<" "<<x2<<" "<<y1<<" "<<y2<<endl;
            if (lowx!=lowy){//不同层次
                puts("-1");
                continue;
            }
            //cout <<"check:: "<<111<<endl;
            bool flag=0;
            if (optx){
                if (query2(1,x,n)>x1)//没法往右跳
                    flag=1;
            }
            else{
                if (query2(1,0,x-1)>x2)//没法往左跳
                    flag=1;
            }
            if (opty){
                if (query2(1,y,n)>y1)
                    flag=1;
            }
            else{
                if (query2(1,0,y-1)>y2)
                    flag=1;
            }
            if (flag){
                puts("-1");
                continue;
            }
            int px=(optx?x-1:x);
            int py=(opty?y-1:y);
            flag=0;
            if (px>py)
                swap(px,py),flag=1;
            if (query2(1,px,py)<lowx){//需要跳到更小的层次
                puts("-1");
                continue;
            }
            //cout <<"check:: "<<px<<" "<<py<<" "<<optx<<" "<<opty<<" "<<flag<<endl;
            if (optx==opty)
                puts("2");
            else{
                int ll=optx?x:y;
                int rr=optx?y:x;
                if (ll<rr)
                    puts("1");
                else
                    puts("3");
            }
        }
    }
    return 0;
}
//Love Flower
//死亡不是終點 遺忘才是
```
