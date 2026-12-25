用扫描线还是很简单的，~~感觉输入最难~~。

既然题目说了多边形只有包含和不包含，且边都平行于坐标轴，那么完全可以用扫描线（不会？先去把[板子](https://www.luogu.com.cn/problem/P5490)刷了）处理：存储每一条竖线，离散化，从左到右扫，入边加一，出边减一。每处理一条边直接用全局最大值更新答案，非常省事连计算都不用。

然后是输入的问题：从 $x_3$ 开始枚举，每次下标加 $2$，那么这个横坐标对应的竖线就是从 $(x_i,x_{i-1})$ 到 $(x_i,x_{i+1})$，接着根据 $x_{i-1}$ 和 $x_{i+1}$ 的大小关系判断是入边还是出边。最后特殊处理 $x_1$ 即可。

同时由于这道题不是算面积而是算覆盖，那么就不需要像计算面积时那样把线段树的点转化为格子（还需要注意边界问题，细节一堆），而是直接把线段树的点对应到坐标轴，正常区间加减，根本不用关心边界问题。

~~综上，我认为这题比模板题简单，只要你想到扫描线（不难想到吧）。~~
```cpp
#include <bits/stdc++.h>
#define N 40001
#define ls k<<1
#define rs (k<<1)|1
using namespace std;
struct Line{
    int x,y,y2,p;
    bool operator<(const Line &b)const{return x<b.x;}
}a[N];
int n,k,cnt,tot,ans;
int x[N],b[N];
int tag[N<<2],mx[N<<2];
void pushdown(int k){
    if (!tag[k])return;
    mx[ls]+=tag[k],mx[rs]+=tag[k];
    tag[ls]+=tag[k],tag[rs]+=tag[k];
    tag[k]=0;
}
void pushup(int k){mx[k]=max(mx[ls],mx[rs]);}
void add(int l,int r,int k,int x,int y,int p){
    if (x<=l&&r<=y){
        mx[k]+=p,tag[k]+=p;
        return;
    }
    pushdown(k);
    int mid=(l+r)>>1;
    if (x<=mid)add(l,mid,ls,x,y,p);
    if (y>mid)add(mid+1,r,rs,x,y,p);
    pushup(k);
}
//正常扫描线处理
int main(){
    cin>>n;
    while (n--){
        cin>>k;
        for (int i=1;i<=k;i++)cin>>x[i];
        for (int i=3;i<k;i+=2)
            a[++cnt]={x[i],x[i-1],x[i+1],(x[i-1]>x[i+1]?1:-1)}, \
            b[++tot]=x[i-1],b[++tot]=x[i+1];
        a[++cnt]={x[1],x[2],x[k],(x[2]<x[k]?1:-1)};
        b[++tot]=x[2],b[++tot]=x[k];
    }
    //存竖线+离散化
    sort(b+1,b+tot+1);
    tot=unique(b+1,b+tot+1)-b-1;
    sort(a+1,a+cnt+1);ans=0;
    for (int i=1;i<=cnt;i++){
        int l=lower_bound(b+1,b+tot+1,a[i].y)-b;
        int r=lower_bound(b+1,b+tot+1,a[i].y2)-b;
        if (l>r)swap(l,r);//注意纵坐标大小顺序可能是反的
        add(1,tot,1,l,r,a[i].p);
        ans=max(ans,mx[1]);//用全局最大值更新答案
    }
    cout<<ans<<endl;
    return 0;
}
```
