经过若干次操作后的序列长啥样？

显然，序列一定能找到一个断点 $pos$，使得断点左侧的元素单调递减，右侧单调递增。

那么，一次前缀降序排序就是把一个前缀的所有元素移到断点的左侧，后缀升序排序就是把一个后缀的所有元素移到断点的右侧。我们把在断点左侧的元素赋一个 $0$ 的权值，在断点右侧的元素赋一个 $1$ 的权值，那么根据一个 $0/1$ 序列就能唯一确定一个经过若干操作的序列。

具体地，就拿降序排序操作举例，如果操作区间不超过断点，那么此操作就是没用的。否则，操作等价于对 $[1..k]$ 权值全赋成 $0$，因为 $[1..k]$ 中原本为 $0$ 的数不受影响，而断点右侧改变的元素一定可以被 $[1..k]$ 包含。于是，我们可以在线段树上维护区间权值和，并二分出这个 $k$，然后做区间赋值。

升序排序可以类似地推出来，此处不再细讲。

二分直接在线段树上进行，所以总时间是 $O(n\log n)$。
```cpp
#include <bits/stdc++.h>
using namespace std;

const int N=1e5+5;
struct SGT{
    int sum0,sum1,tag;
}t[N<<2];
int n,m,pos,colpos,tp1,tp2,lef[N],rig[N];

void upd(int u,int l,int r,int v){
    if(v==0)t[u].sum1=0,t[u].tag=0;
    else t[u].sum1=r-l+1,t[u].tag=1;
    t[u].sum0=r-l+1-t[u].sum1;
}

void up(int u){
    t[u].sum0=t[u<<1].sum0+t[u<<1|1].sum0;
    t[u].sum1=t[u<<1].sum1+t[u<<1|1].sum1;
}

void down(int u,int l,int r){
    if(t[u].tag!=-1){
        int mid=(l+r)>>1;
        upd(u<<1,l,mid,t[u].tag),upd(u<<1|1,mid+1,r,t[u].tag);
        t[u].tag=-1;
    }
}

void build(int u,int l,int r){
    t[u].tag=-1;
    if(l==r){t[u].sum0=0,t[u].sum1=1;return;}
    int mid=(l+r)>>1;
    build(u<<1,l,mid),build(u<<1|1,mid+1,r);
    up(u);
}

void mdf(int u,int l,int r,int L,int R,int v){
    if(L<=l&&r<=R){upd(u,l,r,v);return;}
    down(u,l,r);
    int mid=(l+r)>>1;
    if(L<=mid)mdf(u<<1,l,mid,L,R,v);
    if(R>mid)mdf(u<<1|1,mid+1,r,L,R,v);
    up(u);
}

int find0(int u,int l,int r,int k){
    if(l==r)return l;
    down(u,l,r);
    int mid=(l+r)>>1;
    if(t[u<<1|1].sum0>=k)return find0(u<<1|1,mid+1,r,k);
    else return find0(u<<1,l,mid,k-t[u<<1|1].sum0);
}

int find1(int u,int l,int r,int k){
    if(l==r)return l;
    down(u,l,r);
    int mid=(l+r)>>1;
    if(t[u<<1].sum1>=k)return find1(u<<1,l,mid,k);
    else return find1(u<<1|1,mid+1,r,k-t[u<<1].sum1);
}

int qry(int u,int l,int r,int X){
    if(l==r)return t[u].sum1;
    down(u,l,r);
    int mid=(l+r)>>1;
    if(X<=mid)return qry(u<<1,l,mid,X);
    else return qry(u<<1|1,mid+1,r,X);
}

// void debug(int npos){
//     printf("%d -> %d: ",pos,npos);
//     for(int i=1;i<=n;i++){
//         int col=qry(1,1,n,i);
//         if(col==0)lef[++tp1]=i;
//         else rig[++tp2]=i;
//     }
//     for(int i=tp1;i>=1;i--)printf("%d ",lef[i]);
//     for(int i=1;i<=tp2;i++)printf("%d ",rig[i]);
//     puts("");
//     tp1=tp2=0;
// }

int main(){
    scanf("%d%d",&n,&m);
    pos=colpos=1;
    build(1,1,n);
    while(m--){
        int opt,npos;
        bool flag=0;
        scanf("%d%d",&opt,&npos);
        if(opt==0){
            if((colpos==0&&npos>pos)||(colpos==1&&npos>=pos)){
                flag=1;
                int nw=find1(1,1,n,npos-t[1].sum0);
                mdf(1,1,n,1,nw,0);
            }
        }
        else{
            if((colpos==0&&npos<=pos)||(colpos==1&&npos<pos)){
                flag=1;
                int nw=find0(1,1,n,npos);
                mdf(1,1,n,1,nw,1);
            }
        }
        // debug(npos);
        if(flag)pos=npos,colpos=qry(1,1,n,1);
    }
    for(int i=1;i<=n;i++){
        int col=qry(1,1,n,i);
        if(col==0)lef[++tp1]=i;
        else rig[++tp2]=i;
    }
    for(int i=tp1;i>=1;i--)printf("%d ",lef[i]);
    for(int i=1;i<=tp2;i++)printf("%d ",rig[i]);
    return 0;
}
```
