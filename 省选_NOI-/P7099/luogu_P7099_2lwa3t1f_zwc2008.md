## 提供矩阵快速幂的解法

设 $f_i$ 为 $i$ 到虫洞的期望次数，显然有：
$$
f_i=\frac{f_{i-1}+f_{i+1}}{2}+1\\
f_{i+1}=2f_i-f_{i-1}-2
$$
根据随机游走的套路，使用待定系数法，设 $f_i=k_if_{l+1}+b_i$ 。则有：
$$
k_i=2k_{i-1}-k_{i-2}\\b_i=2b_{i-1}-b_{i-2}-2
$$
由于 $f_r=k_rf_{l+1}+b_r=0$ 则 $f_{l+1}=\frac{-b_r}{k_r}$ ，然后就可以递推预处理出每一个点的 $f$ 。

时间复杂度 $O(\max(x_i))$ ，期望得分 $70$ 分。
:::info[Code]
```c++
#include<bits/stdc++.h>
using namespace std;
#define int long long
const signed P=998244353;
const int N=1e5+5;

int read(){
    int ans=0;
    char c=getchar();
    bool f=0;
    for(;!isdigit(c);c=getchar())if(c=='-')f=1;
    for(;isdigit(c);c=getchar())ans=(ans<<=1)+(ans<<2)+(c^48);
    return f?-ans:ans;
}

void print(int x){
    if(x<0)x=-x,putchar('-');
    if(x>9)print(x/10);
    putchar(x%10|48);
}

int x[N],n,q,k[N],b[N],f[N];

signed main(){
    read();n=read();q=read();
    for(int i=1;i<=n;++i)x[i]=read();
    sort(x+1,x+n+1);
    n=unique(x+1,x+n+1)-x-1;
    for(int i=1;i<n;++i){
        int l=x[i],r=x[i+1];
        k[l]=0;b[l]=0;k[l+1]=1;
        for(int i=l+2;i<=r;++i){
            k[i]=(2*k[i-1]-k[i-2]+P)%P;
            b[i]=(2*b[i-1]-b[i-2]+P-2)%P;
        }
        f[l+1]=(P-b[r])*power(k[r],P-2)%P;
        for(int i=l+2;i<=r;++i){
            f[i]=(k[i]*f[l+1]+b[i])%P;
        }
    }
    int ans1=0,ans2=0,ans3=0,ans4=0;
    for(int i=1;i<=q;++i){
        int x=read(),ans=f[x];
        ans1^=ans;
        ans2+=(ans&1);
        ans3=max(ans3,ans);
        ans4=min(ans4,ans);
    }
    print(ans1);putchar('\n');
    print(ans2);putchar('\n');
    print(ans3);putchar('\n');
    print(ans4);putchar('\n');
    return 0;
}
```
:::

显然， $k$ 和 $b$ 都可以使用矩阵快速幂优化。容易构造以下矩阵：
$$
\begin{bmatrix}2&-1\\1&0\end{bmatrix}\times
\begin{bmatrix}k_{i-1}\\k_{i-2}\end{bmatrix}=
\begin{bmatrix}k_i\\k_{i-1}\end{bmatrix}
$$

$$
\begin{bmatrix}2&-1&-2\\1&0&0\\0&0&1\end{bmatrix}\times
\begin{bmatrix}b_{i-1}\\b_{i-2}\\1\end{bmatrix}=
\begin{bmatrix}b_i\\b_{i-1}\\1\end{bmatrix}\\
$$

则可以在 $O(n\log max(a_i))$ 时间复杂度内算出每个 $f_{l+1}$ 的值，需要带较大常数。

对于每一个询问，由于已经有了 $f_l$ 和 $f_{l+1}$ 两个初始值，可以直接用矩阵快速幂求出$f_y$ 。
$$
\begin{bmatrix}2&-1&-2\\1&0&0\\0&0&1\end{bmatrix}\times
\begin{bmatrix}f_{i-1}\\f_{i-2}\\1\end{bmatrix}=
\begin{bmatrix}f_i\\f_{i-1}\\1\end{bmatrix}\\
$$
然后写完交了一发，不出所料T到了70分 ~~和暴力一个分~~。
:::info[Code]
```c++
#include<bits/stdc++.h>
using namespace std;
#define int long long
const signed P=998244353;
const int N=1e5+5;

int read(){
    int ans=0;
    char c=getchar();
    bool f=0;
    for(;!isdigit(c);c=getchar())if(c=='-')f=1;
    for(;isdigit(c);c=getchar())ans=(ans<<=1)+(ans<<2)+(c^48);
    return f?-ans:ans;
}

void print(int x){
    if(x<0)x=-x,putchar('-');
    if(x>9)print(x/10);
    putchar(x%10|48);
}

int x[N],n,q,f[N];

int power(int x,int y){
    int ans=1;
    while(y){
        if(y&1)ans=ans*x%P;
        x=x*x%P;
        y>>=1;
    }
    return ans;
}

struct matrix{
    int a[3][3];

    void init(int op=0){
        for(int i=0;i<3;++i)for(int j=0;j<3;++j)a[i][j]=0;
        if(op==1)a[0][0]=a[1][1]=a[2][2]=1;
    }

    void operator=(const matrix &m){
        for(int i=0;i<3;++i)for(int j=0;j<3;++j)a[i][j]=m.a[i][j];
    }

    matrix operator*(const matrix &m)const{
        matrix ans;ans.init();
        for(int i=0;i<3;++i){
            for(int j=0;j<3;++j){
                for(int k=0;k<3;++k){
                    ans.a[i][j]+=a[i][k]*m.a[k][j];
                }
                ans.a[i][j]%=P;
            }
        }
        return ans;
    }
}state,st2;

matrix power(matrix x,int y){
    matrix ans;ans.init(1);
    while(y){
        if(y&1)ans=ans*x;
        x=x*x;
        y>>=1;
    }
    return ans;
}

signed main(){
    state.init();st2.init();
    state.a[0][0]=2;state.a[0][1]=-1;state.a[0][2]=-2;state.a[1][0]=1;state.a[2][2]=1;
    st2.a[0][0]=2;st2.a[0][1]=-1;st2.a[1][0]=1;
    read();n=read();q=read();
    for(int i=1;i<=n;++i)x[i]=read();
    sort(x+1,x+n+1);
    n=unique(x+1,x+n+1)-x-1;
    for(int i=1;i<n;++i){
        int l=x[i],r=x[i+1];
        matrix k;k.init(0);k.a[0][0]=1;
        matrix b;b.init(0);b.a[2][0]=1;
        k=power(st2,r-l-1)*k;b=power(state,r-l-1)*b;
        f[i]=(P-b.a[0][0])*power(k.a[0][0],P-2)%P;
    }
    int ans1=0,ans2=0,ans3=0,ans4=0,ans;
    for(int i=1;i<=q;++i){
        int v=read();
        int p=upper_bound(x+1,x+n+1,v)-x-1;
        if(x[p]==v)ans=0;
        else{
            matrix an;an.init(0);an.a[0][0]=f[p];an.a[2][0]=1;
            an=power(state,v-x[p]-1)*an;
            ans=an.a[0][0];
        }
        ans1^=ans;
        ans2+=(ans&1);
        ans3=max(ans3,ans);
        ans4=min(ans4,ans);
    }
    print(ans1);putchar('\n');
    print(ans2);putchar('\n');
    print(ans3);putchar('\n');
    print(ans4);putchar('\n');
    return 0;
}
```
:::

考虑该算法的瓶颈在于回答每次询问， $q\le 5\times 10^6$ 太大，矩阵快速幂又自带 $27$ 倍常数，不能用矩阵快速幂回答每次询问。这时就需要注意到 $f$ 的一些性质(~~话说是怎么注意到的~~)：
$$
(f_{i+1}-f_i)-(f_i-f_{i-1})=2
$$
即 $f$ 数组的二次差分为常数，因而 $f$ 在每一段内为二次函数。

已知有 $f_l=f_r=0$ ，又在预处理中用矩阵快速幂算出 $f_{l+1}$ ，三点可确定二次函数，直接待定系数法，用高斯消元即可，~~当然也可以用拉格朗日插值法~~。

其实， $k$ 和 $b$ 具有与 $f$ 相同的性质，也可以类似的求解，但其复杂度不是瓶颈，而且矩阵快速幂写了不能白写，于是就偷下懒，直接用矩阵快速幂即可。
:::info[Code]


```c++
#include<bits/stdc++.h>
using namespace std;
#define int long long
const signed P=998244353;
const int N=1e5+5;

int read(){
    int ans=0;
    char c=getchar();
    bool f=0;
    for(;!isdigit(c);c=getchar())if(c=='-')f=1;
    for(;isdigit(c);c=getchar())ans=(ans<<=1)+(ans<<2)+(c^48);
    return f?-ans:ans;
}

void print(int x){
    if(x<0)x=-x,putchar('-');
    if(x>9)print(x/10);
    putchar(x%10|48);
}

int power(int x,int y){
    int ans=1;
    while(y){
        if(y&1)ans=ans*x%P;
        x=x*x%P;
        y>>=1;
    }
    return ans;
}

struct matrix{
    int a[3][3];

    void init(int op=0){
        for(int i=0;i<3;++i)for(int j=0;j<3;++j)a[i][j]=0;
        if(op==1)a[0][0]=a[1][1]=a[2][2]=1;
    }

    void operator=(const matrix &m){
        for(int i=0;i<3;++i)for(int j=0;j<3;++j)a[i][j]=m.a[i][j];
    }

    matrix operator*(const matrix &m)const{
        matrix ans;ans.init();
        for(int i=0;i<3;++i){
            for(int j=0;j<3;++j){
                for(int k=0;k<3;++k){
                    ans.a[i][j]+=a[i][k]*m.a[k][j];
                }
                ans.a[i][j]%=P;
            }
        }
        return ans;
    }
}state,st2;

matrix power(matrix x,int y){
    matrix ans;ans.init(1);
    while(y){
        if(y&1)ans=ans*x;
        x=x*x;
        y>>=1;
    }
    return ans;
}

struct node{
    int a,b,c;
}g[N];

int a[10][10];
int x[N],n,q,f[N];

void solve(){
    int n=3;
    for(int i=1;i<=n;++i){
        int v=power(a[i][i],P-2);
        for(int j=i;j<=n+1;++j)a[i][j]=a[i][j]*v%P;
        for(int j=1;j<=n;++j){
            if(j==i)continue;
            int v=a[j][i];
            for(int k=i;k<=n+1;++k)a[j][k]=(a[j][k]-v*a[i][k]%P+P)%P;
        }
    }
}

void init(int i){
    int l=x[i],r=x[i+1];
    matrix k;k.init(0);k.a[0][0]=1;
    matrix b;b.init(0);b.a[2][0]=1;
    k=power(st2,r-l-1)*k;b=power(state,r-l-1)*b;
    f[i]=(P-b.a[0][0])*power(k.a[0][0],P-2)%P;
    a[1][1]=l*l%P;a[1][2]=l;a[1][3]=1;a[1][4]=0;
    a[2][1]=(l+1)*(l+1)%P;a[2][2]=l+1;a[2][3]=1;a[2][4]=f[i];
    a[3][1]=r*r%P;a[3][2]=r;a[3][3]=1;a[3][4]=0;
    solve();
    g[i].a=a[1][4];g[i].b=a[2][4];g[i].c=a[3][4];
}

signed main(){
    state.init();st2.init();
    state.a[0][0]=2;state.a[0][1]=-1;state.a[0][2]=-2;state.a[1][0]=1;state.a[2][2]=1;
    st2.a[0][0]=2;st2.a[0][1]=-1;st2.a[1][0]=1;
    read();n=read();q=read();
    for(int i=1;i<=n;++i)x[i]=read();
    sort(x+1,x+n+1);
    n=unique(x+1,x+n+1)-x-1;
    for(int i=1;i<n;++i)init(i);
    int ans1=0,ans2=0,ans3=0,ans4=0,ans;
    for(int i=1;i<=q;++i){
        int v=read();
        int p=upper_bound(x+1,x+n+1,v)-x-1;
        if(x[p]==v)ans=0;
        else{
            ans=(v*v%P*g[p].a+v*g[p].b%P+g[p].c)%P;
        }
        ans1^=ans;
        ans2+=(ans&1);
        ans3=max(ans3,ans);
        ans4=min(ans4,ans);
    }
    print(ans1);putchar('\n');
    print(ans2);putchar('\n');
    print(ans3);putchar('\n');
    print(ans4);putchar('\n');
    return 0;
}
```


:::

话说个人认为从待定系数法 $\to$ 矩阵快速幂的思想过程比推式子更加自然，毕竟都是经典的套路，于是有了这篇题解。
