$O(n\sqrt n)$ 莫队做法。

其他题解可能不是很详细，我来详细讲一下莫队中区间包含的情况。

## 题意

给出长为 $n$ 的序列 $a$，第 $i$ 个元素是一个区间 $[l,r]$。

$m$ 次询问，给出 $A$、$B$，求出 $a$ 中最长的区间（即这个序列中的一段），使得这个区间内每个区间都与 $[A,B]$ 有交集。

输出这个最长区间的长度。

## 做法

以下近似认为 $n$，$m$ 同阶。

容易想到对询问的值域进行莫队，维护 $0/1$ 序列表示 $[l,r] \bigcap [A,B] \ne \emptyset$，问题转化为维护最长 $1$ 连续段。

发现 $0$ 变成 $1$ 好维护而 $1$ 变成 $0$ 不好维护，用前后两个数组记录 $1$ 连续段的首尾指针就能 $O(1)$ 实现插入，所以需要只插入的回滚莫队。

这样就做完了吗？

莫队我们只能统计有一个端点在询问区间里的情况，而忽略了区间 $[A,B] \sub [l,r]$ 的情况，需要进行分类讨论。设询问区间为 $[A,B]$，块左右端点为 $[L,R]$。

暴力处理 $bel_l = bel_r$ 的情况。

- 分 $4$ 种情况：

  ![](https://cdn.luogu.com.cn/upload/image_hosting/ijkyv84t.png)

  首先有端点在 $[A,B]$ 内的情况，这种情况一定有贡献，$O(\sqrt n)$ 暴力枚举加入贡献。

 	若左端点在 $[L,A)$ 内，此时只要右端点超过了 $B$ 则区间一定有交，$O(\sqrt n)$ 暴力枚举判断加入贡献。

  右端点在 $(B,R]$ 的情况同理可得。

  若左右端点都不在块中，此时对整个块的询问一定有贡献，直接在外层枚举块时暴力加入贡献。

莫队处理 $bel_l \ne bel_r$ 的情况。

- 此时跑普通的回滚莫队就统计有端点在询问区间内的情况，包含的情况分两种：

  ![](https://cdn.luogu.com.cn/upload/image_hosting/whhy7591.png)

  （蓝色为莫队左指针移动方向，绿色为莫队右指针移动方向。）

  若左右端点都不在块中，此时对整个块的询问一定有贡献，直接在外层枚举块时暴力加入贡献。

  容易发现只有左端点在 $[L,A)$ 的情况没有被统计，此时只要右端点超过了 $B$ 则区间一定有交，$O(\sqrt n)$ 暴力枚举判断加入贡献。

到这里就处理完了所有可能对询问产生贡献的情况。

但是我们如何通过值域上的左右端点映射回原来的序列位置？

很可能会出现同一个位置对应多个点的情况，所以需要在离散化的同时保证把所有相同的端点离散化成不同的值，且相对大小关系不变。还需保证询问的左端点一定是相同的中最小的，右端点一定是相同的中最大的。（不然会漏情况）

这样离散化时间复杂度只是将值域扩大了 $4$ 倍，时间复杂度仍是 $O(n\sqrt n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+5;
int n,m,a[N],b[N],le[N],ri[N],Lid[N],Rid[N];
pair<int,int> c[N];
int block,bel[N],Q[N];
struct node{
    int l,r,id;
    bool operator < (const node &p)const{
        if(bel[l]!=bel[p.l]) return bel[l]<bel[p.l];
        return r<p.r;
    }
}q[N];
int st[N],ed[N],ans,top;
struct node2{
    int* it;
    int upd;
}stk[N];
void add(int x){
    if(!x||st[x]||ed[x]) return;
    stk[++top]={&st[x],st[x]};
    stk[++top]={&ed[x],ed[x]};
    stk[++top]={&ans,ans};
    st[x]=ed[x]=x;
    ans=max(ans,1);
    if(st[x-1]&&ed[x+1]){
        ans=max(ans,ed[x+1]-st[x-1]+1);
        stk[++top]={&ed[st[x-1]],ed[st[x-1]]};
        stk[++top]={&st[ed[x+1]],st[ed[x+1]]};
        ed[st[x-1]]=ed[x+1],st[ed[x+1]]=st[x-1];
    }
    else if(ed[x+1]){
        ans=max(ans,ed[x+1]-x+1);
        stk[++top]={&ed[x],ed[x]};
        stk[++top]={&st[ed[x+1]],st[ed[x+1]]};
        ed[x]=ed[x+1],st[ed[x+1]]=x;
    }
    else if(st[x-1]){
        ans=max(ans,x-st[x-1]+1);
        stk[++top]={&st[x],st[x]};
        stk[++top]={&ed[st[x-1]],ed[st[x-1]]};
        st[x]=st[x-1],ed[st[x-1]]=x;
    }
}
void rollback(){while(top) *stk[top].it=stk[top].upd,top--;}
int main(){
    cin>>n>>m;
    for(int i=1;i<=n;i++){
        cin>>a[i]>>b[i];
        c[i+m]={a[i],i+m};
        c[i+n+m]={b[i],i+n+m};
    }
    for(int i=1;i<=m;i++){
        cin>>q[i].l>>q[i].r,q[i].id=i;
        c[i]={q[i].l,i};
        c[i+2*n+m]={q[i].r,i+2*n+m};
    }
    sort(c+1,c+2*n+2*m+1);
    for(int i=1;i<=2*n+2*m;i++){
        int id=c[i].second;
        if(id<=m) q[id].l=i;
        else if(id<=n+m) a[id-m]=i;
        else if(id<=2*n+m) b[id-n-m]=i;
        else q[id-2*n-m].r=i;
    }
    for(int i=1;i<=n;i++) le[b[i]]=a[i],ri[a[i]]=b[i],Lid[a[i]]=i,Rid[b[i]]=i;
    block=(2*n+2*m)/sqrt(m);
    for(int i=1;i<=2*n+2*m;i++) bel[i]=(i-1)/block+1;
    sort(q+1,q+m+1);
    for(int i=1,j=1;i<=bel[2*n+2*m];i++){
        memset(st,0,sizeof st);
        memset(ed,0,sizeof ed);
        ans=top=0;
        int L=(i-1)*block+1,R=min(i*block,2*n+2*m),l=R+1,r=R;
        for(int k=1;k<=n;k++) if(a[k]<L&&b[k]>R) add(k);
        top=0;
        for(;bel[q[j].l]==i;j++){
            if(bel[q[j].l]==bel[q[j].r]){
                for(int k=L;k<q[j].l;k++) if(ri[k]>=q[j].r) add(Lid[k]);
                for(int k=q[j].l;k<=q[j].r;k++)  add(Lid[k]),add(Rid[k]);
                for(int k=q[j].r+1;k<=R;k++) if(le[k]<=q[j].l) add(Rid[k]);
                Q[q[j].id]=ans;
                rollback();
                continue;
            }
            while(r<q[j].r) r++,add(Lid[r]),add(Rid[r]);
            top=0;
            while(l>q[j].l) l--,add(Lid[l]),add(Rid[l]);
            for(int k=L;k<q[j].l;k++) if(ri[k]>=q[j].r) add(Lid[k]);
            Q[q[j].id]=ans;
            rollback();
            l=R+1;
        }
    }
    for(int i=1;i<=m;i++) cout<<Q[i]<<'\n';
    return 0;
}
```
