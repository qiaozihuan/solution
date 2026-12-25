## 题目链接

[[POI2015] PUS](https://www.luogu.com.cn/problem/P3588)

## 分析

### 题目大意

给定一个长度为 $n$ 范围为 $1\sim 10^9$ 的序列 $a$，其中已经给出 $s$ 个数。然后有 $m$ 条限制关系，表示已知 $l\sim r$ 区间中的 $k$ 个数是严格大于剩下 $r-l+1-k$ 个数。

### 题目分析

首先判断无解的情况，肯定是当几种限制情况出现矛盾的时候，比如说已经有 $a>b$，$b>c$ 了，现在又给出一条 $c>a$，这时候就是无解的情况。然后可以发现，如果把 $a>b$ 的关系放在一个图上，就是 $a$ 向 $b$ 连一条有向边，而无解情况也就是图上出现了一个环。于是整道题就转变成了一个图上问题。

首先一种最朴素的思想是，对于每一条限制关系，对 $l\sim r$ 区间内的 $k$ 个数，每个数向其他 $r-l+1-k$ 个数连一条有向边。

然后判断一张图是否有环，就只需要拓扑排序。先将入度为 $0$ 的点存入队列里，然后看当前弹出的点 $u$ 连出去的点 $v$，将 $v$ 的入度减 $1$，如果 $v$ 的入度也变成 $0$ 了，就将 $v$ 给弹进队列里。最后如果发现还有入度不为 $0$ 的点，那么就出现了环，也就是无解。

然后还要考虑是否满足范围在 $1\sim 10^9$ 间并且还要满足 $s$ 个数的限制，设点 $x$ 最终的值是 $f_x$，那么在拓扑排序前，对于入度为 $0$ 的点 $x$（如果 $x$ 没有给出限制），就将 $f_x$ 设为 $10^9$。然后在拓扑过程中，对于当前 $u\to v$，就有 $f_v=\min(f_v,f_u-1)$，为了尽可能的满足条件，所以每次只用是当前值减 $1$。然后对于一个没有给出限制的点 $x$，如果有 $f_x<1$，那么也是无解的；对于一个给出限制的的点 $x$，如果有 $f_x$ 小于给出的值，那么也是无解的。

但是会发现，对于前半部分建边的时候，连边数量是 $k\times n$ 级别的，时间复杂度也是 $O(k\times n)$，所以就要想想怎么优化。发现对于 $l\sim r$ 区间内的 $k$ 个数，因为它们都有大于剩下 $r-l+1-k$ 个数的限制，于是就想着增加一个虚拟节点 $p$，每个点向虚拟节点连一条有向边，再由该虚拟节点连向剩下 $r-l+1-k$ 个数，这样时间空间就降到了 $O(m\times n)$。

但是肯定还是要继续优化，发现剩下的数本质上最多是 $k+1$ 个连续的区间，一说到一个点连向一个区间，就会想到用线段树优化建图，所以就只需要建一颗 $1\sim n$ 的线段树，然后每次向一个区间连边，这样最多连 $\log_2 n$ 个点，空间复杂度也就降到 $O(m\log_2n)$，时间复杂度也是 $O(m\log_2n)$。

但是要注意一点，要区分线段树连的边、$k$ 个点向虚拟节点连的边、虚拟节点向线段树节点连的边，发现只有第三种边，在拓扑转移 $f$ 的值的时候才用减 $1$，其他保持不变即可。然后还要注意将点的编号从 $1\sim n$ 转变成线段树上单个点的编号。

代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
int n;
struct node{
    int y,z,next;
}e[6000010];//边数是mlogn+4n，即连的边数加线段树的边数
int cnt,elast[600010],ds;//点数是m+4n，即虚拟节点加线段树的点数
int rd[600010];
void add(int x,int y,int z){
    e[++cnt].y=y;
    e[cnt].z=z;//z负责区分第一二种边与第三种边
    e[cnt].next=elast[x];
    elast[x]=cnt;
    rd[y]++;
}//链式前向星
struct Tree{
    int l,r;
}Tree[400010];
int change[100010];
void build(int p,int l,int r){
    Tree[p].l=l;
    Tree[p].r=r;
    if(l==r){
        ds=max(ds,p);//看最大点数，便于后边加虚拟节点
        change[l]=p;//获取每个点在线段树中的编号
        return;
    }
    int mid=(l+r)>>1;
    build(p*2,l,mid);
    build(p*2+1,mid+1,r);
    add(p,p*2,0);
    add(p,p*2+1,0);//第一种边
}
void Add(int p,int l,int r,int u){
    if(Tree[p].l>=l&&Tree[p].r<=r){
        add(u,p,1);//第三种边
        return;
    }
    int mid=(Tree[p].l+Tree[p].r)>>1;
    if(l<=mid)Add(p*2,l,r,u);
    if(r>mid)Add(p*2+1,l,r,u);
}//向区间连边
int a[600010],a2[600010];//a是它最终的值，a2是题目所给出的值
queue<int>pq;
bool flag;
int main(){
    int n,s,m;
    scanf("%d%d%d",&n,&s,&m);
    build(1,1,n);
    for(int i=1;i<=s;i++){
        int x,d;
        scanf("%d%d",&x,&d);
        a[change[x]]=a2[change[x]]=d;
    }
    for(int i=1;i<=m;i++){
        int l,r,k;
        scanf("%d%d%d",&l,&r,&k);
        int now=l;
        ++ds;//虚拟节点
        for(int j=1;j<=k;j++){
            int x;
            scanf("%d",&x);
            add(change[x],ds,0);//第二种边
            if(now<=x-1)Add(1,now,x-1,ds);//向now至x-1的区间连边
            now=x+1;更新now
        }
        if(now<=r)Add(1,now,r,ds);
    }
    for(int i=1;i<=ds;i++){
        if(!a[i])a[i]=1e9;//只给没有给出限制的点赋初值
        if(!rd[i])pq.push(i);//弹进入度为0的点
    }
    while(!pq.empty()){
        int u=pq.front();
        pq.pop();
        for(int i=elast[u];i;i=e[i].next){
            int v=e[i].y;
            if(a[u]-e[i].z<a2[v]||a[u]-e[i].z<1){
                flag=true;
                break;
            }//无解情况
            a[v]=min(a[v],a[u]-e[i].z);
            rd[v]--;
            if(!rd[v])pq.push(v);
        }
    }//拓扑
    for(int i=1;i<=ds;i++)if(rd[i])flag=true;//有环的情况
    if(flag)printf("NIE");
    else{
        printf("TAK\n");
        for(int i=1;i<=n;i++)printf("%d ",a[change[i]]);
    }
    return 0;
}
```
