## 思路
观察式子，发现就是求平面坐标系上的哈夫曼距离 $\le k$ 的数量。

发现这个东西很难维护，它的范围长这样：

```
. . . . . # . . . . . 
. . . . # # # . . . . 
. . . # # # # # . . . 
. . # # # # # # # . . 
. # # # # # # # # # . 
# # # # # # # # # # # 
. # # # # # # # # # . 
. . # # # # # # # . . 
. . . # # # # # . . . 
. . . . # # # . . . . 
. . . . . # . . . . . 

```

这个时候我们就会想到用二维偏序维护的矩阵覆盖，于是考虑把这个转换成切比雪夫距离，把这个菱形转过来，变成矩形维护，从 $(x,y)$ 变为 $(x+y,x-y)$。

再加入修改的时间戳 $t$，就变成典型的三维偏序问题了，用 cdq 分治维护。

## code

```cpp
int n,m,cnt,ma,x,y,k,ans[N],a[N],b[N],t[N];
struct node{int id,x,y,v;}e[N],tp[N];
string op;
void add(int x,int d){for(;x<=ma;x+=bit(x))t[x]+=d;}
int sum(int x){int res=0;for(;x;x-=bit(x))res+=t[x];return res;}
void cdq(int l,int r){
    if(l==r) return;
    int mid=(l+r)>>1,x=l,tot=l;
    cdq(l,mid),cdq(mid+1,r);
    rep(y,mid+1,r){
        for(;e[x].x<=e[y].x&&x<=mid;x++){
            if(!e[x].v) add(e[x].y,1);
            tp[tot++]=e[x];
        }
        if(e[y].v!=0) ans[e[y].id]+=e[y].v*sum(e[y].y);
        tp[tot++]=e[y];
    }
    rep(i,l,x-1) if(!e[i].v) add(e[i].y,-1);
    for(;x<=mid;x++) tp[tot++]=e[x];
    rep(i,l,r) e[i]=tp[i];
}
vector<int> p;
signed main(){
    read(n,m);
    rep(i,1,n){
        read(a[i]);
        e[++cnt]={0,i+a[i],i-a[i],0};
    }
    rep(i,1,m){
        read(op,x,k);
        if(op=="Modify") a[x]=k,e[++cnt]={i,x+k,x-k,0},b[cnt]=x-k;
        else{
            y=x-a[x],x=x+a[x];
            e[++cnt]={i,x+k,y+k,1};b[cnt]=y+k;
            e[++cnt]={i,x-k-1,y+k,-1};b[cnt]=y+k;
            e[++cnt]={i,x+k,y-k-1,-1};b[cnt]=y-k-1;
            e[++cnt]={i,x-k-1,y-k-1,1};b[cnt]=y-k-1;
            p.pb(i);
        }
    }
    sort(b+1,b+1+cnt);
    b[0]=unique(b+1,b+cnt+1)-(b+1);
    rep(i,1,cnt){
        e[i].y=lower_bound(b+1,b+b[0]+1,e[i].y)-b;
        ma=max(ma,e[i].y);
    }
    cdq(1,cnt);
    for(int i:p) put(ans[i]);
    return 0;
}

```
