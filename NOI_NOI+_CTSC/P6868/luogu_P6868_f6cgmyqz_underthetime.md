## 题意

给定二维平面上 $n$ 个整点 $(x_1,y_1),(x_2,y_2),\cdots,(x_n,y_n)$，**保证不存在 $\bold{1\le i<j<k\le n}$ 使得 $\bold{x_i=x_j=x_k}$ 或 $\bold{y_i=y_j=y_k}$**。你需要构造恰好 $n/2$ 条平行于 $x$ 或 $y$ 轴的线段，满足线段的端点均为给定点，且线段互不相交、没有公共端点，或报告无解。

$1\le n,x_i,y_i\le 10^5$。

## 题解

考虑将有一维坐标相等的点两两连无向边，得到一张无向图，问题就变成了对给定图求一组带限制的匹配。同一维坐标上至多只有两个点意味着连出的图是若干条链和若干个环，这两种结构在图匹配中的匹配方式非常单一：

- 对于链，链上如果有奇数个点直接无解，否则匹配的方式是唯一的。
- 对于环，如果是奇环也无解，否则只有两种可能的匹配方式。注意到在这题中每走过一条边走的方向都会旋转 $\pm90^\circ$，要想走一圈显然要旋转偶数次，因此环长总是偶数。

那一个显然的思路就是，先把所有链上的匹配确定下来。在确定一条链的时候，因为线段不能相交的限制就会断掉图上的一些边，效果就是把链断成更短的链，或者把环断成链。我们只需能够取出所有度为 $1$ 的点并维护删边就能一直重复这个过程，直到发生无解或者只剩下没被断过的环。注意到只要使得所有选择的边在平面上互相平行就一定不会有冲突，因此对于剩下没匹配的点全选一条平行于 $x$ 轴或 $y$ 轴的边匹配即可。

接下来就和图匹配没什么关系了。我们需要维护一些平行于坐标轴的线段，支持删掉与某条线段相交的所有线段。以插入横向线段、询问竖向线段为例，考虑分治，对于一条 $(x_1,y)$ 到 $(x_2,y)$ 的线段我们把它存放在从上往下找第一个满足 $l\le x_1\le mid<x_2\le r$ 的分治区间 $[l,r]$ 上。当需要删掉所有与 $(x,y_1)$ 到 $(x,y_2)$ 相交的线段时，对于满足 $l\le x\le r$ 的区间，如果 $x\le mid$ 则在 $[l,r]$ 要删掉的线段就是满足 $x_1\le x,y_1\le y\le y_2$ 的线段，$mid<x$ 同理。

这是一个二维限制关系，所以对于所有分治区间维护两个树套树分别维护 $(x_1,y,id)$ 和 $(x_2,y,id)$（其中 $id$ 是边的编号），删除的时候在其中一个树套树上找到满足限制的三元组然后暴力删除即可。每个线段至多被删两次（左端点和右端点各一次），删一次的代价是 $(\log^2n)$（线段树上找到它，平衡树上删掉它），因此均摊时间复杂度 $O(n\log^2n)$。每个线段只会在一个分治区间上插入一次，每次插入新增 $O(\log n)$ 个节点，所以总空间复杂度是 $O(n\log n)$ 的。

## 实现

我采用了指针实现线段树的动态开点，但实际上可以不用动态开点。考虑对于 $[l,r]$ 的分治区间，放在它上面的线段左右端点也在 $[l,r]$ 中，于是值域线段树的范围也只有 $[l,r]$。于是你开一个 $(\log n)\times n$ 的 `set<int>` 数组，对于同一层的分治区间可以共用一个数组，就不用动态开点了。

更多代码细节详见注释。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=2e5+5,V=2e5,inf=0x3f3f3f3f;
#define mk make_pair
int n;pair<int,int>pnt[maxn];
int rec_x[maxn],rec_y[maxn];
struct Edge{int to,nxt;}e[maxn<<2];int head[maxn],ecnt=1,d[maxn];bool used[maxn<<1];
void addEdge(int u,int v){e[++ecnt]=Edge{v,head[u]},head[u]=ecnt,d[u]++;}
queue<int>q;int mch[maxn];

struct Segment{ // 线段树节点
    Segment*ls,*rs;set<pair<int,int>>tab;
    Segment(){ls=rs=nullptr;}
};
void modify(int l,int r,Segment*rt,int x,int y,int id){ // 树套树上插入一个 (x,y,id) 的三元组
    while(l<=r){
        rt->tab.insert(mk(y,id));if(l==r)break;
        int mid=(l+r)>>1;
        if(x<=mid)r=mid,rt=(rt->ls==nullptr?rt->ls=new Segment():rt->ls);
        else l=mid+1,rt=(rt->rs==nullptr?rt->rs=new Segment():rt->rs);
    }
}
void ask(Segment*rt,int yl,int yr,vector<int>&res){ // 删掉 rt 上 y 坐标在 [yl,yr] 的线段
    if(rt==nullptr||rt->tab.empty())return;
    for(auto it=rt->tab.lower_bound(mk(yl,-inf));it!=rt->tab.end()&&it->first<=yr;rt->tab.erase(it),it=rt->tab.lower_bound(mk(yl,-inf))) // 暴力找、暴力删
        if(!used[it->second])used[it->second]=1,res.push_back(it->second);
}
// 分别查询线段树上一个前缀、一个后缀
void askpre(int l,int r,Segment*rt,int x,int yl,int yr,vector<int>&res){
    while(l<r){
        int mid=(l+r)>>1;if(rt==nullptr)return;
        if(x==r)return ask(rt,yl,yr,res);
        if(x<=mid)r=mid,rt=rt->ls;
        else ask(rt->ls,yl,yr,res),l=mid+1,rt=rt->rs;
    }ask(rt,yl,yr,res);
}
void asksuf(int l,int r,Segment*rt,int x,int yl,int yr,vector<int>&res){
    while(l<r){
        int mid=(l+r)>>1;if(rt==nullptr)return;
        if(x==l)return ask(rt,yl,yr,res);
        if(mid<x)l=mid+1,rt=rt->rs;
        else ask(rt->rs,yl,yr,res),r=mid,rt=rt->ls;
    }ask(rt,yl,yr,res);
}
// 分治部分
struct LineMaintainer{
    Segment*L[maxn<<2],*R[maxn<<2]; // 对每个分治区间维护两个树套树（的根）
    void insert(int xl,int xr,int y,int id){ // 插入从 (xl,y) 到 (xr,y) 的线段
        for(int l=1,r=V,rt=1;l<r;){
            int mid=(l+r)>>1;
            if(xl<=mid&&mid<xr){
                modify(l,mid,L[rt]==nullptr?L[rt]=new Segment():L[rt],xl,y,id);
                modify(mid+1,r,R[rt]==nullptr?R[rt]=new Segment():R[rt],xr,y,id);
                return;
            }if(xr<=mid)r=mid,rt<<=1;
            else l=mid+1,rt=rt<<1|1;
        }
    }void query(int x,int yl,int yr,vector<int>&res){ // 找与 (x,yl) 到 (x,yr) 相交的线段
        for(int l=1,r=V,rt=1;l<r;){
            int mid=(l+r)>>1;
            if(x<=mid)askpre(l,mid,L[rt],x,yl,yr,res),r=mid,rt<<=1;
            else asksuf(mid+1,r,R[rt],x,yl,yr,res),l=mid+1,rt=rt<<1|1;
        }
    }
}wgt,hgt; // 分别维护横向线段和纵向线段，后者就是把前者旋转 90 度进行维护

bool upd(int u){
    d[u]--;if(d[u]==0&&!mch[u])return 1;
    if(d[u]==1&&!mch[u])q.push(u);return 0;
}int main(){
    scanf("%d",&n);if(n&1)return puts("NE"),0;
    // 建图
    for(int i=1;i<=n;i++){
        scanf("%d%d",&pnt[i].first,&pnt[i].second);
        if(rec_x[pnt[i].first])addEdge(rec_x[pnt[i].first],i),addEdge(i,rec_x[pnt[i].first]);
        if(rec_y[pnt[i].second])addEdge(rec_y[pnt[i].second],i),addEdge(i,rec_y[pnt[i].second]);
        rec_x[pnt[i].first]=rec_y[pnt[i].second]=i;
    }
    // 插入线段
    for(int i=2;i<=ecnt;i+=2){
        int u=e[i].to,v=e[i^1].to,id=i>>1;
        if(pnt[u].first==pnt[v].first)hgt.insert(min(pnt[u].second,pnt[v].second),max(pnt[u].second,pnt[v].second),pnt[u].first,id);
        else wgt.insert(min(pnt[u].first,pnt[v].first),max(pnt[u].first,pnt[v].first),pnt[u].second,id);
    }
    for(int i=1;i<=n;i++){
        if(d[i]==0)return puts("NE"),0;
        if(d[i]==1)q.push(i);
    }while(!q.empty()){
        int u=q.front();q.pop();if(mch[u])continue;
        for(int i=head[u],v;i;i=e[i].nxt)
            if(!used[i>>1]&&!mch[v=e[i].to]){
                mch[u]=v,mch[v]=u,used[i>>1]=1;
                if(upd(u)||upd(v))return puts("NE"),0;
                vector<int>del;
                if(pnt[u].first==pnt[v].first){
                    if(pnt[u].second>pnt[v].second)swap(u,v);
                    wgt.query(pnt[u].first,pnt[u].second,pnt[v].second,del);
                }else{
                    if(pnt[u].first>pnt[v].first)swap(u,v);
                    hgt.query(pnt[u].second,pnt[u].first,pnt[v].first,del);
                }for(int j:del){
                    int p=e[j<<1].to,q=e[j<<1|1].to;
                    if(upd(p)||upd(q))return puts("NE"),0;
                }break;
            }
        if(!mch[u])return puts("NE"),0;
    }
    // 剩下没匹配的点全匹配同一个方向的边
    for(int u=1;u<=n;u++)if(!mch[u]){
        for(int i=head[u],v;i;i=e[i].nxt)
            if(!used[i>>1]&&!mch[v=e[i].to]&&pnt[v].first==pnt[u].first){used[i>>1]=1,mch[u]=v,mch[v]=u;break;}
        if(!mch[u])return puts("NE"),0;
    }
    puts("DA");
    for(int i=1;i<=n;i++)
        if(mch[i]<i)printf("%d %d\n",mch[i],i);
    return 0;
}
```
