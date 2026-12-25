大家好，我很喜欢贪心，所以我在模拟赛上使用了贪心通过了此题。

我们将最后要主动引爆的炸弹组成的集合称为答案集合。

贪心策略：

- 把炸弹按位置 $p_i$ 排序。
- 从左往右扫，维护当前考虑过的炸弹能爆炸到的最右的位置 $rmax$。
- 讨论增加一个炸弹：
1. 如果 $p_i>rmax$ 则之前的炸弹一定炸不到这个炸弹，遂先将此炸弹加入答案集合，并把答案集合中在此炸弹爆炸范围内的炸弹删去；
1. 如果 $p_i \le rmax$ 则考虑是否要在答案集合加入此炸弹。贪心地，加入其的条件为答案集合中存在炸弹爆炸范围内的炸弹。加入的同时记得删去答案集合中在此炸弹爆炸范围内的炸弹。

这可能有点反悔过程。

简略证明：

- 首先显然这样能覆盖最后所有的炸弹。
- 证明当前是最小解，设答案集合为 $S$，假设存在 $S'$ 满足 $|S'|=m<n=|S|$。
1. 设 $S=\{s_1,s_2,...,s_n\},S'=\{t_1,t_2,...,t_m\}$。
1. $s_1$ 不能被后面的任一炸弹向左覆盖。所以 $s_1$ 最后要被覆盖则 $t_1 \le s_1,p_{t_1}+r_{t_1}>p_{s_1}$，又策略模拟可知 $p_s-l_s \le t_1$ 此时二者 $rmax$ 是一致的，故此时 $t_1,s_1$ 是等价的（即在缩点做法里二者处于同一联通分量内）。
1. 同理可证 $t_i,s_i$ 是等价的。又 $m<n$ 则 $s_n$ 无法被覆盖，矛盾。

实现：

拿一颗线段树维护当前位置是否要主动引爆。只需要区间修改，单点修改，区间查询。

```cpp
#include<bits/stdc++.h>
#define reg register
#define rep(i,a,b) for(reg ll (i)=(a);(i)<=(b);++(i))
#define drep(i,a,b) for(reg ll (i)=(a);(i)>=(b);--(i))
#define il inline
#define pb push_back
#define ins insert
#define ll long long
using namespace std;
const int N=2e5+10,mod=1e9+7;
int n;
struct OP{
    int p,l,r;
    bool operator < (const OP X)const{
        return p<X.p;
    }
}op[N];
#define ls p<<1
#define rs p<<1|1
int val[N<<2],lz[N<<2];
void pushdown(int p){
    if(lz[p]!=-114514){
        val[ls]=lz[p];
        val[rs]=lz[p];
        lz[ls]=lz[p];
        lz[rs]=lz[p];
        lz[p]=-114514;
    }
}
void cg(int p,int l,int r,int L,int R,int v){
    if(L>R)return ;
    if(L<=l&&r<=R){
        val[p]=v;
        lz[p]=v;
        return ;
    }
    pushdown(p);
    int mid=l+r>>1;
    if(L<=mid)cg(ls,l,mid,L,R,v);
    if(mid<R)cg(rs,mid+1,r,L,R,v);
    val[p]=val[ls]+val[rs];
}
int qry(int p,int l,int r,int L,int R){
    if(L>R)return 0;
    if(L<=l&&r<=R){
        return val[p];
    }
    pushdown(p);
    int mid=l+r>>1,res=0;
    if(L<=mid)res+=qry(ls,l,mid,L,R);
    if(mid<R)res+=qry(rs,mid+1,r,L,R);
    return res;
}
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    cin>>n;
    rep(i,1,(100005)*4)lz[i]=-114514;
    rep(i,1,n){
        cin>>op[i].p>>op[i].l>>op[i].r;
    }
    sort(op+1,op+n+1);
    int rmax=-1;
    rep(i,1,n){
        if(op[i].p<=rmax){
            rmax=max(rmax,op[i].p+op[i].r);
            int v=qry(1,0,100000,max(0,op[i].p-op[i].l),op[i].p-1);
            if(v>0){
                cg(1,0,100000,max(0,op[i].p-op[i].l),op[i].p-1,0);
                cg(1,0,100000,op[i].p,op[i].p,1);
            }
        }else{
            cg(1,0,100000,max(0,op[i].p-op[i].l),op[i].p-1,0);
            cg(1,0,100000,op[i].p,op[i].p,1);
            rmax=max(rmax,op[i].p+op[i].r);
        }
    }
    cout<<val[1]<<'\n';
    return 0;
}
```
