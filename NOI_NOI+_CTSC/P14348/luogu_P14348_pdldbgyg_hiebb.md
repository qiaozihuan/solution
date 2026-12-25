先考虑 $L_i\gets L_i-i,R_i\gets R_i-i-1$，这样就消除了跳完后时间 $+1$ 的影响。

考虑随着经过的道路变多，合法的时间区间会怎么变：慢慢缩小，直到变成一个点，然后这个点乱动。

因此考虑用分块维护。每个块维护合法的时间区间最早什么时候变成一个点。在区间还是区间的时候，变化是有规律的，因此这一段可以整体跳。变成点之后，我们可以处理出来每个块变完之后的使用次数。然后散块暴力跳，整块分讨有没有单点即可。

最后若到达时间比要求时间晚，则还需要使用操作让时间更前。

注意此题有从前往后和从后往前两种，因此要维护正反两种情况。

时间复杂度 $O((n+q)\sqrt n)$。

:::success[code]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=3e5+5,B=550,S=N/B+1,inf=1e18;
int n,m,bl[N],bll[S],blr[S],l[N],r[N];
int comp(int x,int l,int r){return min(r,max(l,x));}
int jump(int x,int y){return max(0ll,x-y);}
void Comp(int &x,int &s,int l,int r){int tmp=x;x=comp(x,l,r),s+=jump(tmp,x);}
struct Block{
    int l[N],r[N],tl[N],tr[N],pos[S],sum[S];
    void build(int k){
        int L=-inf,R=inf;
        pos[k]=-1,sum[k]=0;
        for(int i=bll[k];i<=blr[k];i++){
            int tL=L,tR=R;
            L=comp(L,l[i],r[i]),R=comp(R,l[i],r[i]);
            tl[i]=L,tr[i]=R;
            if(L==R&&pos[k]<0) pos[k]=i;
            if(tL==tR) sum[k]+=jump(tL,L);
        }
    }
    void query_block(int L,int R,int &x,int &s){for(int i=L;i<=R;i++)Comp(x,s,l[i],r[i]);}
    int query(int L,int R,int s,int t){
        if(L==R) return jump(s,t);
        s-=L,t-=R,R--;
        int bL=bl[L],bR=bl[R],res=0;
        if(bL==bR) query_block(L,R,s,res);
        else {
            query_block(L,blr[bL],s,res);
            for(int i=bL+1;i<bR;i++)
                if(pos[i]<0) Comp(s,res,tl[blr[i]],tr[blr[i]]);
                else {
                    if(pos[i]!=bll[i]) Comp(s,res,tl[pos[i]-1],tr[pos[i]-1]);
                    Comp(s,res,tl[pos[i]],tr[pos[i]]);
                    res+=sum[i],s=tl[blr[i]];
                }
            query_block(bll[bR],R,s,res);
        }
        return res+jump(s,t);
    }
    void update(int x,int L,int R){l[x]=L-x,r[x]=R-x-1,build(bl[x]);}
    void init(vector<int>&L,vector<int>&R){
        for(int i=1;i<n;i++) l[i]=L[i]-i,r[i]=R[i]-i-1;
        for(int i=0;i<=bl[n-1];i++) build(i);
    }
}b1,b2;
void init(){
    for(int i=1;i<n;i++){
        bl[i]=i/B;
        if(!bll[bl[i]]) bll[bl[i]]=i;
        blr[bl[i]]=i;
    }
    vector<int>a(n),b(n);
    for(int i=1;i<n;i++) a[i]=l[i],b[i]=r[i];
    b1.init(a,b);
    for(int i=1;i<n;i++) a[i]=l[n-i],b[i]=r[n-i];
    b2.init(a,b);
}
int query(int l,int r,int s,int t){return l<=r?b1.query(l,r,s,t):b2.query(n-l+1,n-r+1,s,t);}
void update(int x,int l,int r){b1.update(x,l,r),b2.update(n-x,l,r);}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n>>m;
    for(int i=1;i<n;i++) cin>>l[i]>>r[i];
    init();
    while(m--){
        int op,a,b,c,d;
        cin>>op;
        if(op==1) cin>>a>>b>>c,update(a,b,c);
        else cin>>a>>b>>c>>d,cout<<query(a,c,b,d)<<'\n';
    }
    return 0;
}/*
5 1
3 5
4 8
2 6
5 10
2 5 3 1 10
*/
```
:::
