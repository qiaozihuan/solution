注意到本题式子 $\displaystyle\sum_{i=1}^{\delta_{n}(2)}2^{\delta_{n}(2)-i}(-1)^{a_i}=\sum_{i=1}^{\delta_n(2)}2^{\delta_{n}(2)-i}-2\sum_{i=1}^{\delta_n(2)}2^{\delta_{n}(2)-i}[a_i\in \Z\backslash2\Z]=2^{\delta_{n}(2)}-1-2\sum_{i=1}^{\delta_n(2)}2^{\delta_{n}(2)-i}[a_i\in \Z\backslash2\Z]$。

  因为 $a_i=(2^i\bmod n)=2^i-n\Big\lfloor\dfrac{2^i}{n}\Big\rfloor\equiv\Big\lfloor\dfrac{2^i}{n}\Big\rfloor\pmod2$。

  即求 $\displaystyle\sum_{i=1}^{\delta_n(2)}2^{-i}[a_i\in \Z\backslash2\Z]$，记$t_i=[a_i\in \Z\backslash2\Z]=2\Big\{\dfrac{a_i}{2}\Big\}$。
  
  我们计算 $n=3\sim61$ 的所有值发现：$(0.t_1t_2……t_{\delta_n(2)})_2=\dfrac{1-2^{-m}}{n}$，考虑证明之。
  考虑 $v_i=(0.t_it_{i+1}……)_2$，则其为 $v_1-2^{-\delta_n(2)}v_{\delta_n(2)+1}$。
  
  考虑证明 $nv_1=nv_{\delta_n(2)+1}=1$，观察到要证明的式子与 $\delta_n(2)$ 有关，不难想到归纳证明 $v_i=\Big\{\dfrac{2^{i-1}}{n}\Big\}+2^ic$，明显存在 $c$ 使上式对 $n=1$ 成立。
  
  下归纳：若 $k=n-1$ 时满足上式，则 $k=n$ 时：$v_n=2(v_{n-1}-\dfrac{1}{2}t_{n-1})=2\Big\{\dfrac{2^{n-2}}{n}\Big\}+2^nc-2\Big\{\dfrac{\Big\lfloor\dfrac{2^{i-1}}{n}\Big\rfloor}{2}\Big\}$。

  若 $\Big\lfloor\dfrac{2^{i-1}}{n}\Big\rfloor$ 为奇数，$\Big\lfloor\dfrac{2^{i-1}}{n}\Big\rfloor=\Big\lfloor2\Big\lfloor\dfrac{2^{i-2}}{n}\Big\rfloor+2\Big\{\dfrac{2^{i-2}}{n}\Big\}\Big\rfloor\iff\Big\lfloor2\Big\{\dfrac{2^{i-2}}{n}\Big\}\Big\rfloor=1$，$2\Big\{\dfrac{2^{i-2}}{n}\Big\}=1+\Big\{\dfrac{2^{i-1}}{n}\Big\}$，得证！

  若 $\Big\lfloor\dfrac{2^{i-1}}{n}\Big\rfloor$ 为偶数，同理，$\Big\lfloor2\Big\{\dfrac{2^{i-2}}{n}\Big\}\Big\rfloor=0$，得证！

  易知 $-1<2^nc<1$，$c=0$。

  故 $\displaystyle\sum_{i=1}^{\delta_{n}(2)}2^{\delta_{n}(2)-i}(-1)^{a_i}=\dfrac{2^{\delta_n(2)}-1}{n}*(n-2)$，我们知道 $\delta_n(2)|\varphi(n)$，用 Pollard-Rho 求出 $\varphi(n)$，并枚举其素因数得到 $\delta_n(2)$ 即可。
  ```cpp
  #include<bits/stdc++.h>
using namespace std;
#define int unsigned long long
#define int1 __uint128_t
const int mod=1e9+7;
int t;
int n;
int gcd(int a,int b);
int qpow(int x,int p,int mod2);//x*p%mod2
bool Miller_Rabin(int p);
int Pollard_Rho(int x);
vector<int> factor;//存储x所有素因子
std::map<int,int> m;//标记是否存储过
void fac(int x);//求出x所有素因子

signed main(){
	srand((unsigned)time(NULL));
    cin>>n;
    fac(n);
    int l=n;
    for(int i=0;i<=factor.size()-1;i++) l=l/factor[i]*(factor[i]-1);//求出φ(n)
    factor.clear();
    m.clear();
    fac(l);
    for(int i=0;i<=factor.size()-1;i++) while(l%factor[i]==0&&qpow(2,l/factor[i],n)==1) l/=factor[i];//求阶
    cout<<(qpow(2,l,mod)-1)%mod*((n-2)%mod)%mod*qpow(n%mod,mod-2,mod)%mod<<endl;
}
  ```
