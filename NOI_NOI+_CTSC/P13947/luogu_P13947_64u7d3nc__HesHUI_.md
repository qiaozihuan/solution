对着样例把做法和系数拟合出来了，被自己逗笑了。

考虑最开始先把最小值找出来，记其在位置 $u$ 上，显然最小值位置是不能被更改的，考虑区间 $[1,u-1]$，如果长度不满足 $c$ 肯定只有一种方案，否则我们去递归这个区间，对于区间 $[u+1,n]$ 同理，最后把两者方案相乘。

考虑我们递归后的问题长啥样，行如对于一个区间 $[l,r]$，可以将一侧**至多** $c$ 个元素任意重排，问方案数，考虑相仿地，找出最小值的位置 $u$，如果其不能被任意重排，那么其的位置也不会改变，我们可以按照处理区间 $[1,n]$ 相仿的方法向下递归。否则，我们考虑做这样一个转换：先把最小值放到区间端点上，递归其余的数，在得到的方案中再把最小值放到位置 $1,2,3,\dots,c$ 中。

考虑递归了若干次后的问题长啥样，注意到我们可以通过把区间 $[l,r]$ 外的最小值先放到区间 $[l,r]$ 内部来使得区间 $[l,r]$ 内的最小值可以被交换到更远的位置，所以我们应该在递归中记录 $l,r,cl,cr$ 表示处理区间 $[l,r]$，并且可以把最左边 $cl$ 个元素任意重排，可以把最右边 $cr$ 个元素任意重排。处理的时候先找到最小值位置 $u$，考察 $u$ 是否能在两侧被重排来决定如何向下递归。递归的时候注意如果左边已经可以将 $cl$ 个数重排，并决定将最小值放到最左边，那么递归之后就可以将左边 $cl+c-1$ 个重排（也就是先把最小值放到能重排的位置的最右边再去重排其他元素），对于右边也是同理。

还剩一个问题就是如何快速处理将一个数放到最左边或者最右边，我们考虑将其等效为将这个数删掉即可。用线段树维护删数以及处理区间还剩下多少数以及区间 $\min$ 的位置，时间复杂度 $O(n \log n)$。

还需要注意一些边界情况比如若已经可以将整个区间重排就直接返回区间长度的阶乘。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 5e5+114;
#define int long long
const int mod = 998244353;
int n,c;
int p[maxn];
int tr[maxn<<2];
int bit[maxn<<2];
int fac[maxn];
void pushup(int cur){
    tr[cur]=p[tr[cur<<1]]<p[tr[cur<<1|1]]?tr[cur<<1]:tr[cur<<1|1];
    bit[cur]=bit[cur<<1]+bit[cur<<1|1];
}
void build(int cur,int lt,int rt){
    if(lt==rt){
        tr[cur]=lt;
        bit[cur]=1;
        return ;
    }
    int mid=(lt+rt)>>1;
    build(cur<<1,lt,mid);
    build(cur<<1|1,mid+1,rt);
    pushup(cur);
}
//p[0]=1e9
int ask(int cur,int lt,int rt,int l,int r){
    if(rt<l||r<lt) return 0;
    if(l<=lt&&rt<=r) return tr[cur];
    int mid=(lt+rt)>>1;
    int ls=ask(cur<<1,lt,mid,l,r);
    int rs=ask(cur<<1|1,mid+1,rt,l,r);
    return (p[ls]<p[rs]?ls:rs);
}
int sum(int cur,int lt,int rt,int l,int r){
    if(rt<l||r<lt) return 0;
    if(l<=lt&&rt<=r) return bit[cur];
    int mid=(lt+rt)>>1;
    return sum(cur<<1,lt,mid,l,r)+sum(cur<<1|1,mid+1,rt,l,r);
}
void del(int cur,int lt,int rt,int pos){
    if(lt==rt){
        tr[cur]=0;
        bit[cur]=0;
        return ;
    }
    int mid=(lt+rt)>>1;
    if(pos<=mid) del(cur<<1,lt,mid,pos);
    else del(cur<<1|1,mid+1,rt,pos);
    pushup(cur);
}
int solve(int l,int r,int cl,int cr){
    if(l>r) return 1;
    if(sum(1,1,n,l,r)==0) return 1;
    if(sum(1,1,n,l,r)<=cl+cr-1){
        return fac[sum(1,1,n,l,r)];
    }
    int u=ask(1,1,n,l,r);
    bool L=(sum(1,1,n,l,u)<=cl);
    bool R=(sum(1,1,n,u,r)<=cr);
    if(L==false&&R==false){
        int ls=0;
        if(sum(1,1,n,l,u-1)<c){
            ls=fac[min(sum(1,1,n,l,u-1),cl)];
        }else ls=solve(l,u-1,cl,c);
        int rs=0;
        if(sum(1,1,n,u+1,r)<c){
            rs=fac[min(sum(1,1,n,u+1,r),cr)];
        }else rs=solve(u+1,r,c,cr);
        return ls*rs%mod;
    }else if(L==false){
        //R=true
        del(1,1,n,u);
        return solve(l,r,cl,cr+c-1)*cr%mod;
    }else if(R==false){
        del(1,1,n,u);
        return solve(l,r,cl+c-1,cr)*cl%mod;
    }else{
        return fac[sum(1,1,n,l,r)];
    }
}
void work(){
    cin>>n>>c;
    p[0]=1e9;
    for(int i=1;i<=n;i++){
        cin>>p[i];
    }
    build(1,1,n);
    cout<<solve(1,n,0,0)<<"\n";
    return ;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    fac[0]=1;
    for(int i=1;i<maxn;i++) fac[i]=fac[i-1]*i%mod;
    int t;
    cin>>t;
    while(t--){
        work();
    }
    return 0;
}
```
