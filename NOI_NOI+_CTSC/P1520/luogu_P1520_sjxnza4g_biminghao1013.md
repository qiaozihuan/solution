~~蒟蒻第一篇题解，求给过~~
# P1520 因式分解 题解
## 题意
给出 $n$，计算 $x^n-1$ 的因式分解。$n \le 5000$。

## 分圆多项式定义和相关性质
定义： 
$$
\omega_n=e^{\frac{2i\pi}{n}};
$$
$$
\Phi_n(x)=\prod_{1 \le d \le n,\gcd(d,n)=1}(x-\omega_n^d).
$$
则有
$$
\begin{aligned}
x^n-1&=\prod_{k=1}^n(x-\omega_n^k)\\
&=\prod_{d|n}\prod_{1 \le k \le d,\gcd(k,d)=1}(x-\omega_d^k)\\
&=\prod_{d|n}\Phi_d(x).
\end{aligned}
$$
下证这就是 $x^n-1$ 的因式分解，从两方面证明：

:::success[$\Phi_n(x)\in\mathbb Z[x]$]{open}
$n=1$ 时，$\Phi_1(x)=x-1\in\mathbb Z[x]$ 。  

假设对任意 $1 \le d<n$，都有 $\Phi_d(x)\in\mathbb Z[x]$。  
由于 $x^n-1=\prod_{d|n}\Phi_d(x)$，有 $\Phi_n(x)=\dfrac{x^n-1}{\prod_{d|n,d \not =n}\Phi_d(x)}$。  
因为 $\Phi_d(x)\in\mathbb Z[x]$，所以 $f_n(x)=\prod_{d|n,d \not =n}\Phi_d(x)\in\mathbb Z[x]$。  
因为 $\dfrac{x^n-1}{f_n(x)}=\Phi_n(x)=\prod_{1 \le d \le n,\gcd(d,n)=1}(x-\omega_n^d)\in\mathbb{C}[x]$，所以 $f_n(x)|(x^n-1)$。  
又因为 $f_n(x)、x^n-1\in\mathbb Z[x]$，所以 $\dfrac{x^n-1}{f_n(x)}\in\mathbb Q[x]$。  
又 $\Phi_n(x)=\prod_{1 \le d \le n,\gcd(d,n)=1}(x-\omega_n^d)$ 为首一多项式的乘积，也是首一多项式，同理 $f_n(x)$ 也是首一多项式。  
因此，$\Phi_n(x)=\dfrac{x^n-1}{\prod_{d|n,d \not =n}\Phi_d(x)}\in\mathbb Z[x]$。

由第二数学归纳法，命题成立。$\square.$
:::
::::success[$\Phi_n(x)$ 在 $\mathbb Q[x]$ 中不可约]{open}
设 $f(x)|\Phi_n(x)$，其中 $f(x)\in\mathbb Q[x]$， $f(x)$ 在 $\mathbb Q[x]$ 中不可约且 $f(\omega_n)=0$。

先证一个引理：$f(\omega_n^k)=0$ 则有 $f(\omega_n^{kp})=0$ $(\gcd(k,n)=1，
p为素数，\gcd(p,n)=1)$。
:::success[证明步骤]{open}
设 $f(\omega_n^k)=0$。  
因为 $f(x)|\Phi_n(x)|(x^n-1)$，可以设 $f(x)g(x)=x^n-1$，其中 $g(x)\in\mathbb Q[x]$。  
代入 $\omega_n^{kp}$：
$$
f(\omega_n^{kp})g(\omega_n^{kp})=(\omega_n^{kp})^n-1.
$$
假设 $f(\omega_n^{kp})\neq0$，由于右侧为零，必有 $g(\omega_n^{kp})=0$。  
所以 $\omega_n^k$ 是 $g(x^p)$ 的根，由于 $f(x)$ 在 $\mathbb Q[x]$ 中不可约且 $f(\omega_n^{k})=0$，必有 $f(x)|g(x^p)$。  
设 $g(x^p)=f(x)h(x)$ ，取 $\pmod{p}$，有
$$
\bar{g}(x^p) = \bar{g}(x)^p = \bar{f}(x)\bar{h}(x)(\bar{f},\bar{g},\bar{h}\in\mathbb F_p[x]),
$$
所以
$$
\bar{f}(x)|\bar{g}(x)^p.
$$
设 $u(x)|\bar{f}(x)$ 在 $\mathbb F_p[x]$ 中不可约，则有
$$
u(x)|\bar{g}(x).
$$
所以
$$
(u(x))^2|(\bar{f}(x)\bar{g}(x))=x^n-\bar{1}.
$$
但是 $x^n-\bar{1}$ 无重根，矛盾！故假设不成立， $f(\omega_n^{kp})=0$。$\square.$
:::
反复运用引理，可以得到 
$$
f(\omega_n^k)=0(\gcd(k,n)=1).
$$
所以
$$
\Phi_n(x)=\prod_{1 \le d \le n,\gcd(d,n)=1}(x-\omega_n^d)|f(x).
$$
故 $\Phi_n(x)=f(x)$ 在 $\mathbb Q[x]$ 中不可约。$\square.$
::::
由于以上两点，$x^n-1$ 的因式分解必为
$$
x^n-1=\prod_{d|n}\Phi_d(x).
$$
问题转化为计算每一个 $\Phi_d(x)$。

## 分圆多项式的计算
这里我给大家一个好用的小公式：
$$
\Phi_{np}(x)=\begin{cases}
\Phi_n(x^p) & ,p|n\\
\dfrac{\Phi_n(x^p)}{\Phi_n(x)} & ,p\not |n
\end{cases}
,p为素数。
$$
:::success[$\Phi_{np}(x)=\Phi_n(x^p),p|n$]{open}
$\Phi_{np}(x)$ 的所有根为 $\omega_{np}^k=e^{\frac{2ki\pi}{np}}，\gcd(k,np)=1$。  
$\Phi_n(x^p)$ 的所有根为 $(\omega_n^k)^{\frac 1 p}=e^{\frac{2ki\pi}{np}}，\gcd(k,n)=1$。  
所以仅需证 $\gcd(k,np)=1\iff \gcd(k,n)=1$。  
因为 $p|n$，所以这是显然的。$\square.$
:::
:::success[$\Phi_{np}(x)=\dfrac{\Phi_n(x^p)}{\Phi_n(x)},p\not |n$]{open}
$\Phi_{np}(x)$ 的所有根为 $\omega_{np}^k=e^{\frac{2ki\pi}{np}}，\gcd(k,np)=1$。  
$\Phi_n(x^p)$ 的所有根为 $(\omega_n^k)^{\frac 1 p}=e^{\frac{2ki\pi}{np}}，\gcd(k,n)=1$。  
$\Phi_n(x)$ 的所有根为 $\omega_n^k=e^{\frac{2ki\pi}{n}}，\gcd(k,n)=1$。  
$\Phi_n(x^p)$ 的所有根可以分为两类，$\gcd(k,p)=1$ 的和 $p|k$ 的。  
我们发现第一类是 $\Phi_{np}(x)$ 的所有根，而对于第二种有 $(\omega_n^k)^{\frac 1 p}=\omega_n^{\frac k p}$ 为 $\Phi_n(x)$ 的所有根。  
故 $\Phi_n(x^p)=\Phi_{np}(x)\Phi_n(x)$ ，变形得 $\Phi_{np}(x)=\dfrac{\Phi_n(x^p)}{\Phi_n(x)}$ 。$\square.$
:::
## 代码（不要照抄哈）
有了这些前提，代码就很好写了。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5005;
class p{//多项式
public:
    int n=-1;//次数，数学中正常来说取0多项式的次数为-inf
    int a[N]={0};//a[i]为x^i的系数
};
p operator/(p f,p g){//多项式除法，但没有处理余式
    int n=f.n,m=g.n;
    p zero;
    if(m==0)return zero;//正常来说f/0未定义，我们用0顶替一下，正常来说下面的代码不会出现这种情况
    if(m>n)return zero;//正常来说下面的代码不会出现这种情况
    int d=n-m;
    p h;
    h.n=d;
    while(d>=0){
        if(f.a[m+d]==0){
            d--;
            continue;
        }
        h.a[d]=f.a[m+d]/g.a[m];
        for(int j=0;j<=m;j++){
            f.a[j+d]-=h.a[d]*g.a[j];
        }
        d--;
    }
    return h;
}
bool operator<(p f,p g){//题目中要求的大小比较
    int n=f.n,m=g.n;
    if(n!=m)return n<m;
    for(int i=n;i>=0;i--){
        if(abs(f.a[i])!=abs(g.a[i])){
            return abs(f.a[i])<abs(g.a[i]);
        }
        else if(f.a[i]!=g.a[i]){
            return f.a[i]<g.a[i];
        }
    }
    return false;
}
void print(p f){//输出一个因式
    cout<<"(";
    if(f.a[f.n]==1)cout<<"";
    else if(f.a[f.n]==-1)cout<<"-";
    else if(f.a[f.n]<0)cout<<f.a[f.n];
    else cout<<"+"<<f.a[f.n];
    if(f.n==1)cout<<"x";
    else if(f.n==0){
        if(f.a[f.n]==1)cout<<"1";
        else if(f.a[f.n]==-1)cout<<"1";
    }
    else cout<<"x^"<<f.n;
    for(int i=f.n-1;i>=0;i--){
        if(f.a[i]==0)continue;
        else if(f.a[i]==1)cout<<"+";
        else if(f.a[i]==-1)cout<<"-";
        else if(f.a[i]<0)cout<<f.a[i];
        else cout<<"+"<<f.a[i];
        if(i==1)cout<<"x";
        else if(i==0){
            if(f.a[i]==1)cout<<"1";
            else if(f.a[i]==-1)cout<<"1";
        }
        else cout<<"x^"<<i;
    }
    cout<<")";
}
int sp(int x){//x的一个素因子
    for(int i=2;i*i<=x;i++){
        if(x%i==0){
            return i;
        }
    }
    return x;
}
p ppow(p f,int t){//这是用来计算f(x^t)的
    p r;
    r.n=f.n*t;
    for(int i=0;i<=f.n;i++){
        r.a[i*t]=f.a[i];
    }
    return r;
}
vector<p> Phi;//存储所有d|n的Phi_d(x)
int n_i[N];
int main(){
    int n;
    cin>>n;
    if(n==1){
        cout<<"x-1";//注意特判！！！不写会多一对括号
        return 0;
    }
    int tot=0;
    for(int i=1;i<=n;i++){
        if(n%i==0){
            n_i[i]=tot;//后续好查
            tot++;
            if(i==1){
                p res={1,{-1,1}};//res(x)=x-1
                Phi.push_back(res);
            }
            else{
                int x=sp(i);
                p f=Phi[n_i[i/x]];
                if((i/x)%x==0)Phi.push_back(ppow(f,x));
                else Phi.push_back(ppow(f,x)/f);
            }
        }
    }
    sort(Phi.begin(),Phi.end());//先排序一遍
    for(p f:Phi){
        print(f);//然后输出就行了
    }
    return 0;//完结撒花！
}
```
我说实话，我只是个蒟蒻，算不明白这么复杂的时间复杂度，但我知道能过。  
据 deepseek 所说，时间复杂度约为 $O(n^2)$。 

~~代码可能会很烂，见谅。~~
