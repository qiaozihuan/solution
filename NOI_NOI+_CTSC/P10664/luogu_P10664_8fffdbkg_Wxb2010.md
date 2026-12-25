# 前言

一个比较暴力的推导，不需要对矩阵进行奇奇怪怪的操作，只要一个矩阵快速幂即可。

# 分析

$k\mid p-1$ 启示单位根。

$\begin{aligned}\sum_{i=0}^{\lfloor\frac{n}{k}\rfloor}\binom{n}{ik}\times F_{ik}&=\sum_{i=0}^n[k\mid i]\binom{n}{i}F_i\\&=\sum_{i=0}^n\frac{1}{k}\sum_{j=0}^{k-1}w^{ij}_k\binom{n}{i}F_i\\&=\frac{1}{k}\sum_{j=0}^{k-1}\sum_{i=0}^nw^{ij}_k\binom{n}{i}F_i\end{aligned}$

其中 $w_k\equiv g^{\frac{p-1}{k}}\pmod{p}$ 是 $k$ 次单位根，下面写作 $w$，原根的求解可以前往模板题，这里使用的是 $O(p^{0.25}\log^2{p})$ 的求法。

此时，我们期望把 $F_i$ 化出一个 $c^i$ 出来，不妨把它展开。

特征方程 $x^2-x-1=0$ 解出两根后，由待定系数法：$F_i=\frac{1}{\sqrt{5}}(\frac{1+\sqrt{5}}{2})^{i+1}-\frac{1}{\sqrt{5}}(\frac{1-\sqrt{5}}{2})^{i+1}$。

$\begin{aligned}&\frac{1}{k}\sum_{j=0}^{k-1}\sum_{i=0}^nw^{ij}\binom{n}{i}(\frac{1}{\sqrt{5}}(\frac{1+\sqrt{5}}{2})^{i+1}-\frac{1}{\sqrt{5}}(\frac{1-\sqrt{5}}{2})^{i+1})\\=&\frac{1}{k}\sum_{j=0}^{k-1}(\sum_{i=0}^nw^{ij}\binom{n}{i}\frac{1+\sqrt{5}}{2\sqrt{5}}(\frac{1+\sqrt{5}}{2})^i+\sum_{i=0}^nw^{ij}\binom{n}{i}\frac{\sqrt{5}-1}{2\sqrt{5}}(\frac{1-\sqrt{5}}{2})^i)\\=&\frac{1}{k}\sum_{j=0}^{k-1}(\frac{1+\sqrt{5}}{2\sqrt{5}}\sum_{i=0}^n\binom{n}{i}(\frac{1+\sqrt{5}}{2}w^j)^i+\frac{\sqrt{5}-1}{2\sqrt{5}}\sum_{i=0}^n\binom{n}{i}(\frac{1-\sqrt{5}}{2}w^j)^i)\\=&\frac{1}{k}\sum_{j=0}^{k-1}(\frac{1+\sqrt{5}}{2\sqrt{5}}(1+\frac{1+\sqrt{5}}{2}w^j)^n+\frac{\sqrt{5}-1}{2\sqrt{5}}(1+\frac{1-\sqrt{5}}{2}w^j)^n)\end{aligned}$

若有二次剩余，可以直接做，但没有保证，记 $a=1+\frac{1+\sqrt{5}}{2}w^j,b=1+\frac{1-\sqrt{5}}{2}w^j$。

则所求为 $\frac{1}{k}\sum_{j=0}^{k-1}(\frac{1+\sqrt{5}}{2\sqrt{5}}a^n+\frac{\sqrt{5}-1}{2\sqrt{5}}b^n)$，猜想有类似斐波那契的递推公式，记作 $G_n$。

猜测特征方程为 $(x-a)(x-b)=0$ 即 $x^2-(w^j+2)x+1+w^j-w^{2j}=0$。

递推公式为：$G_{n+2}=(w^j+2)G_{n+1}+(w^{2j}-w^j-1)G_n(n\ge 0)$。

边界条件代入求得 $G_0=1,G_1=w^j+1$。验证后满足题意。

那么枚举 $j$ 后矩阵快速幂可以 $O(\log{n})$ 求出结果，总时间复杂度 $O(Tk\log{n}+Tp^{0.25}\log^2{p})$。

# 实现

:::info[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ull unsigned long long
#define lll __uint128_t

int Tcnt,k,pp,wn,ans;
long long n,t;

struct FastMod{//快速模
	ull b,m;
	void init(ull b){this->b=b,m=(ull)((((lll)1)<<64)/b);}
	inline ull operator()(ull a){
		ull q=(ull)((lll(m)*a)>>64),r=a-q*b;
		return r>=b?r-b:r;
	}
}M;

struct matrix{
    int a00,a01,a10,a11;
    inline void mult(matrix C){//小矩阵展开比较快
        int b00=a00,b01=a01,b10=a10,b11=a11;
        a00=M(1ull*b00*C.a00+1ull*b01*C.a10);
        a01=M(1ull*b00*C.a01+1ull*b01*C.a11);
        a10=M(1ull*b10*C.a00+1ull*b11*C.a10);
        a11=M(1ull*b10*C.a01+1ull*b11*C.a11);
    }
}S,F;

inline int qpow(int a,int b){
    int ret=1;
    for(;b;b>>=1,a=M(1ull*a*a)){
        if(b&1) ret=M(1ull*a*ret);
    }
    return ret;
}

void calcw(){
	vector<int>pr;int tmp=pp-1;
	for(int i=2;i*i<=tmp;i++){
		if(tmp%i) continue;
		pr.emplace_back(i);
		while(tmp%i==0) tmp/=i;
	}
	if(tmp!=1) pr.emplace_back(tmp);
	for(tmp=0,wn=2;;wn++,tmp=0){
		for(auto &v:pr) tmp|=qpow(wn,(pp-1)/v)==1;
		if(tmp==0) break;
	}
    wn=qpow(wn,(pp-1)/k);
}

int main(){
    for(cin>>Tcnt,ans=0;Tcnt;Tcnt--,ans=0){//wn=2
        cin>>n>>k>>pp,M.init(pp),calcw();
        for(int i=0,x=1;i<k;i++,x=M(1ull*x*wn)){
            F={0,(int)M(1ull*x*x+pp+pp-x-1),1,x+2};
            for(S={1,x+1,0,0},t=n;t;t>>=1,F.mult(F)){
                if(t&1) S.mult(F);
            }
            ans+=S.a00,(ans>=pp)&&(ans-=pp);
        }
        ans=M(1ull*ans*qpow(k,pp-2)),cout<<ans<<endl;
    }
	return 0;
}
```
:::
