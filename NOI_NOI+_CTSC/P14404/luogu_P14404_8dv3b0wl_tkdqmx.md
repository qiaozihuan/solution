令 $(A_i,B_i)$ 为左部点，$(C_j,D_j)$ 为右部点，两部点有连边当前仅当 $A_i=C_j$ 且 $B_i\leq D_j$，题目即为要求修改最少的 $C_j$ 使得原图存在完美匹配。

根据 Hall 定理，把 $B$ 和 $D$ 混在一起排序后，令属于 $B$ 数组的值为 $1$，属于 $D$ 数组的值为 $-1$，存在完美匹配当且仅当此时 $s_{min}\geq 0$，$s$ 为前缀和数组。

所以考虑用数据结构维护 $s$，显然线段树是最方便的。

贪心地想，对于每个 $(C_j,D_j)$ 一定是匹配 $B_i$ 最大的 $(A_i,B_i)$，所以考虑用 `set` 维护下每个 $A_i$ 对应的有哪些 $(A_i,B_i)$，从大到小枚举 $D_j$ 尝试进行匹配即可。

为什么要从大到小枚举 $D_j$？因为对于同一个 $(A_i,B_i)$ 无论贡献哪一个 $(C_j,D_j)$ 答案都是一样的，但贡献靠后的可以让前面的 $(A_{i'},B_{i'})$ 跟前面的 $(C_{j'},D_{j'})$ 去匹配。


```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 200005
pair<int,int> s[N<<1];
set<pair<int,int>> st[N];
int n,ans,a[N],b[N],c[N],d[N],dy1[N],dy2[N];
struct Segment_tree{
    int sum[N<<2],mn[N<<2];
    void pushup(int p,int ls,int rs){
        sum[p]=sum[ls]+sum[rs];
        mn[p]=min(mn[ls],sum[ls]+mn[rs]);
    }
    void build(int l=1,int r=n*2,int p=1){
        if(l==r)  return sum[p]=mn[p]=(s[l].second<=n?1:-1),void();
        int mid=(l+r)>>1,ls=mid<<1,rs=mid<<1|1;
        build(l,mid,ls),build(mid+1,r,rs),pushup(p,ls,rs);
    }
    void update(int pos,bool op,int l=1,int r=n*2,int p=1){
        if(l==r){
            int tmp=(s[l].second<=n?1:-1);
            return sum[p]=mn[p]=op*tmp,void();
        }
        int mid=(l+r)>>1,ls=mid<<1,rs=mid<<1|1;
        pos<=mid?update(pos,op,l,mid,ls):update(pos,op,mid+1,r,rs);
        pushup(p,ls,rs);
    }
}SGT;
int main(){
    scanf("%d",&n),ans=n;
    for(int i=1;i<=n;i++){
        scanf("%d%d",a+i,b+i);
        st[a[i]].emplace(b[i],i),s[i]={b[i],i};
    }
    for(int i=1;i<=n;i++)
        scanf("%d%d",c+i,d+i),s[i+n]={d[i],i+n};
    sort(s+1,s+n*2+1),SGT.build();
    for(int i=1;i<=n*2;i++){
        int num=s[i].second;
        num<=n?dy1[num]=i:dy2[num-n]=i;
    }
    for(int i=n;i>=1;i--){
        auto it=st[c[i]].lower_bound({d[i],n+1});
        if(it==st[c[i]].begin())  continue;
        it--,SGT.update(dy1[it->second],0),SGT.update(dy2[i],0);
        if(SGT.mn[1]>=0)  ans--,st[c[i]].erase(it);
        else  SGT.update(dy1[it->second],1),SGT.update(dy2[i],1);
    }
    printf("%d\n",ans);
}
```
