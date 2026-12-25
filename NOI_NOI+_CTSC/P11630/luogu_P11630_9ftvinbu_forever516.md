# 题意
题目清晰。不再赘述。

# 做法
考虑先设计暴力的 DP 转移，设 $f_{i,j}$ 表示前 $i$ 个都被处理完，且第 $i$ 个被攻击 $j$ 次的最大收益。

转移比较显然，如下：
$$f_{i,j}=\max_{k}f_{i-1,k}-[j\geq k](j-k)m+[j\geq a_i]b_i$$
由于第二维是值域，非常大，但是可以发现中间很多值根本不重要。
> 对第 $i$ 个士兵，若选择击杀它，则令 $x_i=a_i$ 即可；
>
> 若选择存活，则令 $x_i=a_i-1$ 即可。因为攻击次数的增加才需要付费，而减少攻击次数免费，因此：
>
> - $x_i>a_i$ 时可以直接降到 $a_i$，不会损失当前收益，也不会增加代价；
> - $x_i<a_i-1$ 时，若未来确实需要更多攻击，可以把这部分增加推迟到未来再做，总代价不变。

于是每个 $a_i$ 只需要保留 $a_i,a_i-1$。

总之，实际有用点很少，可以对第二维离散化。然后第一维完全没用，直接滚动掉。

发现整个式子转移本质需要区间求最大值，直接遍历第一维，第二维用线段树查询即可。

具体而言，一开始线段树上所有点都是负无穷表示不可用，初始点是 0。转移如下：
#### 假设 $i$ 号点存活
$$f_{a_i-1}=\max_{j>a_i} (f_{a_i-1},f_{j})$$
查询所有值大于 $a_i-1$ 的点，从最大的那一个免费转移过来，线段树单点取最大（显然如果从小的转移没有收益，完全没有必要，如果需要从小的转移可以推迟到以后有贡献时再转移）。
#### 假设 $i$ 号点不存活
$$f_{a_i}=\max_{j<a_i}(f_{a_i},f_{j}-(a_i-j)m+b_i)$$
$$f_{a_i}=\max(f_{a_i},b_i-a_{i}m+\max_{j<a_i} f_{j}+jm)$$
后面的求区间最大 $f_j+mj$ 依旧线段树维护即可。

此时 $i$ 号点已经不存活了，那所有值大于等于 $a_i$ 的 $f_{j}$ 收益都会增加 $b_i$，线段树区间加即可。

整体思路其实非常平滑，是一道线段树优化 DP 好题。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define F(i,a,b) for(int i=(a);i<=(b);i++)
#define DF(i,a,b) for(int i=(a);i>=(b);i--)
const int N=5e5+10,inf=-1e18;
int T,n,m,c[N*2],cnt;
struct pt{int a,b;}a[N];
bool cmp(const pt&x,const pt&y){return x.a<y.a;}
struct SGT{
    struct node{int v1,v2,tg;}t[N<<3];
    #define ls p<<1
    #define rs p<<1|1
    #define pp(p) t[p].v1=max(t[ls].v1,t[rs].v1),t[p].v2=max(t[ls].v2,t[rs].v2)
    void pd(int p,int l,int r){
        int&k=t[p].tg;
        if(!k)return;
        t[ls].v2+=k;t[ls].v1+=k;
        t[rs].v2+=k;t[rs].v1+=k;
        t[ls].tg+=k,t[rs].tg+=k,k=0;
    }
    void build(int p,int l,int r){
        t[p]={inf,inf,0};
        if(l==r)return;
        int mid=(l+r)>>1;
        build(ls,l,mid);build(rs,mid+1,r);pp(p);
    }
    void update1(int p,int l,int r,int pos,int k){
        if(l==r){if(k>t[p].v1)return t[p].v2=k+m*c[pos],t[p].v1=k,void();return;}
        int mid=(l+r)>>1;pd(p,l,r);
        if(pos<=mid)update1(ls,l,mid,pos,k);
        else update1(rs,mid+1,r,pos,k);
        pp(p);
    }
    void update2(int p,int l,int r,int ql,int qr,int k){
        if(ql>r||l>qr)return;
        if(ql<=l&&r<=qr)return t[p].v2+=k,t[p].v1+=k,t[p].tg+=k,void();
        int mid=(l+r)>>1;pd(p,l,r);
        if(ql<=mid)update2(ls,l,mid,ql,qr,k);
        if(qr>mid)update2(rs,mid+1,r,ql,qr,k);
        pp(p);
    }
    int query1(int p,int l,int r,int ql,int qr){
        if(ql>r||l>qr)return inf;
        if(ql<=l&&r<=qr)return t[p].v1;
        int mid=(l+r)>>1,res=inf;pd(p,l,r);
        if(ql<=mid)res=max(res,query1(ls,l,mid,ql,qr));
        if(qr>mid)res=max(res,query1(rs,mid+1,r,ql,qr));
        return res;
    }
    int query2(int p,int l,int r,int ql,int qr){
        if(ql>r||l>qr)return inf;
        if(ql<=l&&r<=qr)return t[p].v2;
        int mid=(l+r)>>1,res=inf;pd(p,l,r);
        if(ql<=mid)res=max(res,query2(ls,l,mid,ql,qr));
        if(qr>mid)res=max(res,query2(rs,mid+1,r,ql,qr));
        return res;
    }
}t;
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    cin>>T;
    while(T--){
        cin>>n>>m;c[cnt=1]=0;
        F(i,1,n)cin>>a[i].a>>a[i].b,c[++cnt]=a[i].a,c[++cnt]=a[i].a-1;
        sort(c+1,c+cnt+1);cnt=unique(c+1,c+cnt+1)-(c+1);
        F(i,1,n)a[i].a=lower_bound(c+1,c+cnt+1,a[i].a)-c;
        t.build(1,1,cnt);t.update1(1,1,cnt,1,0);
        F(i,1,n){
            int pos=lower_bound(c+1,c+cnt+1,c[a[i].a]-1)-c,ask1=t.query1(1,1,cnt,pos,cnt),ask2=t.query2(1,1,cnt,1,a[i].a-1);
            t.update1(1,1,cnt,pos,ask1);
            t.update1(1,1,cnt,a[i].a,ask2-m*c[a[i].a]);
            t.update2(1,1,cnt,a[i].a,cnt,a[i].b);
        }
        cout<<t.t[1].v1<<"\n";
    }
    return 0;
}
```
