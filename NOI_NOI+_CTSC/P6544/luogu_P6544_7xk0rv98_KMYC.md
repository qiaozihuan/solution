大部分题解似乎都没有说清楚为什么要使用线段树，虽然这道题看上去就像一个数据结构，序列上的数据结构就能想到是线段树。

很容易想到对 $a$ 两边分别操作。

静态查询是很容易简单的，以目标在右边为例，目标到 $a$ 肯定是都要吃掉的，只要算出 $a$ 左边要吃掉多少块，就是找出第一个比左边要吃掉的蛋糕的美味值的最小值还小的蛋糕。

~~这个修改操作真恶心。~~

题目里说了：“这块蛋糕的美味度会变成所有蛋糕中前 $10$ 大的”这个性质很重要，我们把前 $10$ 个蛋糕的位置都记下来。一次排名的修改会影响所有原来比它大，后来比它小的蛋糕，修改这些蛋糕的时间复杂度是 $O(n)$ 的，肯定会被 $n \le 2.5 \times 10^{5}$ 的数据范围创飞的。此时我们就可以利用“这块蛋糕的美味度会变成所有蛋糕中前 $10$ 大的”这个性质。这个性质告诉我们最多只有 $9$ 个蛋糕原来比它大，后来也比它大，我们不妨把这些蛋糕的排名往前移，排名为 $1$ 的蛋糕直接变为排名为 $0$，排名为 $0$ 还可以再变为排名为 $-1$。这样我们就从更改 $n$ 次，变成修改常数次。记录排名的时候建议反过来记。

现在查询操作是单点修改，区间查询了，找到第一个比 $x$ 小的数，这个问题就是一个线段树加二分的板子题了，十分简单，如果你熟练掌握线段树的话以下内容不用看了。维护区间最小值，如果最小值大于 $x$。说明找不到，如果能找到，优先找前面一半，如果前面找不到，再找后面一半。特别注意：前面后面 $\ne$ 左边右边，对于 $a$ 的左半部分，右一半区间才是前面的区间，因为右边更靠近 $a$。

```c++
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=2.5e5+10;  
int n,k,a[N],b[N],rnk[20];
struct segtree{
    int mn;  
}t[4*N][2];
void build(int p,int l,int r,int id){
    if(l==r){
        t[p][id].mn=a[l];
        return;
    }
    int lson=p<<1,rson=p<<1|1,mid=l+(r-l)/2;
    build(lson,l,mid,id);
    build(rson,mid+1,r,id);
    t[p][id].mn=min(t[lson][id].mn,t[rson][id].mn);
}
int query_mn(int p,int l,int r,int ql,int qr,int id){
    if(ql>qr) return 1e9;  
    if(ql<=l&&r<=qr) return t[p][id].mn;
    int lson=p<<1,rson=p<<1|1,mid=l+(r-l)/2,res=1e9;
    if(ql<=mid) res=min(res,query_mn(lson,l,mid,ql,qr,id));
    if(qr>mid) res=min(res,query_mn(rson,mid+1,r,ql,qr,id));
    return res;
}
void update(int p,int l,int r,int x,int rk,int id){
    if(l==r&&l==x){
        t[p][id].mn=rk;
        return;
    }
    int lson=p<<1,rson=p<<1|1,mid=l+(r-l)/2;
    if(x<=mid) update(lson,l,mid,x,rk,id);
    else update(rson,mid+1,r,x,rk,id);
    t[p][id].mn=min(t[lson][id].mn,t[rson][id].mn);
}
int find_l(int p,int l,int r,int val){
    if(t[p][0].mn>val) return l-1;
    if(l==r) return l;
    int mid=l+(r-l)/2;
    if(t[p<<1|1][0].mn<val) return find_l(p<<1|1,mid+1,r,val);
    else return find_l(p<<1,l,mid,val);
}
int find_r(int p,int l,int r,int val){
    if(t[p][1].mn>val) return r+1;
    if(l==r) return l;
    int mid=l+(r-l)/2;
    if(t[p<<1][1].mn<val) return find_r(p<<1,l,mid,val);
    else return find_r(p<<1|1,mid+1,r,val);
}

signed main(){
    cin>>n>>k;
    for(int i=1;i<=n;i++) cin>>a[i],b[i]=a[i];
    sort(b+1,b+1+n);
    for(int i=1;i<=n;i++){
        a[i]=n-(lower_bound(b+1,b+1+n,a[i])-b)+1;
        if(a[i]<=10) rnk[a[i]]=i;
    }
    if(k!=1) build(1,1,k-1,0);
    if(k!=n) build(1,k+1,n,1);
    int q; cin>>q;
    int nowminrk=1;
    while(q--){
        char op; cin>>op;
        if(op=='F'){
            int x; cin>>x;
            if(x==k){
                cout<<"0\n";
                continue;
            }
            if(x<k){
                if(k==n){  
                    cout<<k-x<<"\n";
                    continue;
                }
                int minn=query_mn(1,1,k-1,x,k-1,0);
                int pos=find_r(1,k+1,n,minn)-k-1;
                cout<<pos+(k-x)<<"\n";
            }
            else{
                if(k==1){  
                    cout<<x-1<<"\n";
                    continue;
                }
                int minn=query_mn(1,k+1,n,k+1,x,1);
                int pos=(k-1)-find_l(1,1,k-1,minn);
                cout<<pos+(x-k)<<"\n";
            }
        }
        else{
            int x,new_rk; cin>>x>>new_rk;
            int nowp=min(n,10ll);
            for(int i=1;i<=min(n,10ll);i++)
                if(rnk[i]==x){ nowp=i; break; }
            for(int i=nowp-1;i>=new_rk;i--) rnk[i+1]=rnk[i];
            rnk[new_rk]=x;
            for(int i=new_rk;i>=1;i--){
                nowminrk--;  
                if(rnk[i]>k) update(1,k+1,n,rnk[i],nowminrk,1);
                else if(rnk[i]<k) update(1,1,k-1,rnk[i],nowminrk,0);
            }
        }
    }
    return 0;
}
```
