朴素做法是把每个 $X_i,Y_i$ 的每一个都压成 $30$ 位二进制数，这样串长就是 $60N$ 的。

既然朴素做法是 $60N$ 的，这正好是目标串长的两倍，故考虑去掉其中一半的部分。显然不可能去删除 $Y_i$，所以考虑把 $X_i$ 的信息省略。考虑怎么省略 $X_i$。

考虑如果 $X_i=i$ 怎么做，那显然是可以省略的。这给了我们一个启发，将一般情况归为特殊情况后再操作。

使用拉格朗日插值法，构造多项式函数 $f(x)$，满足 $f(X_i)=Y_i$。这样第一个人只需要把 $f(1),f(2),\dots,f(n)$ 的值传入，第二个人根据 $f(1),f(2),\dots,f(n)$ 来构造出 $f(x)$ 的通式即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define fr first
#define sc second
#define pii pair<int,int>
#define fo(i,l,r) for(int i=l;i<=r;i++)
#define ro(i,r,l) for(int i=r;i>=l;i--)
const int N=105,M=1e9+7;
int type,n,x[N],y[N];
int add(int x,int y){
    return (x+y)%M;
}
int mul(int x,int y){
    return x*y%M;
}
int mod(int x){
    return (x%M+M)%M;
}
int qpow(int x,int y){
    int rs=1;
    while (y){
        if (y&1)
            rs=mul(rs,x);
        y>>=1,x=mul(x,x);
    }
    return rs;
}
int getval(int k){
    int rs=0;
    fo(i,1,n){
        int s=y[i];
        fo(j,1,n)
            if (i!=j){
                s=mul(s,mod(k-x[j]));
                s=mul(s,qpow(mod(x[i]-x[j]),M-2));
            }
        rs=add(rs,s);
    }
    return rs;
}
namespace Alice{
    void solve(){
        cin>>n;
        fo(i,1,n)
            cin>>x[i]>>y[i];
        cout<<30*n<<'\n';
        fo(i,1,n){
            int v=getval(i);
            ro(j,29,0)
                cout<<((v>>j)&1);
        }
        cout<<'\n';
    }
}
namespace Bob{
    int q,k;
    string s;
    void solve(){
        cin>>n>>q>>k>>s;
        fo(i,1,n){
            x[i]=i;
            fo(j,i*30-30,i*30-1)
                y[i]=y[i]*2+s[j]-'0';
        }
        while (q--){
            int x;
            cin>>x;
            cout<<getval(x)<<'\n';
        }
    }
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>type;
    if (type==1)
        Alice::solve();
    else Bob::solve();
    return 0;
}
```
