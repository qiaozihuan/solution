### 创作背景

在外省一个和我们是友好学校的强校集训，听队爷讲的优美方法，%%%。

# 题意

有 $n$ 只奶龙，第 $i$ 只奶龙的攻击力为 $a_i$，防御力为 $b_i$。

对于第 $i$ 只奶龙和第 $j$ 只奶龙（$i\ne j$），如果 $a_i>b_j$，则第 $i$ 只奶龙会攻击第 $j$ 只奶龙。

你需要对于每个不大于 $n$ 的正整数 $k$ 求出，在第 $1$ 只奶龙到第 $k$ 只奶龙中，最多可以选择多少只奶龙，使得这些奶龙中不存在某只奶龙会攻击另一只奶龙。

- $1 \le n \le 10^6$。
- $1 \le a_i,b_i \le 2n$，所有 $a_i,b_i$ 互不相同。

# Sol

一开始看，非常昏头，可以手模几组数据，发现：

对于 $a > b$ 的奶龙之间，$a_i,a_j,b_i,b_j$ 的所有排列顺序中，都会出现冲突，所以 $a > b$ 的奶龙只会选 $0$ 或 $1$ 个（下称 $a > b$ 的为 $B$，$a < b$ 的为 $A$）。

而对于 $A$ 之间，选出的子集一定交集不为空，否则没相交的两个 $A$ 一定会有冲突。

那么我们可以将一个点作为交集的“代表”，即，我们可以将 $A$ 间的答案转化为，选一个中间点 $mid$，将 $a_i \le mid \le b_i$ 的奶龙全部选入去覆盖中间点，$mid \in [1,n \times 2]$ 的最大值，现在这个只有 $A$ 的东西已经可以直接用线段树区间加全局 $max$ 求出答案。

我们现在来考虑加上 $B$ 的答案（下面的每个奶龙的区间指的是，对于 $A$，$[l,r] = [a,b]$，$B$ 为 $[b,a]$）。

若一个 $B$ 的区间 $[l_b,r_b]$ 与一个 $A$ 的区间 $[l_a,r_a]$ 有交（非包含），那么首先他俩会冲突不能一起选，其次，由于 $B$ 的贡献只能为 $0$ 或 $1$，显然如果我们把他们交点拿出来，作为被覆盖的中间点的话，答案肯定不劣。若 $B$ 区间包含 $A$ 区间同理。

所以我们现在会发现，**$B$ 区间只能被当前存在的任意 $A$ 区间包含**，加入 $B$ 区间的答案也容易得到了，若选择的最优 $A$ 区间集合，全部包含一个 $B$ 区间，则最终答案加 $1$，为了方便可转化为，**存在一个 $B$ 区间被最优 $A$ 区间数量个 $A$ 区间包含，则最终答案加 $1$。**

现在我们来考虑动态维护，首先对于最优 $A$ 区间答案的计算，我们开一颗线段树 $tr$ 来做，所以解决了动态加入 $A$ 区间的问题。

其次对于维护新加入的 $B$ 区间来说，我们只需要判断它与之前的 $A$ 区间是否有交，我们开另一颗线段树 $tra$ 维护，对于每个加入的 $A$ 区间的两个端点单点加，对于想新加入的B区间区间查询就可以了。还有一个问题是，对于 $A$ 区间的增多，一些曾经可行的 $B$ 区间现在可能要踢出去，因为他们现在与新 $A$ 区间有交了，所以我们再开一颗线段树 $trb$，其中线段树每个区间维护的是，以这个线段树区间内的点为 $B$ 区间的右端点的所有左端点的最小值，然后对于每个 $A$ 区间，线段树上二分最左边最小值，暴力递归到叶子将它删掉即可，每个 $B$ 区间最多删一次，每次二分递归到叶子复杂度 $O(logn)$ 不影响复杂度。

最后，“存在一个 $B$ 区间被最优 $A$ 区间数量个 $A$ 区间包含，则最终答案加 $1$”，我们设这个 $B$ 区间被最多包含的值为 $cmax$ ，注意到 $cmax$ 根据区间增多一定不降，因为即使那个 $B$ 区间被删掉了，它的对 $cmax$ 的贡献依旧在，考虑每次 $A,B$ 区间加入对 $cmax$ 的影响。由于现在 $B$ 区间每个都是被包含的，所以我们可以把这个每个 $B$ 区间被包含的次数放在 $B$ 区间的右端点上，所以又可以放到线段树上维护，但是不用新开了。可以放在第一颗树 $tr$ 里一起维护，即这是一个这样的问题：

有两个序列 $a,b$，等长，$a$ 序列为自然数，$b$ 序列 $0$ 或 $1$（指这个右端点代表的 $B$ 区间是否还存在，没被删掉）。现用线段树维护，支持操作：$a$ 序列区间加，$b$ 序列单点改 $0$ 或 $1$，支持查询 $a$ 序列区间最大值，查询区间内 $a_i \times b_i$ 的最大值。

这个也很简单，$tr$ 里多维护一个 $spmx$，表示该节点 $a_i \times b_i$ 的最大值，初始为 $-1$，在修改时只要它不是 $-1$，则说明这个最大值还存在，则跟着区间加，否则不加，单点修改直接递归到叶子把原 $mx$ 值复制过来就行了。

至此该题就做完了，时间复杂度 $O(n \log n)$。

# Code
```cpp
#include<bits/stdc++.h>
using namespace std;
inline int read(){
    int x=0,f=1; char c=0;
    while(!isdigit(c)){
        if(c=='-') f=-1;
        c=getchar();
    }
    while(isdigit(c)){
        x=(x<<3)+(x<<1)+(c-'0');
        c=getchar();
    }
    return x*f;
}
const int N=2e6+10,inf=0x3f3f3f3f;
int n,m,cmax=0;
struct node{
    int mx[N<<2],spmx[N<<2],tag[N<<2];
    inline void pushup(int u){
        mx[u]=max(mx[u<<1],mx[u<<1|1]);
        spmx[u]=max(spmx[u<<1],spmx[u<<1|1]);
    }
    inline void upd(int u,int k){
        mx[u]+=k;
        tag[u]+=k;
        if(spmx[u]>=0) spmx[u]+=k;
    }
    inline void pushdown(int u){
        if(tag[u]){
            upd(u<<1,tag[u]);
            upd(u<<1|1,tag[u]);
            tag[u]=0;
        }
    }
    inline void update(int u,int l,int r,int x,int y){
        if(x<=l && r<=y){
            upd(u,1);
            return;
        }   
        pushdown(u);
        int mid=(l+r)>>1;
        if(x<=mid) update(u<<1,l,mid,x,y);
        if(y>mid) update(u<<1|1,mid+1,r,x,y);
        pushup(u);
    }
    inline void change(int u,int l,int r,int x,bool k){
        if(l==r){
            if(!k) spmx[u]=-1;
            else spmx[u]=mx[u];
            return;
        }
        pushdown(u);
        int mid=(l+r)>>1;
        if(x<=mid) change(u<<1,l,mid,x,k);
        else change(u<<1|1,mid+1,r,x,k);
        pushup(u);
    }
}tr;
struct nodea{
    int mx[N<<2];
    inline void pushup(int u){mx[u]=max(mx[u<<1],mx[u<<1|1]);}
    inline void update(int u,int l,int r,int x){
        if(l==r){
            mx[u]++;
            return;
        }   
        int mid=(l+r)>>1;
        if(x<=mid) update(u<<1,l,mid,x);
        else update(u<<1|1,mid+1,r,x);
        pushup(u);
    }
    inline int query(int u,int l,int r,int x,int y){
        if(x<=l && r<=y) return mx[u];
        int mid=(l+r)>>1;
        if(x<=mid && mid<y) return max(query(u<<1,l,mid,x,y),query(u<<1|1,mid+1,r,x,y));
        else if(x<=mid) return query(u<<1,l,mid,x,y);
        else return query(u<<1|1,mid+1,r,x,y); 
    }
}tra;
struct nodeb{
    int mn[N<<2];
    inline void pushup(int u){mn[u]=min(mn[u<<1],mn[u<<1|1]);}
    inline void change(int u,int l,int r,int x,int k){
        if(l==r){
            mn[u]=k;
            return;
        }
        int mid=(l+r)>>1;
        if(x<=mid) change(u<<1,l,mid,x,k);
        else change(u<<1|1,mid+1,r,x,k);
        pushup(u);
    }
    inline int query(int u,int l,int r,int x,int y){
        if(x<=l && r<=y) return mn[u];
        int mid=(l+r)>>1;
        if(x<=mid && mid<y) return min(query(u<<1,l,mid,x,y),query(u<<1|1,mid+1,r,x,y));
        else if(x<=mid) return query(u<<1,l,mid,x,y);
        else return query(u<<1|1,mid+1,r,x,y); 
    }
    inline int get(int u,int l,int r,int x,int y,int L){
        if(mn[u]>=L) return -1;
        if(l==r) return l;
        int mid=(l+r)>>1;
        if(x<=l && r<=y){
            if(mn[u<<1]<L) return get(u<<1,l,mid,x,y,L);
            else return get(u<<1|1,mid+1,r,x,y,L);
        }
        int res=-1;
        if(x<=mid) res=get(u<<1,l,mid,x,y,L);
        if(res==-1 && y>mid) res=get(u<<1|1,mid+1,r,x,y,L);
        return res;
    }
    inline void clear(int x,int y,int L){
        while(1){
            int p=get(1,1,m,x,y,L);
            if(p==-1) break;
            change(1,1,m,p,inf);
            tr.change(1,1,m,p,0);
        }
    }
}trb;
int main(){
    m=read(),n=read();
    m=n*2;
    for(int i=0;i<(N<<2);i++) trb.mn[i]=inf,tr.spmx[i]=-1;
    for(int i=1;i<=n;i++){
        int a=read(),b=read();
        if(a<b){
            tr.update(1,1,m,a,b);  
            tra.update(1,1,m,a);
            tra.update(1,1,m,b);
            trb.clear(a,b,a);
        }
        else{
            swap(a,b);
            if(tra.query(1,1,m,a,b)==0){
                trb.change(1,1,m,b,a);
                tr.change(1,1,m,b,1);
            }
        }
        cmax=max(cmax,tr.spmx[1]);
        if(cmax==tr.mx[1]) printf("%d\n",tr.mx[1]+1);
        else printf("%d\n",tr.mx[1]);
    }
    return 0;
}
```
