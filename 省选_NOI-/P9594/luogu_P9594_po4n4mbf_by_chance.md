[Link](https://www.luogu.com.cn/problem/P9594)

考虑设计一个 DP。把所有线段按照某种顺序排序，然后定义 $dp_i$ 表示选择第 $i$ 条线段和前面的某些线段，权值和的最大可能值。

因为要求不同种类的线段不交，所以应该按照右端点递增排序，这样在线段 $i$ 之前，与线段 $i$ 不交的线段是一个前缀，便于维护。

对于与线段 $i$ 同种颜色的线段，假设左端点最左的是线段 $j$，那么显然应该选择所有完全落在区间 $[l_j,r_i]$ 内，与线段 $i$ 同色的线段。如果是暴力，可以直接枚举线段 $j$ 来处理。

考虑用线段树维护这些线段的权值和。我们把同种颜色的线段按照左端点递增排序，这样每次在 DP 中遇到一条线段，就只用对线段树进行一个区间加。另外，再在处理线段 $i$ 的时候，二分上一个满足 $r_k \lt l_i$ 的线段，把 $dp_k$ 加到线段树内线段 $i$ 的位置。最后每个 $dp_i$ 的确定都是线段树上一次区间询问。

时间复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+5;
int n,m,z[N];
struct line{int l,r,c,w;}x[N];
vector<line> a[N];
bool operator <(const line&a,const line&b){return a.l==b.l?a.r<b.r:a.l<b.l;}
bool cmp(line a,line b){return a.r==b.r?a.l>b.l:a.r<b.r;}
int st[N],tot;
map<line,int> mp[N];
namespace seg{
    #define ls p<<1
    #define rs p<<1|1
    #define mid ((l+r)>>1)
    int mx[N<<2],add[N<<2];
    void push_up(int p){mx[p]=max(mx[ls],mx[rs]);}
    void make_tag(int p,int v){add[p]+=v;mx[p]+=v;}
    void push_down(int p){make_tag(ls,add[p]);make_tag(rs,add[p]);add[p]=0;}
    void modify(int p,int l,int r,int L,int R,int v){
        if(l>=L&&r<=R){make_tag(p,v);return;}
        push_down(p);
        if(L<=mid)modify(ls,l,mid,L,R,v);
        if(R>mid)modify(rs,mid+1,r,L,R,v);
        push_up(p);
    }
    int query(int p,int l,int r,int L,int R){
        if(l>=L&&r<=R)return mx[p];;
        push_down(p);int res=0;
        if(L<=mid)res=max(res,query(ls,l,mid,L,R));
        if(R>mid)res=max(res,query(rs,mid+1,r,L,R));
        return res;
    }
    #undef ls 
    #undef rs
    #undef mid
}
int dp[N],mx[N];
int main(){
    scanf("%d",&n);
    for(int i=1;i<=n;i++)
        scanf("%d%d%d%d",&x[i].l,&x[i].r,&x[i].c,&x[i].w),z[i]=x[i].c;
    sort(z+1,z+n+1);m=unique(z+1,z+n+1)-z-1;
    for(int i=1;i<=n;i++){
        x[i].c=lower_bound(z+1,z+m+1,x[i].c)-z;
        a[x[i].c].push_back(x[i]);
    }
    for(int i=1;i<=m;i++){
        sort(a[i].begin(),a[i].end());st[i]=tot+1;
        for(int j=0;j<a[i].size();j++){
            if(j==0||a[i][j].l!=a[i][j-1].l||a[i][j].r!=a[i][j-1].r)
                mp[i][a[i][j]]=++tot,x[tot]=a[i][j];
            else x[tot].w+=a[i][j].w;
        }//这一步是把l,r,c都相等的线段合并了，其实没有什么必要
    }
    sort(x+1,x+tot+1,cmp);
    for(int i=1;i<=tot;i++){
        int L=1,R=i-1,pos=0;
        while(L<=R){
            int mid=L+R>>1;
            if(x[mid].r<x[i].l)pos=mid,L=mid+1;
            else R=mid-1;
        }
        int id=mp[x[i].c][x[i]];
        seg::modify(1,1,n,st[x[i].c],id,x[i].w);
        seg::modify(1,1,n,id,id,mx[pos]);
        dp[i]=seg::query(1,1,n,st[x[i].c],id);
        mx[i]=max(mx[i-1],dp[i]);
        // printf("%d %d %d %d %d\n",x[i].l,x[i].r,x[i].c,x[i].w,dp[i]);
    }
    printf("%d\n",mx[tot]);
    return 0;
}
```
