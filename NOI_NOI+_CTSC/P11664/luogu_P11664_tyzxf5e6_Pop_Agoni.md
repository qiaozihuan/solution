# P11664 [JOI 2025 Final] 缆车 / Mi Teleférico

## 前言：

第一篇题解讲的很清楚了，我只是对其做法的详细解释。

首先拿到题目的时候会发现很不好做，因为这个区间是可以挪动的。

所以我们需要考虑好区间的性质。

## 正解：

首先有一个很关键的转化，是这个题目初始化的核心。

假如一个区间 $[l,r]$ 是好区间，那么应该对于 $[2,n]$ 的每一个点都有一条编号在 $[l,r]$ 的边连向这个点。

然后我们还可以知道一个性质，就是假如我们现在有一个好区间 $[L,R]$，那么对于 $[L,R] \in [l,r]$ 的区间也是好区间。

知道这个性质之后将题目分为两部分，第一部分我们对于每一个 $i$ 预处理出来一个最靠左的 $r_i$ 满足 $[i,r_i]$ 是好区间。第二部分就是我们通过 $r_i$ 去判断是否有好区间。

首先是初始化 $r_i$，我们可以发现 $r$ 是一个单调不降的数组。

证明：

假设 $r$ 不是单调不降的，那我们可以找到一个类似于 $i<j<r_j<r_i$ 的情况。

发现 $[j,r_j]$ 是好区间且 $[j,r_j] \in [i,r_i]$，所以 $[i,r_j]$ 也是一个好区间，又因为 $r_i$ 得是最靠左，但是 $r_j<r_i$，那么条件矛盾，原命题得证。

那么我们就可以直接双指针去预处理每一个 $r_i$。

但是题目中的编号个数特别多，直接枚举必爆，所以得离散化，只有在图上出现过的编号才会对 $r_i$ 有影响。

具体的，我们先枚举一个 $i$ 其表示当前加入的边的编号，我们将所有编号是 $i$ 的边加入到图上，并且对于每个点其权值是连向它的边的编号的最大值。

我们设全图权值的最小值为 $mn$，那么对于所有的 $l<mn$ 的点我们更新其 $r_l=i$，并将 $l$ 往右挪。

这个预处理的方法非常精妙，可以仔细思考。

那么我们现在就已经预处理好了每个 $r_i$ 了，我们需要查找是否有一个可行的好区间去被 $[L+i,R+i]$ 去包含，其中 $2\times i \le x$。

我们可以想到对于原区间 $[L,R]$ 我们肯定是想其变化后的区间长度越长越好。

那么我们可以将变化后的区间表示成 $[L-x+i,R+i]$，其中 $i\in[0,x]$。

发现如果能找到的话会满足如下的关系：

$$r_{L-x+i} \le R+i$$

考虑对这个式子进行拆分添项。

$$r_{L-x+i}-i \le R$$

发现这个式子比较难处理，但是 $L-x+i$ 与 $i$ 有点关系，考虑填项。

$$r_{L-x+i}+(L-x)-(L-x)-i \le R$$

$$L-x-((L-x+i)-r_{L-x+i}) \le R$$

发现这个式子就很好处理了，设 $f_i=(L-x+i)-r_{L-x+i}$。

$$L-x-f_{L-x+i}\le R$$

那么我们只需查询 $i\in[L-x,L]$ 上最大的 $f_i$ 看是否满足条件即可。

静态查询，直接 ST 表维护即可。

细节：对于 $L$ 当前这个编号可能在图上没有出现过，那么其对应的 $r_L$ 是不存在的，需要特殊处理，在 ST 表的查询中需要特判这个右端点。

因为 $L$ 从未出现，那么你只需找到第一个大于等于它在图上出现过的数，其在 $f$ 上的权值就是 $L$ 减去这个数对应的 $r$。

```
#include<bits/stdc++.h>
#define pb push_back
#define int long long
#define ls(x) (x<<1)
#define rs(x) (x<<1|1)
using namespace std;
const int N=4e5+5,inf=0x3f3f3f3f3f;
int n,m,p,a[N],cnt,l=0;
int u,v,w;
vector<int > d[N],e[N];
int tr[N<<2],R[N];
void pushup(int x){tr[x]=min(tr[ls(x)],tr[rs(x)]);}
void update(int x,int l,int r,int id,int val){
    if(l==r){
        tr[x]=val;
        return;
    }
    int mid=(l+r)>>1;
    if(id<=mid) update(ls(x),l,mid,id,val);
    else update(rs(x),mid+1,r,id,val);
    pushup(x);
    return;
}
int st[N][25];
int lg[N],q;
int get(int l,int r){
    int fr=lower_bound(a+1,a+cnt+1,r)-a,fl=lower_bound(a+1,a+cnt+1,l)-a;
    if(fl==fr) return r-R[fr];
    int len=lg[fr-fl];
    return max({st[fl][len],st[fr-(1<<len)][len],r-R[fr]});
}
signed main(){
    scanf("%lld%lld%lld",&n,&m,&p);
    for(int i=1;i<=m;i++){
        scanf("%lld%lld%lld",&u,&v,&w);
        d[v].pb(w),a[++cnt]=w;
    }
    sort(a+1,a+cnt+1),cnt=unique(a+1,a+cnt+1)-a-1;
    for(int i=1;i<=n;i++) for(auto j:d[i]) e[lower_bound(a+1,a+cnt+1,j)-a].pb(i);
    p=cnt+1,l=1;
    memset(tr,-1,sizeof tr),memset(R,0x7f,sizeof R);
    update(1,1,n,1,inf);
    for(int r=1;r<=cnt;r++){
        for(int j:e[r]) update(1,1,n,j,r);
        while(l<=tr[1]) R[l++]=a[r];
        // printf("%lld\n",tr[1]);
    }
    // for(int i=1;i<=cnt;i++) printf("%lld ",R[i]);
    a[p]=inf,lg[0]=-1;
    for(int i=1;i<=cnt;i++) st[i][0]=a[i]-R[i],lg[i]=lg[(i)>>1]+1;
    for(int k=1;k<=20;k++){
        for(int j=1;j<=cnt;j++){
            if(j+(1<<(k))-1>cnt) break;
            st[j][k]=max(st[j][k-1],st[j+(1<<(k-1))][k-1]);
        }
    }
    scanf("%lld",&q);
    for(int i=1,x,y,c;i<=q;i++){
        scanf("%lld%lld%lld",&x,&y,&c);
        // printf("\n%lld\n",get(x-c,x));
        if(y-x+c+get(x-c,x)>=0) printf("Yes\n");
        else printf("No\n");
    }
    return 0;
}
```
