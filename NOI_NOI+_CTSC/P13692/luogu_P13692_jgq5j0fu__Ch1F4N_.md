这个题可能的决策很多，先考虑减少决策。

假设当前你在某个草道前，并且你的容量支持你割完这个草道，那么你肯定不会在这次割草道前清空。否则你需要决策你是否清空。

考虑你第一次进入一个草道的时刻，注意到如果你割一次没割完，那么此时**必定需要清空一次容量**，也就是说你不需要决策这时是否清空容量，你只需要决策第一次进入一个草道前是否清空容量，然后对这个草道反复执行割草，如果割完了就考虑下一个草道，否则就清空容量并返工。

为了方便考虑，不妨换个视角看待这个问题：

对于每个草道我们画一条长度为 $v_i$ 的线段。我们需要用若干条长度不超过 $c$ 的线段将其覆盖，代价为线段数乘上 $b$ 加上所有 $a_i$ 乘上覆盖 $i$ 的线段数目之和。

前面的分析指出，我们可以把这些线段划分为若干段，每一段内不断的划分出一个长度为 $c$ 的前缀是最优的。于是有一个 $O(n^2)$ 的暴力 dp。

将线段划分为若干段还可以看作从前往后决策该条线段是否与上一条线段划分到一起，注意到对于每条线段而言，其造成的贡献只跟当前段起点 $\bmod c$ 的余数有关，并且不同的贡献类型还构成关于当前段起点 $\bmod c$ 余数的 $O(1)$ 个区间，故不妨设 $dp_{i,j}$ 表示考虑到第 $i$ 个线段，当前段起点 $\bmod c = j$ 的最小代价，转移形如区间加，查询全局最小值和单点修改，线段树维护即可做到 $O(n \log c)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 2e5+114;
const long long inf = 1e18;
long long pre[maxn];
long long tr[maxn*60];
int ls[maxn*60],rs[maxn*60];
long long tag[maxn*60];
int root;
int tot;
void pushdown(int cur){
    if(ls[cur]==0){
        ls[cur]=++tot;
    }
    if(rs[cur]==0){
        rs[cur]=++tot;
    }
    tr[ls[cur]]+=tag[cur];
    tag[ls[cur]]+=tag[cur];
    tr[rs[cur]]+=tag[cur];
    tag[rs[cur]]+=tag[cur];
    tag[cur]=0;
}
void pushup(int cur){
    tr[cur]=min(tr[ls[cur]],tr[rs[cur]]);
}
void add(int cur,int lt,int rt,int l,int r,long long c){
    if(rt<l||r<lt) return ;
    if(l<=lt&&rt<=r){
        tr[cur]+=c;
        tag[cur]+=c;
        return ;
    }
    int mid=(lt+rt)>>1;
    pushdown(cur);
    add(ls[cur],lt,mid,l,r,c);
    add(rs[cur],mid+1,rt,l,r,c);
    pushup(cur);
}
long long ask(int cur,int lt,int rt,int l,int r){
    if(rt<l||r<lt) return inf;
    if(l<=lt&&rt<=r) return tr[cur];
    int mid=(lt+rt)>>1;
    pushdown(cur);
    return min(ask(ls[cur],lt,mid,l,r),ask(rs[cur],mid+1,rt,l,r));
}
void upd(int cur,int lt,int rt,int pos,long long c){
    if(lt==rt){
        tr[cur]=c;
        return ;
    }
    int mid=(lt+rt)>>1;
    pushdown(cur);
    if(pos<=mid) upd(ls[cur],lt,mid,pos,c);
    else upd(rs[cur],mid+1,rt,pos,c);
    pushup(cur);
}
long long mow(int n, int c, int b, std::vector<int> &a, std::vector<int> &v) {
    root=++tot;
    add(root,0,c-1,0,c-1,inf);
    upd(root,0,c-1,0,0);
    int sum=0;
    for(int i=0;i<n;i++){
        //max(0,v[i]-L)/c 上取整能取到不同的 L 只有两种（L<c），找出来范围即可
        long long bs=1ll*(v[i]+c-1)/c*(a[i]+b);//L=0 的情况
        int f=v[i]%c;
        if(f==0) f=c;
        //如果 L>=f 则 bs 减少一个 a[i]+b
        //L=(j-sum)%c
        //sum+f 到 sum+c-1
        int lt=-1,rt=-1;
        if(f<c){
            lt=(sum+f)%c;
            rt=(sum+c-1)%c;
        }
        bs+=a[i];
        add(root,0,c-1,0,c-1,bs);
        add(root,0,c-1,sum%c,sum%c,-a[i]);
        if(lt!=-1){
            if(lt<=rt) add(root,0,c-1,lt,rt,-(a[i]+b));
            else add(root,0,c-1,lt,c-1,-(a[i]+b)),add(root,0,c-1,0,rt,-(a[i]+b));
        }
        long long mi=tr[root];
        sum=(sum+v[i])%c;
        upd(root,0,c-1,sum%c,mi);
    }
    return tr[root];
}
```
