## 题意

给定 $n$ 个平面上的矩形，求这些矩形中被至少一个其他矩形包含的矩形数量。

$n\le 2\times 10^5$，坐标范围  $1\sim 2\times 10^6$，同一个 $x$ 或 $y$ 坐标不会重复出现。

## 题解

第一眼离散化后四维偏序，但是 $O(n\log^3n)$ 看着就不大能过。注意到不同于经典四维偏序，我们不关心这个包含与被包含的对数，只关心对于第 $i$ 个矩形是否出现一个包含它的矩形。

将所有矩形按照左边界的 $x$ 坐标从小到大排序后，第 $i$ 矩形合法的判定条件就是：在这之前，存在一个矩形 $j$ 使得 $j$ 的左边界线段放在数轴上严格包含 $i$ 的左边界线段，且 $j$ 的右边界的 $x$ 坐标大于 $i$ 的右边界。相当于维护一个平面，支持单点插入、询问一个矩形最大值。

那就会做了呀，cdq 分治即可。时间复杂度 $O(n\log^2n)$。[关于 cdq 分治的模板题。](https://www.luogu.com.cn/problem/P3810)

```cpp
#include<bits/stdc++.h>
using namespace std;
bool MemoryST;const int maxn=2e5+5,V=4e5;
struct Table{
    int val[maxn<<1],tot;void apd(int x){val[++tot]=x;}
    void work(){sort(val+1,val+tot+1),tot=unique(val+1,val+tot+1)-val-1;}
    void upd(int &x){x=lower_bound(val+1,val+tot+1,x)-val;}
}xpos,ypos;
int n;struct sqr{
    pair<int,int>x,y;int id;
    bool operator<(const sqr&oth)const{return x.first<oth.x.first;}
}a[maxn];int b[maxn<<1];bitset<maxn>ans;
#define lowbit(x) ((x)&(-(x)))
vector<int>rec;void add(int i,int x){for(rec.push_back(i);i;i-=lowbit(i))b[i]=max(b[i],x);}
int ask(int i){int res=0;for(;i<=V;i+=lowbit(i))res=max(res,b[i]);return res;}
void clr(){for(int j:rec)for(int i=j;i;i-=lowbit(i))b[i]=0;rec.clear();}
struct info{
    int x,y,qid,val;
    info(){x=y=qid=val=0;}info(int a,int b,int c,int d){x=a,y=b,qid=c,val=d;}
    bool operator<(const info&oth)const{return x==oth.x?qid<oth.qid:x<oth.x;}
}que[maxn];int cnt;
void solve(int l,int r){
    if(l==r)return;
    int mid=(l+r)>>1;solve(l,mid),solve(mid+1,r),cnt=0;
    for(int i=l;i<=mid;i++)que[++cnt]=info(a[i].y.first,a[i].y.second,0,a[i].x.second);
    for(int i=mid+1;i<=r;i++)if(!ans[a[i].id])que[++cnt]=info(a[i].y.first,a[i].y.second,a[i].id,a[i].x.second);
    sort(que+1,que+cnt+1),clr();
    for(int i=1;i<=cnt;i++){
        auto[x,y,qid,val]=que[i];
        if(qid)ans[qid]=ask(y)>=val;
        else add(y,val);
    }
}
#define cost_space (abs(&MemoryST-&MemoryED)/1024.0/1024.0)<<"MB"
bool MemoryED;int main(){
    // cerr<<cost_space<<'\n';
    scanf("%d",&n);for(int i=1;i<=n;i++){
        scanf("%d%d%d%d",&a[i].x.first,&a[i].y.first,&a[i].x.second,&a[i].y.second),a[i].id=i;
        xpos.apd(a[i].x.first),xpos.apd(a[i].x.second),ypos.apd(a[i].y.first),ypos.apd(a[i].y.second);
    }xpos.work(),ypos.work();for(int i=1;i<=n;i++)xpos.upd(a[i].x.first),xpos.upd(a[i].x.second),ypos.upd(a[i].y.first),ypos.upd(a[i].y.second);
    sort(a+1,a+n+1),solve(1,n);
    printf("%d\n",ans.count());
    return 0;
}
```
