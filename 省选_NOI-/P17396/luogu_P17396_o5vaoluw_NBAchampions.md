发现曼哈顿距离是一个绝对值，然后会自动把负数增大，同时我们求的是最大值，所以说不合法的情况一定不优。

因此对于每个 $i$ 存 $\pm x_i \pm y_i$，然后直接对于四种情况求最大值即可。

因为要求颜色不同，所以要存一个不同颜色的最大值。

代码很快能写完：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define rep(i,l,r) for(int i=(l);i<=(r);i++)
#define per(i,r,l) for(int i=(r);i>=(l);i--)
#define N 101114
int t,n,m,x[N],y[N],c[N],dx[4]={1,1,-1,-1},dy[4]={1,-1,-1,1},tc;
struct stu{
    int l,r,maxn[4][2],colx[4][2];
    friend stu operator+(stu l,stu r){
        stu p;
        p.l=l.l;p.r=r.r;
        rep(k,0,3){
            p.maxn[k][0]=(l.maxn[k][0]>r.maxn[k][0])?l.maxn[k][0]:r.maxn[k][0];
            p.colx[k][0]=(l.maxn[k][0]>r.maxn[k][0])?l.colx[k][0]:r.colx[k][0];
            p.maxn[k][1]=-1e16;
            if(l.colx[k][0]!=p.colx[k][0])if(l.maxn[k][0]>p.maxn[k][1]){p.maxn[k][1]=l.maxn[k][0];p.colx[k][1]=l.colx[k][0];}
            if(l.colx[k][1]!=p.colx[k][0])if(l.maxn[k][1]>p.maxn[k][1]){p.maxn[k][1]=l.maxn[k][1];p.colx[k][1]=l.colx[k][1];}
            if(r.colx[k][0]!=p.colx[k][0])if(r.maxn[k][0]>p.maxn[k][1]){p.maxn[k][1]=r.maxn[k][0];p.colx[k][1]=r.colx[k][0];}
            if(r.colx[k][1]!=p.colx[k][0])if(r.maxn[k][1]>p.maxn[k][1]){p.maxn[k][1]=r.maxn[k][1];p.colx[k][1]=r.colx[k][1];}
        }
        return p;
    }
};
struct segtree{
#define ls p<<1
#define rs p<<1|1
    stu t[N<<2];
    void build(int p,int l,int r){
        t[p].l=l;t[p].r=r;
        rep(k,0,3)rep(i,0,1)t[p].maxn[k][i]=-1e16,t[p].colx[k][i]=0;
        if(l==r){
            rep(k,0,3){
                t[p].maxn[k][0]=dx[k]*x[l]+dy[k]*y[l];
                t[p].colx[k][0]=c[l];
            }
            return;
        }
        int mid=(l+r)>>1;
        build(ls,l,mid);build(rs,mid+1,r);
        t[p]=t[ls]+t[rs];
    }
    void update(int p,int X){
        if(t[p].l==t[p].r){
            rep(k,0,3){
                t[p].maxn[k][0]=dx[k]*x[X]+dy[k]*y[X];
                t[p].colx[k][0]=c[X];
            }
            return;
        }
        if(X<=t[ls].r)update(ls,X);else update(rs,X);
        t[p]=t[ls]+t[rs];
    }
    stu ask(int p,int l,int r){
        if(l<=t[p].l&&t[p].r<=r)return t[p];
        if(r<=t[ls].r)return ask(ls,l,r);
        if(l>=t[rs].l)return ask(rs,l,r);
        return ask(ls,l,r)+ask(rs,l,r);
    }
#undef ls
#undef rs
}mst;
void solve(){
    tc++;
    cout<<"Case #"<<tc<<":\n";
    cin>>n>>m;
    rep(i,1,n)cin>>x[i]>>y[i]>>c[i];
    mst.build(1,1,n);
    while(m--){
        int op,k,_x,_y,l,r;
        cin>>op;
        if(op==1){
            cin>>k>>_x>>_y;
            x[k]+=_x;y[k]+=_y;
            mst.update(1,k);
        }
        if(op==2){
            cin>>k>>_x;
            c[k]=_x;
            mst.update(1,k);
        }
        if(op==3){
            cin>>l>>r;
            stu tmp=mst.ask(1,l,r);
            int maxn=0;
            rep(i,0,1){
                if(tmp.colx[i][0]!=tmp.colx[i+2][0])maxn=max(maxn,tmp.maxn[i][0]+tmp.maxn[i+2][0]);
                if(tmp.colx[i][0]!=tmp.colx[i+2][1])maxn=max(maxn,tmp.maxn[i][0]+tmp.maxn[i+2][1]);
                if(tmp.colx[i][1]!=tmp.colx[i+2][0])maxn=max(maxn,tmp.maxn[i][1]+tmp.maxn[i+2][0]);
                if(tmp.colx[i][1]!=tmp.colx[i+2][1])maxn=max(maxn,tmp.maxn[i][1]+tmp.maxn[i+2][1]);
            }
            cout<<maxn<<'\n';
        }
    }
}
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);
    cin>>t;while(t--)solve();
}
```
