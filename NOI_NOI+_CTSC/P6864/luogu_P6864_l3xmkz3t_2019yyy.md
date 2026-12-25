我们把在最外层的括号叫做一级括号，我们发现，每次操作一对答案的贡献可以通过一级括号的数量算出来，假设一级括号的数量为 $k$，对于每一次操作一则有：$ans=ans+k+1$，$k=k+1$。

接下来考虑操作二，对于每一次操作二也有：$ans=ans+1$，$k=1$。

乍一看操作三好像很难，但是我们想撤销一次操作等同于让该操作对于 $ans$ 与 $k$ 的影响消失，所以考虑用矩阵维护操作，最后用全局的矩阵乘法计算答案。

操作三等同于将前面的操作变为单位矩阵，但是当撤销一个操作三的时候，我们需要把原来被这个操作三撤销的矩阵还回来，于是考虑用并查集维护每一个操作三的的根本目标，然后用标记计算每一个操作是开启还是关闭状态。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define ls(x) (x<<1)
#define rs(x) ((x<<1)|1)
struct Martix{
    int a[3][3];
    Martix operator*(Martix another){
        Martix res;memset(res.a,0,sizeof(res.a));
        for(int i=0;i<=2;i++)
            for(int j=0;j<=2;j++)
                for(int k=0;k<=2;k++)
                    res.a[i][j]+=a[i][k]*another.a[k][j];
        return res;
    }
};
struct SegmentTree{
    struct Node{
        int l,r;
        Martix val;
    } tr[1100000];
    void NewNode(int x,int l,int r){
        tr[x].val.a[0][0]=tr[x].val.a[1][1]=tr[x].val.a[2][2]=1;
        tr[x].l=l,tr[x].r=r;
    }
    void pushUp(int x){
        tr[x].val=tr[ls(x)].val*tr[rs(x)].val;
    }
    void buildUp(int x,int l,int r){
        NewNode(x,l,r);
        if(l==r) return ;
        int mid=((l+r)>>1);
        buildUp(ls(x),l,mid);
        buildUp(rs(x),mid+1,r);
        pushUp(x);
    }
    void modify(int x,int pos,Martix val){
        if(tr[x].l==tr[x].r) return (void)(tr[x].val=val);
        int mid=(tr[x].l+tr[x].r)>>1;
        if(mid>=pos) modify(ls(x),pos,val);
        else modify(rs(x),pos,val);
        pushUp(x);
    }
} Tr;

Martix m1,m2,base,init;
int op[210000],fl[210000],fa[210000];
int getfa(int x){
    if(x==fa[x]) return x;
    return fa[x]=getfa(fa[x]);
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    // freopen("bracket4.in","r",stdin);
    // freopen("bracket4.out","w",stdout);
    int n;cin>>n;Tr.buildUp(1,1,n);
    for(int i=1;i<=n;i++) fa[i]=i;
    m1.a[0][0]=m1.a[1][0]=m1.a[1][1]=m1.a[2][0]=m1.a[2][1]=m1.a[2][2]=1;
    m2.a[0][0]=m2.a[2][0]=m2.a[2][1]=m2.a[2][2]=1;
    base.a[0][0]=base.a[1][1]=base.a[2][2]=1;
    init.a[0][0]=init.a[0][1]=init.a[0][2]=1;
    for(int i=1;i<=n;i++){
        int opt;cin>>opt;op[i]=opt;
        if(opt==1) Tr.modify(1,i,m1);
        if(opt==2) Tr.modify(1,i,m2);
        if(opt==3){
            int x;cin>>x;
            if(op[x]==1 or op[x]==2) Tr.modify(1,x,base),fl[x]=true,fa[i]=x;
            else{
                fa[i]=getfa(x);
                if(fl[fa[i]]){
                    if(op[fa[i]]==1) Tr.modify(1,fa[i],m1);
                    if(op[fa[i]]==2) Tr.modify(1,fa[i],m2);
                    fl[fa[i]]=false;
                }else{
                    Tr.modify(1,fa[i],base),fl[fa[i]]=true;
                }
            }
        }
        // cout<<Tr.tr[1].l<<" "<<Tr.tr[1].r<<"\n";
        // for(int i=0;i<=2;i++){
        //     for(int j=0;j<=2;j++){
        //         cout<<Tr.tr[1].val.a[i][j]<<" ";
        //     }
        //     cout<<'\n';
        // }
        cout<<(init*Tr.tr[1].val).a[0][0]<<'\n';
    }
    return 0;
}

```
