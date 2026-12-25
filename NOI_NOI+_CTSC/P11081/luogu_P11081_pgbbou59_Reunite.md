这个题不观察一些性质肯定是没法做的，我们分析一下可能的最短路有几种情况，不考虑旋转异构的话只有下面三种：

![](https://cdn.luogu.com.cn/upload/image_hosting/5x9m2uai.png)

简单证明一下所有情况一定可以被规约为上面三种情况：

转化一下，记录每行每列最后一次清空的时间戳为 $h_i,c_i$，当前询问时间为 $tm$，要求深度为 $\le dep$，令 $las=tm-dep$，则 $(x,y)$ 能走当且仅当 $\max(h_x,c_y)\ge las$。若一个竖直线段能走 $(y,l,r)$ 能通过，则要满足 $\max(\min\{h_{[l,r]}\},c_y)\ge las$，横行线段类似。

> 引理 $1$：若两点间最短路长度恰为其曼哈顿距离，则一定有图 $B/C$ 的可行路径。
> 
>  任选一条两点间路径长度等于其曼哈顿距离的可行路径，显然是一个阶梯状物，把阶梯看成上述若干横竖线段拼接，考虑其 $\max$ 取到的是哪一个，不难发现任一个若取到了 $\min\{h/c_{[l,r]}\}$ 的，则可以在上一次折点处省掉一折；否则剩下全部取到 $h_x/c_y$，这个形成了贯穿整个图的若干横竖列，显然可以一步横折走到。

> 引理 $2$：若两点间最短路长度大于其曼哈顿距离，则一定有保证路径长度不变的情况下转化为图 $A$ 路径。
>
> 与上面证明类似地，考虑证明一个子结构，画出一个折三次的耳，满足长度大于曼哈顿距离，也是分上面的情况讨论，发现子结构要么有更短路径方案，要么可以规约为图 $A$，迭代规约一下即可证明。

那么我们已经把性质找到了，剩下的随便上点 ds 就好了吧，分六种情况讨论一下，应该都会。注意线段树二分的一些细节，不要写假了。

不知道为什么我写了这么长，复杂度 $O(q\log n)$，带 $6$ 倍常数。

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
using namespace std;

int n,m,q;
int x1,y1,x2,y2,dep,las;
int px[1000005];
int py[1000005];

struct Segtree{
	int it[1000005];
	int mn[4000005];
    int mx[4000005];
	inline void build(int u,int l,int r){
		if(l==r){it[l]=u;return ;}
		int mid=(l+r)>>1;
		build(u<<1,l,mid);
		build(u<<1|1,mid+1,r);
		return ;
	}
	inline void upd(int k,int x){
		int u=it[k];
		mn[u]=mx[u]=x;
		while(u>>=1){
            mn[u]=min(mn[u<<1],mn[u<<1|1]),
            mx[u]=max(mx[u<<1],mx[u<<1|1]);
        } 
		return ;
	}
	inline int qmn(int u,int l,int r,int L,int R){
		if(L<=l&&r<=R) return mn[u];
		int mid=(l+r)>>1,m=1e9;
		if(L<=mid) m=min(m,qmn(u<<1,l,mid,L,R));
		if(R>mid) m=min(m,qmn(u<<1|1,mid+1,r,L,R));
		return m;
	}
    inline int qmx(int u,int l,int r,int L,int R){
		if(L<=l&&r<=R) return mx[u];
		int mid=(l+r)>>1,m=0;
		if(L<=mid) m=max(m,qmx(u<<1,l,mid,L,R));
		if(R>mid) m=max(m,qmx(u<<1|1,mid+1,r,L,R));
		return m;
	}
    inline int Findlr(int u,int l,int r,int R){
        if(mx[u]<las) return 0;
        if(l==r) return l;
        int mid=(l+r)>>1;
        if(R<=mid) return Findlr(u<<1,l,mid,R);
        int x=Findlr(u<<1|1,mid+1,r,R);
        if(x) return x;
        else return Findlr(u<<1,l,mid,R);
    }
    inline int FindlR(int u,int l,int r,int R){
        if(mn[u]>=las) return 0;
        if(l==r) return l;
        int mid=(l+r)>>1;
        if(R<=mid) return FindlR(u<<1,l,mid,R);
        int x=FindlR(u<<1|1,mid+1,r,R);
        if(x) return x;
        return FindlR(u<<1,l,mid,R);
    }
    inline int Findrl(int u,int l,int r,int L){
        if(mx[u]<las) return 0;
        if(l==r) return l;
        int mid=(l+r)>>1;
        if(L>mid) return Findrl(u<<1|1,mid+1,r,L);
        int x=Findrl(u<<1,l,mid,L);
        if(x) return x;
        return Findrl(u<<1|1,mid+1,r,L);
    }
    inline int FindrL(int u,int l,int r,int L){
        if(mn[u]>=las) return 0;
        if(l==r) return l;
        int mid=(l+r)>>1;
        if(L>mid) return FindrL(u<<1|1,mid+1,r,L);
        int x=FindrL(u<<1,l,mid,L);
        if(x) return x;
        return FindrL(u<<1|1,mid+1,r,L);
    }
}t1,t2;

inline void in(int &n){
	n=0;
	char c=getchar();
	while(c<'0' || c>'9') c=getchar();
	while(c>='0'&&c<='9') n=n*10+c-'0',c=getchar();
	return ;
}

inline bool X(int x,int l,int r){
    if(t2.qmn(1,1,m,l,r)>=las) return true;
    if(px[x]>=las) return true;
    return false;
}

inline bool Y(int y,int l,int r){
    if(t1.qmn(1,1,n,l,r)>=las) return true;
    if(py[y]>=las) return true;
    return false;
}

inline int calc1(){
    int pos=0;
    if(X(min(x1,x2),min(y1,y2),max(y1,y2))) pos=min(x1,x2);
    pos=t1.Findlr(1,1,n,min(x1,x2));
    if(!pos) return 1e9;
    if(Y(y1,pos,x1)&&Y(y2,pos,x2)) return abs(y1-y2)+x1-pos+x2-pos;
    return 1e9;
}

inline int calc2(){
    int pos=0;
    if(X(max(x1,x2),min(y1,y2),max(y1,y2))) pos=max(x1,x2);
    pos=t1.Findrl(1,1,n,max(x1,x2));
    if(!pos) return 1e9;
    if(Y(y1,x1,pos)&&Y(y2,x2,pos)) return abs(y1-y2)+pos-x1+pos-x2;
    return 1e9;
}

inline int calc3(){
    int pos=0;
    if(Y(min(y1,y2),min(x1,x2),max(x1,x2))) pos=min(y1,y2);
    pos=t2.Findlr(1,1,m,min(y1,y2));
    if(!pos) return 1e9;
    if(X(x1,pos,y1)&&X(x2,pos,y2)) return abs(x1-x2)+y1-pos+y2-pos;
    return 1e9;
}

inline int calc4(){
    int pos=0;
    if(Y(max(y1,y2),min(x1,x2),max(x1,x2))) pos=max(y1,y2);
    pos=t2.Findrl(1,1,m,max(y1,y2));
    if(!pos) return 1e9;
    if(X(x1,y1,pos)&&X(x2,y2,pos)) return abs(x1-x2)+pos-y1+pos-y2;
    return 1e9;
}

inline int calc5(){
    int L=1e9,R=0,l,r,mid;
    if(y1>y2) swap(x1,x2),swap(y1,y2);
    if(px[x1]>=las) R=y2;
    else{
        R=t2.FindrL(1,1,m,y1)-1;
        if(R<y1) R=0;
        if(R>y2) R=y2;
    }
    if(px[x2]>=las) L=y1;
    else{
        L=t2.FindlR(1,1,m,y2)+1;
        if(L>y2) L=1e9;
        if(L<y1) L=y1;
    }
    if(L>R) return 1e9;
    if(t1.qmn(1,1,n,min(x1,x2),max(x1,x2))>=las||t2.qmx(1,1,m,L,R)>=las)
        return abs(x1-x2)+abs(y1-y2);
    return 1e9;
}

inline int calc6(){
    int L=1e9,R=0,l,r,mid;
    if(x1>x2) swap(x1,x2),swap(y1,y2);
    if(py[y1]>=las) R=x2;
    else{
        R=t1.FindrL(1,1,n,x1)-1;
        if(R<x1) R=0;
        if(R>x2) R=x2;
    }
    if(py[y2]>=las) L=x1;
    else{
        L=t1.FindlR(1,1,n,x2)+1;
        if(L>x2) L=1e9;
        if(L<x1) L=x1;
    }
    if(L>R) return 1e9;
    if(t2.qmn(1,1,m,min(y1,y2),max(y1,y2))>=las||t1.qmx(1,1,n,L,R)>=las)
        return abs(x1-x2)+abs(y1-y2);
    return 1e9;

}

int main(){
    // freopen("qwq.in","r",stdin);
    // freopen("qwq.out","w",stdout);
	in(n),in(m),in(q);
    t1.build(1,1,n);
    t2.build(1,1,m);
	for(int i=1;i<=q;i++){
		int op;
		in(op);
        if(op==1){
            int k;
            in(k);
            px[k]=i;
            t1.upd(k,i);
            continue;
        }
        if(op==2){
            int k;
            in(k);
            py[k]=i;
            t2.upd(k,i);
            continue;
        }
        in(x1),in(y1),in(x2),in(y2),in(dep);
        las=i-dep;
        int ans=min({calc1(),calc2(),calc3(),calc4(),calc5(),calc6()});
        printf("%d\n",ans==1e9?-1:ans);
	}

	return 0;
}
```
