本题中，除了 ddp 做法的题解，其他题解都或多或少有些问题，甚至出现了错误的证明。

做法一：

命题一：一定存在一种最优的划分方案，满足对于每一段 $[l,r]$，有 $\min(a_l,a_r)=\min\limits_{i\in [l,r]}a_i,\max(a_l,a_r)=\max\limits_{i\in [l,r]}a_i$。

证明：反证法，设 $a_p=\min\limits_{i\in [l,r]}a_i,a_q=\max\limits_{i\in [l,r]}a_i$，不失一般性地，假设 $p<q$。则当前贡献为 $a_q-a_p$，将区间拆为 $[l,p-1],[p,q],[q+1,r]$，则贡献为 $a_q-a_p+|a_r-a_{q+1}|+|a_{p-1}-a_l|$。

命题二：一定存在一种最优的划分方案，形如每一段的数内部单调不增或不降。

证明：首先长度为 $1$ 的区间不理会。还是反证，对于区间 $[l,r]$，假设 $a_l\le a_r$，存在 $p$ 满足 $a_l\le a_p>a_{p+1}\le a_r$。则将其拆成 $[l,p],[p+1,r]$ 一定不劣。

有了命题二后问题变得简单了许多。对于每一个区间 $[l,r]$，贡献形如 $|a_r-a_{l-1}|$，考虑拆贡献，在差分序列 $b_i=a_i-a_{i-1}$ 上考虑，贡献变为了 $\sum\limits_{i\in [l+1,r]}|b_i|$。观察哪些数在 $b$ 中产生了贡献，容易发现，对于任意极长连续段，$b$ 应当同号。这将问题转化为了另一形式：在序列里选出一些数，贡献为每个数的绝对值之和，要求不能存在两个相邻的异号的数都被选取。这启示我们进行分治，合并两个区间只需要关注交界处的符号，如果交界处异号，则这两个位置不能同时选，只需要处理出区间两个端点分别选或者不选四种情况即可。

区间修改在差分时变为了单点改。用线段树快速维护上述分治即可。

所以，部分题解中的区间一定是极长的单调区间就实属无稽之谈，忽略了长度为 $1$ 的区间的存在性。例如以下数据就能解决掉这个结论：

```1 4 -3 -4```

做法二：

划分区间难以快速计算，考虑从最小值和最大值出发，选取偶数个数，相邻的进行配对，贡献两数差的绝对值。容易得到一个递推：$f_{i,0/1/2}$ 为前 $i$ 个数，当前存在一个最小值/最大值未配对，或者什么没有需要配对的数。观察转移只与前一个数有关，且 $(\max,+)$ 有分配律和结合律，可以进行 ddp。但是本题较为特殊的地方是要支持区间加。$\prod (A_i+K)$ 与 $\prod A_i$ 在 $(\max,+)$ 运算下的差值是很好算的，但是这里的修改是给所有 $a_i$ 的位置加 $k$。一眼瞪不出来，可以打表找个规律，证明考虑展开证明。但是这种做法应当拓展性不强，因为与矩阵乘法的形式和转移矩阵有关。

给出两种做法的代码：


```cpp
#include <bits/stdc++.h>
using namespace std;
namespace Le0{
#define LL long long
const int N=2e5+5;
int n,Q;
LL a[N],f[N][3];
// LL solve(){
//     memset(f,0xc0,sizeof(f));
//     f[0][0]=0;  
//     for(int i=1;i<=n;i++){
//         f[i][0]=max({f[i-1][0],f[i-1][1]+a[i],f[i-1][2]-a[i]});
//         f[i][1]=max({f[i-1][1],f[i-1][0]-a[i]});
//         f[i][2]=max({f[i-1][2],f[i-1][0]+a[i]});
//     }
//     return f[n][0];
// }
struct mat{
    LL a[3][3];
    mat(){memset(a,0xc0,sizeof(a));}
    LL* operator[](int x){return a[x];}
    void I(){memset(a,0,sizeof(a));}
    void prin(){
        for(int i=0;i<3;i++){
            for(int j=0;j<3;j++){
                cout<<a[i][j]<<' ';
            }cout<<'\n';
        }cout<<"ed\n";
    }
}t[N<<2];
mat operator*(mat a,mat b){
    mat c;
    for(int i=0;i<3;i++)
        for(int k=0;k<3;k++)
            for(int j=0;j<3;j++)
                c[i][j]=max(c[i][j],a[i][k]+b[k][j]);
    return c;
}
mat operator+(mat a,mat b){
    for(int i=0;i<3;i++)
        for(int j=0;j<3;j++)
            a[i][j]+=b[i][j];
    return a;
}
struct seg{
    LL tg[N<<2];
    void pp(int p){t[p]=t[p<<1]*t[p<<1|1];}
    void build(int p,int l,int r){
        if(l==r){
            t[p][0][1]=t[p][2][0]=-a[l];
            t[p][0][2]=t[p][1][0]=a[l];
            t[p][0][0]=t[p][1][1]=t[p][2][2]=0;
            return;
        }int mid=l+r>>1;
        build(p<<1,l,mid);build(p<<1|1,mid+1,r);
        pp(p);
    }
    void add(int p,int l,int r,LL k){
        tg[p]+=k;
        mat c;c.I();
        c[0][1]=-k;c[0][2]=k;
        c[1][0]=k;c[1][2]=2ll*k;
        c[2][0]=-k;c[2][1]=-2ll*k;
        t[p]=t[p]+c;
    }
    void pd(int p,int l,int r){
        if(tg[p]){
            int mid=l+r>>1;
            add(p<<1,l,mid,tg[p]);
            add(p<<1|1,mid+1,r,tg[p]);
            tg[p]=0;
        }
    }
    void modify(int p,int l,int r,int ql,int qr,int x){
        if(l>=ql&&r<=qr){
            add(p,l,r,x);
            return;
        }int mid=l+r>>1;pd(p,l,r);
        if(ql<=mid) modify(p<<1,l,mid,ql,qr,x);
        if(qr>mid) modify(p<<1|1,mid+1,r,ql,qr,x);
        pp(p);
    }
}sg;
int main(){
    cin>>n>>Q;
    for(int i=1;i<=n;i++) cin>>a[i];
    sg.build(1,1,n);
    for(int i=1,l,r,x;i<=Q;i++){
        cin>>l>>r>>x;
        sg.modify(1,1,n,l,r,x);
        mat c;c[0][0]=0;
        cout<<(c*t[1])[0][0]<<'\n';
    }
    return 0;
}
}
int main(){
    ios::sync_with_stdio(0),cin.tie(0);
    return Le0::main();
}
```


```cpp
#include <bits/stdc++.h>
using namespace std;
namespace Le0{
#define LL long long
const int N=2e5+5;
const LL inf=1e18;
int n,Q;
LL a[N],b[N];
struct node{
    LL v[2][2];int l,r;
    node(){v[0][0]=v[0][1]=v[1][0]=v[1][1]=-inf;}
    void prin(){
        cout<<l<<" "<<r<<"\n";
        cout<<v[0][0]<<" "<<v[0][1]<<" "<<v[1][0]<<" "<<v[1][1]<<'\n';
    }
}t[N<<2];
bool ck(LL x){return x>=0;}
node mg(node A,node B){
    node C;C.l=A.l;C.r=B.r;
    for(int i=0;i<2;i++){
        for(int j=0;j<2;j++){
            for(int ii=0;ii<2;ii++){
                for(int jj=0;jj<2;jj++){
                    if(b[A.r]>0&&b[B.l]<0&&ii==1&&jj==1) continue;
                    if(b[A.r]<0&&b[B.l]>0&&ii==1&&jj==1) continue;
                    C.v[i][j]=max(C.v[i][j],A.v[i][ii]+B.v[jj][j]);
                }
            }
        }
    }
    return C;
}
struct seg{
    void build(int p,int l,int r){
        t[p].l=l;t[p].r=r;
        if(l==r){
            t[p].v[0][0]=0;t[p].v[1][1]=abs(b[l]);
            return;
        }int mid=l+r>>1;
        build(p<<1,l,mid);build(p<<1|1,mid+1,r);
        t[p]=mg(t[p<<1],t[p<<1|1]);
    }
    void modify(int p,int l,int r,int x){
        if(l==r){
            t[p].v[0][0]=0;t[p].v[1][1]=abs(b[l]);
            return;
        }int mid=l+r>>1;
        if(x<=mid) modify(p<<1,l,mid,x);
        else modify(p<<1|1,mid+1,r,x);
        t[p]=mg(t[p<<1],t[p<<1|1]);
    }
}sg;
int main(){
    cin>>n>>Q;
    for(int i=1;i<=n;i++) cin>>a[i];
    for(int i=1;i<=n;i++) b[i]=a[i]-a[i-1];
    sg.build(1,1,n);
    for(int i=1,l,r,x;i<=Q;i++){
        cin>>l>>r>>x;
        b[l]+=x; b[r+1]-=x; sg.modify(1,1,n,l);
        if(r<n) sg.modify(1,1,n,r+1);
        cout<<max(t[1].v[0][1],t[1].v[0][0])<<'\n';
    }
    return 0;
}
}
int main(){
    ios::sync_with_stdio(0),cin.tie(0);
    return Le0::main();
}
```
