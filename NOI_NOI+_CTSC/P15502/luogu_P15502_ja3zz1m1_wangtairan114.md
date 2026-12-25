[题目传送门](https://www.luogu.com.cn/problem/P15502)
## 思路
给出一种不一样的 $O(n\log n)$ 做法。

设 $p$ 的逆排列为 $a$，即 $a_{p_i}=i$。

别的题解证明了一定是将 $[1,l]$ 移动到序列最前面，$[r,n]$ 移动到序列最后面，然后中间计算逆序对数。这里就不再给出证明了。由于逆排列的逆序对数和原排列相同，所以 $a$ 上区间 $[l,r]$ 的答案为 $n-r+l-1+\operatorname{inv}(l,r)$，其中 $\operatorname{inv}$ 表示区间逆序对数。

假如我们固定了 $r$，求每个 $l$ 对应的答案最小值。我们称一个数的贡献 $c_i=\sum_{j=i+1}^r [a_i>a_j]$。发现有些 $l$ 是一定不优的，即 $\sum_{j=l}^r c_j\ge l-r+1$，这时我们不妨将 $l$ 直接设为 $l+1$。更新完后查询 $r$ 下 $c_i$ 最小的后缀和。那么我们会得到一个双指针做法。

但是逆序对数是 $O(n^2)$ 的，不方便维护。发现实际上影响我们的逆序对数只有 $O(n)$ 个，因为每次合法的区间内逆序对数不超过区间长度。我们在新加 $r$ 节点时，从前到后考虑 $[l,r]$ 中大于 $a_r$ 的数，然后更新完 $c_i$ 后立即判断是否移动 $l$。会让我们更新 $l$ 的逆序对数和最后一个区间保留的逆序对数之和不超过 $n$。

同时为了方便维护，我们可以将每个 $c_i$ 减一，那么区间约束变成了区间和小于 $0$。用线段树维护 $r$ 下 $c_i$ 的后缀和，然后区间内找第一个 $>a_r$ 的数可以用线段树二分。最终答案就是每个 $r$ 下的答案 $\min$。

时间复杂度 $O(n\log n)$。
## 代码
```
#include <bits/stdc++.h>
#define sc scanf 
#define pr printf 
#define v1 first 
#define v2 second 
#define ll long long 
#define IINF 0x3f3f3f3f
#define INF 0x3f3f3f3f3f3f3f3f
#define lowbit(x) ((x)&(-(x)))
using namespace std;
const int N=5e5+5;
int p[N],a[N];
namespace seg{
#define lson k*2,l,mid 
#define rson k*2+1,mid+1,r 
#define mid ((l+r)>>1)
    int val[N<<2];
    void push_up(int k){
        val[k]=max(val[k*2],val[k*2+1]);
    }
    int query(int k,int l,int r,const int lbor,const int rbor,int va){
        if(lbor>rbor)return -1;
        if(val[k]<=va)return -1;
        if(l==r)return l;
        if(mid>=lbor){
            int res=query(lson,lbor,rbor,va);
            if(~res)return res;
        }
        if(mid<rbor)return query(rson,lbor,rbor,va);
        return -1;
    }
    void modify(int k,int l,int r,const int lbor,int va){
        if(l==r)return val[k]=va,void();
        if(mid>=lbor)modify(lson,lbor,va);
        else modify(rson,lbor,va);
        push_up(k);
    }
}
namespace seg2{
    int val[N<<2],tg[N<<2];
    void push_tg(int k,int va){
        val[k]+=va;tg[k]+=va;
    }
    void push_down(int k){
        if(!tg[k])return;
        push_tg(k*2,tg[k]);push_tg(k*2+1,tg[k]);
        tg[k]=0;
    }
    void push_up(int k){
        val[k]=min(val[k*2],val[k*2+1]);
    }
    void modify(int k,int l,int r,const int lbor,const int rbor,int va){
        if(lbor<=l&&r<=rbor)return push_tg(k,va);
        push_down(k);
        if(mid>=lbor)modify(lson,lbor,rbor,va);
        if(mid<rbor)modify(rson,lbor,rbor,va);
        push_up(k);
    }
    int query(int k,int l,int r,const int lbor,const int rbor){
        if(lbor<=l&&r<=rbor)return val[k];
        push_down(k);
        if(mid>=rbor)return query(lson,lbor,rbor);
        if(mid<lbor)return query(rson,lbor,rbor);
        return min(query(lson,lbor,rbor),query(rson,lbor,rbor));
    }
}
int val[N];
int main(){
    int n;sc("%d",&n);
    for(int i=1; i <= n; i++){
        sc("%d",&p[i]),a[p[i]]=i;
    }
    int ans=IINF;
    for(int r=1,l=1; r <= n; r++){
        int res;
        int lst=l-1;
        seg2::modify(1,1,n,1,r,-1);
        val[r]--;
        while(~(res=seg::query(1,1,n,lst+1,r-1,a[r]))){
            seg2::modify(1,1,n,1,res,1);val[res]++;
            lst=res;
            while(l<=r&&seg2::query(1,1,n,l,l)>=0)++l;
            lst=max(lst,l);
        }
        ans=min(ans,n+seg2::query(1,1,n,l,r));
        seg::modify(1,1,n,r,a[r]);
    }
    cout << ans;
    return 0;
}
```
