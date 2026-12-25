## 前言

本人第一次写这么详细，写得不好请指出。

## 思路
### Lucas 定理

$$C_n^m \equiv C_{\lfloor\frac{n}{p}\rfloor}^{\lfloor\frac{m}{p}\rfloor} \times C_{n \bmod p}^{m \bmod p} \pmod p$$

简单证明一下。

#### 引理 1

$C_n^m$ 就是 $(1+x)^n$ 展开后 $x^m$ 的系数，这个根据二项式定理可得。

#### 引理 2

$(1+x)^p  = \sum_{i=0}^{p}C_p^i \times x^{p-i} $

又由于：

$C_{p}^{i}= \frac{p!}{(p-i)!i!}$

右式分母当且仅当 $i=0$ 或 $i=p$ 时才含有质因子 $p$，所以：$\sum_{i=1}^{p-1} C_p^i  \equiv 0 \pmod p$。

$$(1+x)^p =\sum_{i=0}^{p}C_p^i \times x^{p-i} \equiv x^p+1 \pmod p$$

#### 最终证明

我们设 $n=qp+s$，$m=tp+r$，其中 $r,s \le p-1$。

由引理 1 的式子拓展。

$$(1+x)^n$$
$$=(1+x)^{qp}\times (1+x)^s$$

再由于引理 2。

$$\equiv(1+x^p)^q\times (1+x)^s \pmod p$$
$$\equiv(\sum_{i=0}^q C_q^i \times x^{p(q-i)})\times(\sum_{i=0}^{s}C_s^i \times x^{s-i}) \pmod p$$

而我们要的得到的是 $x^m=x^{tp}\times x^r$ 的系数。

显然 $x^{tp}$ 在 $(\sum_{i=0}^q C_q^i \times x^{p(q-i)})$ 里面，$x^r$ 在 $(\sum_{i=0}^{s}C_s^i \times x^{s-i})$ 里面。

代入得到 $x^{tp}$ 的系数为 $C_q^{q-t}=C_q^{t}$，$x^r$ 的系数为 $C_s^{s-r}=C_s^r$。那么 $x^m$ 的系数就为 $C_q^t\times C_r^s = C_{\lfloor\frac{n}{p}\rfloor}^{\lfloor\frac{m}{p}\rfloor} \times C_{n \bmod p}^{m \bmod p} \pmod p$。

所以:

$C_n^m = C_{\lfloor\frac{n}{p}\rfloor}^{\lfloor\frac{m}{p}\rfloor} \times C_{n \bmod p}^{m \bmod p} \pmod p$

证毕。

### 推式子

回到原问题，知道了 Lucas，接下来就简单了。

首先，原问题可以转化为下列这个式子。

$$\sum_{i=0}^k C_n^i \pmod p$$

运用 Lucas，可以变成以下的式子。

$$\sum_{i=0}^k C_{\lfloor\frac{n}{p}\rfloor}^{\lfloor\frac{i}{p}\rfloor} \times C_{n \bmod p}^{i \bmod p}$$


类似于分块，提取 $C_{n \bmod p}^{i \bmod p}$，省略号表示一个不满的块，变成下式。

$$=\sum_{i=0}^{p-1}C_{n \bmod p}^{i } \times (\sum_{j=0}^{\lfloor \frac{k}{p}\rfloor-1}C_{\lfloor\frac{n}{p}\rfloor}^{j}) + ...$$

这个乘法两边的东西和最开始的式子很像，所以可以继续递归。


省略的东西是什么呢？

$$\sum_{i=0}^{k \bmod p}C_{\lfloor \frac{n}{p}\rfloor}^{\lfloor \frac{k}{p}\rfloor}\times C_{n \bmod p}^{i}$$

乘法左边直接用 Lucas，右边继续递归。

设：
$$f(n,k)=\sum_{i=0}^k C_n^i \pmod p$$

那么：
$$f(n,k) \equiv f(n \bmod p,p-1)\times f(\lfloor \frac{n}{p} \rfloor,\lfloor \frac{k}{p} \rfloor-1)+f(n \bmod p,k \bmod p)\times C(\lfloor \frac{n}{p} \rfloor,\lfloor \frac{k}{p} \rfloor)\pmod p$$

在预处理出 $n,k\le p-1$ 的答案，问题就解决了。

## AC CODE

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define p 2333
inline int qpow(int x,int t){
	int ans=1;
	while(t){
		if(t&1){
			ans=(ans*x)%p;
		}
		x=(x*x)%p;
		t>>=1;
	}
	return ans;
}
int fac[2505],inv[2505],f[2505][2505];
void init(){
	fac[0]=1;
	for(int i=1;i<=2332;i++){
		fac[i]=fac[i-1]*i%p;
	}
	inv[2332]=qpow(fac[2332],p-2);
	for(int i=2331;i>=0;i--){
		inv[i]=inv[i+1]*(i+1)%p;
	}
}
int C(int n,int m){
    if(n<m)return 0;
    if(n==m)return 1;
	return fac[n]*inv[m]%p*inv[n-m]%p;
}
int Lucas(int n,int m){
    if(n<m)return 0;
    if(m==0)return 1;
    return Lucas(n/p,m/p)*C(n%p,m%p)%p;
}
int slove(int n,int k){
    if(n==0||k==0){
        return 1;
    }
    if(k<0){
        return 0;
    }
    if(n<p&&k<p){
        return f[n][k];
    }
    return (slove(n%p,p-1)*slove(n/p,k/p-1)%p+slove(n%p,k%p)*Lucas(n/p,k/p)%p)%p;
}
int T;
signed main(){
    init();
    cin>>T;
    for(int i=0;i<=p;i++){
        f[i][0]=1;
        for(int j=1;j<=p;j++){
            f[i][j]=(f[i][j-1]+C(i,j))%p;
        }   
    }
    while(T--){
        int n,k;
        cin>>n>>k;
        cout<<slove(n,k)<<endl;
    }
    return 0;
}
```
