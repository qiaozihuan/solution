好题。

首先，看到是生成树相关，且 $n\le 30$，考虑矩阵树定理。

此时我们需要转化 $\gcd$ 和边权和的限制。

$\gcd$ 可以使用欧拉反演，有：

$$\gcd(w_1,w_2,\dots,w_k)=\sum\limits_{i\mid \gcd(w_1,w_2,\dots,w_k)}\varphi(i)$$

接下来交换求和号，先枚举上文的 $i$，把满足边权 $w$ 是 $i$ 的倍数的边取出来，接下来就只需考虑边权和的限制。

先考虑有边权时矩阵树会变的怎样，考虑把边权 $w$ 看成 $w$ 条边权为 $1$ 的边，则此时用矩阵树定理就相当于求生成树边权积的和。

如何把边权和变成积的形式呢？

考虑一个创造性的思路，用一次函数 $wx+1$ 来代替边权 $w$。

这样最后结果的一次项就是生成树边权和的和。

因为要求行列式，这里定义一下一次函数的“运算”：


加法：$(ax+b)+(cx+d)=(a+c)x+(b+d)$

减法：$(ax+b)-(cx+d)=(a-c)x+(b-d)$

乘法：$(ax+b)(cx+d)=(ad+bc)x+bd$（因为我们不关心二次项）

求逆：$(ax+b)^{-1}=-\dfrac{ax}{b^2}+\dfrac{1}{b}$（类似多项式求逆）

除法是“被除数”乘上“除数”的逆。

如果要取反，直接乘 $-1$ 即可。

那这样就做完了，复杂度 $O(mV+n^3V)$，可能会被卡。

此时我们可以加剪枝，若我们选不出 $n-1$ 条边就 `continue` 掉，就可以把复杂度优化到 $mV+n^3m\dfrac{\max d(V)}{n-1}$，如果对找可用的边进行优化就可以 $V\log V+n^3m\dfrac{\max d(V)}{n-1}$，可以通过。

代码：


```cpp
#include<bits/stdc++.h>
#define ll long long
#define pii pair<int,int>
#define mk make_pair
#define fi first
#define se second
#define db long double
using namespace std;
const int N=2e5+10,mod=998244353;
void Add(int &a,int b){a+=b;if(a>=mod) a-=mod;}
void Sub(int &a,int b){a-=b;if(a<0) a+=mod;}
void Mul(int &a,int b){a=1ll*a*b%mod;}
int qp(int a,int b){
    int x=1;
    while(b){
        if(b&1) Mul(x,a);
        Mul(a,a);b>>=1;
    }return x;
}
int n,m;
struct edge{
    int u,v,w;
}e[1050];
struct info{
    int a,b;//ax+b
    friend info operator+(info a,info b);
    friend info operator-(info a,info b);
    friend info operator*(info a,info b);
    friend info operator/(info a,info b);
};
info operator+(info a,info b){
    return (info){(a.a+b.a)%mod,(a.b+b.b)%mod};
}
info operator-(info a,info b){
    return (info){(a.a-b.a+mod)%mod,(a.b-b.b+mod)%mod};
}
info operator*(info a,info b){
    return (info){(int)((1ll*a.b*b.a+1ll*a.a*b.b)%mod),(int)(1ll*a.b*b.b%mod)};
}
info operator/(info a,info b){
    return (info){(int)(1ll*qp(b.b,mod-2)*qp(b.b,mod-2)%mod
        *(mod-b.a)%mod),qp(b.b,mod-2)}*a;
}//(ax+b)(-a/b^2 x+1/b)=1(mod x^2)

info A[50][50];
info gak(){
    info res=(info){0,1};
    //for(int i=1;i<=n-1;i++){
    //    for(int j=1;j<=n-1;j++){
    //        cout<<A[i][j].a<<' ';
    //    }cout<<endl;
    //}
    for(int col=1;col<=n-1;col++){
        int row=col;
        for(int i=row+1;i<n;i++){
            if(A[i][col].b!=0){
                for(int j=1;j<n;j++){
                    swap(A[row][j],A[i][j]);
                }res=res*(info){0,mod-1};
            }
        }//cout<<A[row][col].b<<endl;
        if(A[row][col].b==0&&col!=n-1) return (info){0,0};
        for(int i=row+1;i<n;i++){
            info val=A[i][col]/A[row][col];
            //cout<<col<<' '<<val.a<<' '<<val.b<<endl;
            for(int j=col;j<n;j++){
                //cout<<"! "<<i<<' '<<j<<' '<<(val*A[row][j]).a<<' '<<(val*A[row][j]).b<<endl;
                A[i][j]=A[i][j]-(val*A[row][j]);
            }
        }res=res*A[row][col];
        //cout<<res.a<<' '<<res.b<<' '<<A[row][col].a<<' '<<A[row][col].b<<endl;
    }//cout<<res.a<<endl;
    return res;
}
int phi[N];bool isp[N];
int main(){
    cin>>n>>m;
    for(int i=1;i<=m;i++){
        cin>>e[i].u>>e[i].v>>e[i].w;
    }vector<int> p;
    for(int i=2;i<=N-10;i++){
        if(!isp[i]) p.push_back(i),phi[i]=i-1;
        for(auto j:p){
            if(i*j>N-10) break;
            phi[i*j]=phi[i]*(j-1);isp[i*j]=1;
            if(i%j==0){
                phi[i*j]=phi[i]*j;
                break;
            }
        }
    }phi[1]=1;
    int ans=0;
    for(int i=1;i<=N-10;i++){
        int cnt=0;
        for(int j=1;j<=m;j++) if(e[j].w%i==0) cnt++;
        if(cnt>=n-1){
            for(int j=1;j<=n;j++){
                for(int k=1;k<=n;k++){
                    A[j][k]=(info){0,0};
                }
            }
            for(int j=1;j<=m;j++){
                if(e[j].w%i==0){
                    int u=e[j].u,v=e[j].v,w=e[j].w;
                    A[u][u]=A[u][u]+(info){w,1};
                    A[v][v]=A[v][v]+(info){w,1};
                    A[u][v]=A[u][v]-(info){w,1};
                    A[v][u]=A[v][u]-(info){w,1};
                }
            }Add(ans,1ll*phi[i]*gak().a%mod);
            //cout<<i<<' '<<phi[i]<<endl<<endl;
        }
    }cout<<ans<<endl;
    return 0;
}
```
