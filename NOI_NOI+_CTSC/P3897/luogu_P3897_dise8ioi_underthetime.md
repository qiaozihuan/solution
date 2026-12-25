## 题意

> 给定二维平面上 $n$ 个点，现在在平面上放一个圆心 $(0,0)$ 半径为给定的 $R$ 的圆 $C$，你需要从 $n$ 个点中选出一个点集 $S$，使得 $S$ 中任意两点所在**直线**不与圆相交（保证没有两个点所在直线与圆相切），求你能选出最多多少个点。
>
> $n\le 2000$。

## 解法

首先，画一画图可以发现，对于点 $u$ 若我们画出它与 $C$ 的两条切线 $l_1,l_2$ 夹出的一个三角形区域，那么可以发现对于另外一个点 $v$ 它能和 $u$ 放在同一个集合里当且仅当 $v$ 不在 $u$ 的这个三角形区域里，**反过来 $\bold u$ 也不在 $\bold v$ 的三角形区域中**。考虑能不能把这种限制从平面变成更简洁的东西。

![](https://cdn.luogu.com.cn/upload/image_hosting/zbecb0mf.png)

如图，考虑三个点 $u,v_1,v_2$，红蓝绿的直线表示它们各自的切线。红蓝绿的曲线表示对应两个切点之间的劣弧。可以发现图中 $v_1$ 在 $u$ 的三角形区域外，而 $u$ 对应的弧与 $v$ 对应的弧满足**相交但不包含**；$v_2$ 在 $u$ 的三角形区域中，它的弧与 $u$ **不相交**，若考虑 $v_2$ 对应的优弧的话，它**完全包含 $\bold u$ 的弧。**于是可以发现：$u,v$ 能被一起选进 $S$ 里，当且仅当它们各自切点间的弧**相交但不包含**（容易发现对于每个点，不管选它的优弧还是劣弧都不影响它能不能和别人放一起）。那么一个点集 $S$ 合法当且仅当**其中所有点的弧的交集非空，并且弧之间没有包含关系**。

考虑选择圆上一点把圆断成直线，那么弧就变成了这条线上若干线段（如果 $u$ 的弧被断开了那么取 $u$ 的另一条弧即可），然后枚举点 $p$ 并钦定选择的线段必须覆盖 $p$，那么剩下的限制就是没有包含，换句话说就是将选中的线段按照左端点排序后，右端点单调不降。这就是最长上升子序列，可以 $O(n\log n)$ 解决。

唯一还有个问题就是怎么方便地表示一段弧。对于弧的一个端点，连接它和圆心，我们考虑用它与 $x$ 轴正方向的夹角描述它的位置。如图：

![](https://cdn.luogu.com.cn/upload/image_hosting/238t15je.png)

我们算出 $\alpha$（可以直接 `atan2(u.y,u.x)`）和 $\beta$（注意到 $u$ 与圆心的距离和圆的半径已知，可以直接 `acos` 算），然后计算 $\alpha\pm\beta$ 就得到那两个切点的位置。当然我们希望角度都在 $0\sim 2\pi$ 之中，超出这个范围了就加减 $2\pi$ 即可。

总时间复杂度 $O(n^2\log n)$。

```cpp
#include<bits/stdc++.h>
bool MemoryST;using namespace std;
typedef long long ll;
#define mk make_pair
#define open(x) freopen(#x".in","r",stdin),freopen(#x".out","w",stdout)
#define lowbit(x) ((x)&(-(x)))
#define lson l,mid,rt<<1
#define rson mid+1,r,rt<<1|1
#define BCNT __builtin_popcount
#define cost_time (1e3*clock()/CLOCKS_PER_SEC)<<"ms"
#define cost_space (abs(&MemoryST-&MemoryED)/1024.0/1024.0)<<"MB"
const int inf=0x3f3f3f3f;
const ll linf=1e18;
mt19937 rnd(random_device{}());
template<typename T>void chkmax(T&x,T y){x=max(x,y);}
template<typename T>void chkmin(T&x,T y){x=min(x,y);}
template<typename T>T abs(T x){return(x<0)?-x:x;}
const int maxn=2005;const double eps=1e-9,pi=acos(-1),pi2=pi*2;
int n,V;double R,val[maxn<<1];pair<double,double>a[maxn],seg[maxn];
pair<int,int>new_seg[maxn];int b[maxn<<1];
inline void add(int i,int x){for(;i;i-=lowbit(i))chkmax(b[i],x);}
inline int ask(int i){int res=0;for(;i<=V;i+=lowbit(i))chkmax(res,b[i]);return res;}
bool MemoryED;int main(){
    scanf("%d%lf",&n,&R);for(int i=1;i<=n;i++)scanf("%lf%lf",&a[i].first,&a[i].second);
    for(int i=1;i<=n;i++){
        auto[x,y]=a[i];double p=atan2(y,x),dis=sqrt(x*x+y*y),q=acos(R/dis);
        if(p<-eps)p+=pi2;
        seg[i].first=p-q,seg[i].second=p+q;
        if(seg[i].first<eps)seg[i].first+=pi2,swap(seg[i].first,seg[i].second);
        if(seg[i].second>pi2+eps)seg[i].second-=pi2,swap(seg[i].first,seg[i].second);
        val[++V]=seg[i].first,val[++V]=seg[i].second;
    }
    sort(val+1,val+V+1,[&](const double&x,const double&y){return x-y<-eps;});
    for(int i=1;i<=n;i++)new_seg[i].first=lower_bound(val+1,val+V+1,seg[i].first,[&](const double&x,const double&y){return x-y<-eps;})-val,new_seg[i].second=lower_bound(val+1,val+V+1,seg[i].second,[&](const double&x,const double&y){return x-y<-eps;})-val;
    sort(new_seg+1,new_seg+n+1);
    int all=0;for(int pos=1;pos<=V;pos++){
        memset(b,0,sizeof(b));int ans=0;for(int i=n;i;i--)if(new_seg[i].first<=pos&&pos<=new_seg[i].second){
            int cur=ask(new_seg[i].second+1)+1;chkmax(ans,cur),add(new_seg[i].second,cur);
        }chkmax(all,ans);
    }printf("%d\n",all);
    return 0;
}
```
