[题目传送门](https://www.luogu.com.cn/problem/P4758)。

## 思路

发现 $n\le 10^5$，容易想到分块，对原序列分块，对于求解一个点 $i$ 的答案，遍历后面的点 $j$，散块暴力叉积判断，现在问题是如何求解整块的答案。

事实上我们并不需要求解整块的答案，我们只需判断这个整块是否存在一个点使得该点 $j$ 在射线 $P_iP_{i+1}$ 上，如果存在，就暴力遍历该块，然后退出。不妨对整块建上凸壳，没在凸壳上的点一定没有在凸壳上的点优，每次在整块中二分斜率找出最后一个斜率小于等于 $P_iP_{i+1}$ 斜率的线，判断其右端点是否在射线 $P_iP_{i+1}$ 上方，如果这个点都不在上方的话，那么后面的点更不可能在上方了。

时间复杂度 $\mathcal O(n\sqrt{n\log n})$，由于每个块是互不影响的，这种性质不难想到把分块换成线段树，时间复杂度 $\mathcal O(n\log^2 n)$。

下面是分块代码：


```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;

const int Maxn=1e5+7,B=350;
int T,n;
int L[B],R[B],bl,pos[Maxn];

struct point{
	int x,y;
	point(int x=0,int y=0):x(x),y(y){}
	inline point operator -(const point a){return point(x-a.x,y-a.y);} 
	inline ll operator *(const point a){return 1ll*x*a.y-1ll*y*a.x;};
}a[Maxn],vec[B][B]; 
inline ll multi(point p1,point p2,point p0){return (p1-p0)*(p2-p0);}

point stk[Maxn];
inline void solve(int ql,int qr,int bel){
    int top=0;
    for(int i=ql;i<=qr;i++) pos[i]=bel;
    for(int i=ql;i<=qr;i++){
        while(top>1 and 1ll*(stk[top].y-stk[top-1].y)*(a[i].x-stk[top].x)<=
                        1ll*(a[i].y-stk[top].y)*(stk[top].x-stk[top-1].x)) top--;
        stk[++top]=a[i];
    }
    for(int i=1;i<=top;i++) vec[bel][i]=stk[i]; vec[bel][0].x=top;
}

inline bool check(int i,int p){
    int l=2,r=vec[i][0].x,ret=1;
    while(l<=r){
        int mid=l+r>>1;
        if(1ll*(vec[i][mid].y-vec[i][mid-1].y)*(a[p+1].x-a[p].x)>=
           1ll*(a[p+1].y-a[p].y)*(vec[i][mid].x-vec[i][mid-1].x)) l=mid+1,ret=mid;
           else r=mid-1;
    }
    return multi(a[p+1],vec[i][ret],a[p])>0;
}
inline int doit(int l,int r,int p){
    for(int i=l;i<=r;i++) if(multi(a[p+1],a[i],a[p])>0) return i-1;
    return 0;
}
inline int work(int ql,int qr,int p){
    int wl=pos[ql],wr=pos[qr];
    if(wl==wr) return doit(ql,qr,p);
    if(doit(ql,R[wl],p)) return doit(ql,R[wl],p);
    for(int i=wl+1;i<wr;i++) if(check(i,p)) return doit(L[i],R[i],p);
    return doit(L[wr],qr,p);
}

int main(){
    scanf("%d",&T);
    while(T--){
        scanf("%d",&n); bl=sqrt(n);
        for(int i=1;i<=n;i++) scanf("%d%d",&a[i].x,&a[i].y);
        for(int i=1;i<=bl;i++) L[i]=R[i-1]+1,R[i]=i*bl;
        if(R[bl]<=n) R[++bl]=n,L[bl]=R[bl-1]+1;
        for(int i=1;i<=bl;i++) solve(L[i],R[i],i);

        for(int i=1;i<n-1;i++) printf("%d ",work(i+2,n,i));
        puts("0");
    }

    return 0;
}
```
