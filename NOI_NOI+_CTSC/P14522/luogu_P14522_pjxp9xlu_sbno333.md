首先考虑如何 $O(1)$ 实现运算。

其实就是和第二个数按位取反的与运算。

```cpp
inline int op(int x,int y){
    return x&(~y);
}
```

考虑如何计算单个 $f(l,r)$。

我们容易看出两个数操作后结果不大于最大值。

以下说 $a$ 和 $b$ 运算等价于 $x\ominus y$。

考虑最后一步是最大值和某个数做运算。

第二个数我们希望小，于是倒数第二步是某个数和次大值运算。

当然，这不一定优，但是是一个不错的构造方法，说明我们已经入手了这道题。

进一步的，我们思考运算顺序，发现倒数第一步必然是某个原序列的数和另外一个数运算，否则可以调整让答案不劣。

倒数第二步以前为了变小，所以就是一个数不停和别的数运算。

然后发现可以表示为形如 $a\ominus(b\ominus c\ominus d\dots)$ 的形式。

如果 $a$ 取最大值，考虑后面一坨怎么不让运算后变小。

考虑若某一位至少有两个数这一位是 $1$，那么这一位咋运算都是 $0$。

否则如果恰有一个数这一位是 $1$，当这个数放到 $b$ 的位置时这一位取到 $1$，否则是 $0$。

于是设每个数权值为这个数放到 $b$ 的位置上后运算的结果。

考虑权值不交，所以当有 $30$ 个以上的数时，必然有至少一个数权值为 $0$，于是就能取到最大值。

于是这类情况单调栈计算一下，考虑所有长度在 $30$ 以内的区间的答案咋计算。

此时有 $O(n\log V)$ 个区间。

我们枚举 $a$，然后枚举计算别的数的权值，实现精细就是 $O(n\log^3 V)$ 的，不敢写。

于是考虑 $a$ 很多时候都是取最大值，发现很少的时候才能取到次大值，考虑能否取第 $3$ 大。

考虑第 $3$ 大最高的和二者不同的位，如果在这一位。

最大值是 $1$，次大和第 $3$ 大是 $0$，那么此时还是放最大值更优秀。

如果最大是 $1$，次大也是 $1$，第三大是 $0$，那么放第三大也不优秀。

因此得证。

于是删掉了一只 $\log$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int mod=998244353;
const int B=30;
int n;
int a[200009];
int stk[200009];
int inn;
int l[200009];
int r[200009];
inline int op(int x,int y){
    return x&(~y);
}
int z[29];
int c[B];
inline void add(int x){
    ++inn;
    c[inn]=0;
    for(int i=0;i<29;i++){
        if((1ll<<i)&x){
            if(!z[i]){
                c[inn]^=(1ll<<i);
                z[i]=inn;
            }else{
                if(z[i]>-1)
                c[z[i]]^=(1ll<<i),z[i]=-1;
            }
        }
    }
}
signed main(){
    std::ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    a[0]=-1;
    //freopen("heal7.in","r",stdin);
    //freopen("heal.out","w",stdout);
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>a[i];
        r[i]=n;
    }
    for(int i=1;i<=n;i++){
        while(inn&&a[i]>=a[stk[inn]]){
            r[stk[inn]]=i-1;
            inn--;
        }
        l[i]=stk[inn]+1;
        stk[++inn]=i;
    }
    int ans;
    ans=0;
    for(int i=1;i<=n;i++){
        int ll,rr;
        ll=l[i],rr=r[i];
        ans+=(i-ll+1)*(rr-i+1)%mod*a[i]%mod;
        ans%=mod;
        for(int j=0;j<B&&i+j<=rr;j++){
            int s;
            s=i+j-B+1;
            s=max(s,ll);
            ans-=(i-s+1)*a[i]%mod;
            ans+=mod;
            ans%=mod;
        }
    }
    for(int i=1;i<=n;i++){
        ans+=a[i];
        ans%=mod;
        int x,y;
        x=i,y=0;
        for(int i=0;i<29;i++){
            z[i]=0;
            c[i]=0;
        }
        inn=0;
        for(int j=i+1;j<=n&&j-i+1<=B;j++){
            if(a[j]>a[x]){
                if(y)
                add(a[y]);
                y=x;
                x=j;
            }else if(a[j]>a[y]){
                if(y)
                add(a[y]);
                y=j;
            }else{
                add(a[j]);
            }
            int ma;
            ma=0;int v;
            for(int k=1;k<=inn;k++){
                int u;
                int z;
                z=(a[y]&c[k]);
                u=(c[k]^z);
                ma=max(ma,op(a[x],u));
            }
            v=a[y];
            for(int i=0;i<29;i++){
                if(z[i]&&((1ll<<i)&v)){
                    v^=(1ll<<i);
                }
            }
            ma=max(ma,op(a[x],v));
            for(int k=1;k<=inn;k++){
                int u;
                int z;
                z=(a[x]&c[k]);
                u=(c[k]^z);
                ma=max(ma,op(a[y],u));
            }
            v=a[x];
            for(int i=0;i<29;i++){
                if(z[i]&&((1ll<<i)&v)){
                    v^=(1ll<<i);
                }
            }
            ma=max(ma,op(a[y],v));
            ans+=ma;
            ans%=mod;
            //cout<<ma<<endl;
        }
    }
    cout<<ans<<endl;
    return 0;
}
```
