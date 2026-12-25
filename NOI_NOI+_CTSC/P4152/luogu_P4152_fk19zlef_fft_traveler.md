首先记 $v_{p}=\binom{p}{c_0-1}$。这里的 $c_0$ 表示选择的点的个数。

考虑怎么计数，注意到最后的点都是在一条直线上，所以我们可以枚举第一个点的位置以及斜率。

如何枚举斜率呢？

我们可以考虑枚举两个点，两个点之间一定可以组成一个斜率，但注意到斜率只关心差量，我们改为枚举差量。

但是注意到 $(\Delta x,\Delta y)=(1,1)$ 和 $(\Delta x,\Delta y)=(2,2)$ 两个差量对应的是同一个斜率，为了不算重，我们可以规定只有 $\gcd(\Delta x,\Delta y)=1$ 的时候才将其统计进入答案。

则最终答案为：
$$
\sum_{x_1=1}^{m_1}\sum_{x_2=1}^{m_2}\cdots \sum_{x_n=1}^{m_n} \sum_{d_1=1}^{m_1}\sum_{d_2=1}^{m_2}\cdots \sum_{d_n=1}^{m_n} [\gcd(d_1,d_2,\cdots,d_n)=1] v_{\min\{\left\lfloor (m_1-x_1)/d_1\right\rfloor,\left\lfloor (m_2-x_2)/d_2\right\rfloor,\cdots,\left\lfloor (m_n-x_n)/d_n\right\rfloor\}}
$$
为什么敢写这个柿子呢？$m_i$ 非常的大，而且还要枚举这么多？其实是因为有 $\gcd$ 可以用莫比乌斯反演，控制时间复杂度为一个 $m_i$。

首先后面的那个东西非常的复杂，我们可以考虑枚举那个 $\min$ 的值，然后用钦定形式+容斥的方式进行化简。

我们定义：
$$
F(p)=\sum_{x_1=1}^{m_1}\sum_{x_2=1}^{m_2}\cdots \sum_{x_n=1}^{m_n} \sum_{d_1=1}^{m_1}\sum_{d_2=1}^{m_2}\cdots \sum_{d_n=1}^{m_n} [\gcd(d_1,d_2,\cdots,d_n)=1]\prod_{i=1}^n[\left\lfloor (m_i-x_i)/d_i\right\rfloor\geq p] \\
G(p)=\sum_{x_1=1}^{m_1}\sum_{x_2=1}^{m_2}\cdots \sum_{x_n=1}^{m_n} \sum_{d_1=1}^{m_1}\sum_{d_2=1}^{m_2}\cdots \sum_{d_n=1}^{m_n} [\gcd(d_1,d_2,\cdots,d_n)=1][\min_{i=1}^n\{\left\lfloor (m_i-x_i)/d_i\right\rfloor\}=p]
$$
（注意，我一开始把 $F(p)$ 还乘上了一个 $v_p$ 但是这样是错误的）

接下来，根据二项式反演之类的套路，**我们需要找到 $F(p)$ 是由什么样的 $G(p)$ 构成的**，这是我们反演的基础。

我们记 $M=\min\{m_1,m_2,\cdots,m_n\}$

容易发现 $F(p)=\sum_{i=p}^M G(i)$，所以我们要算 $G(p)$ 就可以用 $F(p)-F(p+1)$ 计算。

首先，我们要去对 $F(p)$ 化简，不然刚刚所做的就没有意义。因为 $\left\lfloor (m_i-x_i)/d_i\right\rfloor\geq p$ 所以我们可以把 $d_i$ 的范围给搞到。$d_i\leq \left\lfloor \frac{m_i-x_i}{p}\right\rfloor$
$$
F(p)=\sum_{x_1=1}^{m_1}\sum_{x_2=1}^{m_2}\cdots \sum_{x_n=1}^{m_n} \sum_{d_1=1}^{\left\lfloor \frac{m_1-x_1}{p}\right\rfloor}\sum_{d_2=1}^{\left\lfloor \frac{m_2-x_2}{p}\right\rfloor}\cdots \sum_{d_n=1}^{\left\lfloor \frac{m_n-x_n}{p}\right\rfloor} [\gcd_{i=1}^n(d_i)=1]
$$
你发现这个柿子太垃圾，交换 $x_i,d_i$ 的求和顺序。
$$
F(p)=\sum_{d_1=1}\sum_{d_2=1} \cdots\sum_{d_n=1}[\gcd_{i=1}^n(d_i)=1]\sum_{x_1=1}^{m_1-pd_1}\sum_{x_2=1}^{m_2-pd_2}\cdots\sum_{x_n=1}^{m_n-pd_n} 1
$$
这里说明以下这个交换求和顺序是怎么交换的。
$$
\sum_{i=1}^m\sum_{j=1}^{\left\lfloor \frac{m-i}{p}\right\rfloor}\rightarrow\sum_{i=1} \sum_{j=1}[i\leq m][i\leq m-pj]\rightarrow\sum_{j=1}\sum_{i=1}^{\min\{m,m-pj\}}\rightarrow\sum_{j=1}\sum_{i=1}^{m-pj}
$$
然后顺便我们把 $d_i$ 的约束添加上去，因为我们肯定有 $m_i-pd_i\geq x_i\geq 1$，为了化简后面的求和柿子，我们有 $d_i\leq \left\lfloor \frac{m_i-1}{p}\right\rfloor$。
$$
F(p)=\sum_{d_1=1}^{\left\lfloor \frac{m_1-1}{p}\right\rfloor}\sum_{d_2=1}^{\left\lfloor \frac{m_2-1}{p}\right\rfloor} \cdots\sum_{d_n=1}^{\left\lfloor \frac{m_n-1}{p}\right\rfloor}[\gcd_{i=1}^n(d_i)=1]\prod_{i=1}^n (m_i-pd_i)
$$
然后终于可以使用莫比乌斯反演了。
$$
[\gcd_{i=1}^n (d_i)=1]=\sum_{x|\gcd_{i=1}^n(d_i)}\mu(x)
$$
然后简单交换一下求和顺序：
$$
F(p)=\sum_{x=1}\sum_{d_1=1}^{\left\lfloor \frac{m_1-1}{p}\right\rfloor}\sum_{d_2=1}^{\left\lfloor \frac{m_2-1}{p}\right\rfloor} \cdots\sum_{d_n=1}^{\left\lfloor \frac{m_n-1}{p}\right\rfloor} \mu(x) \prod_{i=1}^n[x|d_i] \prod_{i=1}^n(m_i-pd_i)
$$
令 $d_i=t_i\times x$。令 $S=\min_i\{\left\lfloor \frac{m_i-1}{p}\right\rfloor\}$。
$$
F(p)=\sum_{x=1}^{S}\mu(x)\sum_{t_1=1}^{\left\lfloor \frac{m_1-1}{px}\right\rfloor}\sum_{t_2=1}^{\left\lfloor \frac{m_2-1}{px}\right\rfloor}\cdots \sum_{t_n=1}^{\left\lfloor \frac{m_n-1}{px}\right\rfloor}\prod_{i=1}^n (m_i-pxt_i)
$$
那这个柿子就非常赏心悦目了。我们利用一下分配律：
$$
F(p)=\sum_{x=1}^S \mu(x) \prod_{i=1}^n (\sum_{t_i=1}^{\left\lfloor \frac{m_i-1}{px}\right\rfloor} (m_i-pxt_i))
$$
我们定义函数 $H(m,p,x,L)=\sum_{i=1}^L (m-pxi)$ 这个一看就是等差数列求和。可以化简为 $H(m,p,x,L)=mL-\frac{px(1+L)L}{2}$

这个柿子已经相当简洁：
$$
F(p)=\sum_{x=1}^S \mu(x)\prod_{i=1}^n H(m_i,p,x,\left\lfloor \frac{m_i-1}{px}\right\rfloor)
$$
好了，我们现在可以先求出所有的 $F(p)$，时间复杂度是 $M\log M n$ 的。（$\log$ 是因为调和级数的原因）

然后带入求出所有的 $G(p)=F(p)-F(p+1)$，最终答案就是 $\sum_{i=1}^m G(i)v_i$ 然后做完了。
$$
\sum_{p=1}^n G(p)v_p=\sum_{p=1}^{\red{M-1}} (F(p)-F(p+1))\times v_p+F(M)\times v_M
$$
总时间复杂度为 $TM\log M n$ 的，其中 $M=\min_{i=1}^n\{m_i\}$。

交上去只有 30pts，全部 TL 了。。

然后你经过化简之后就可以化简成这样的柿子：
$$
Ans=\sum_{p=1}^M F(p)(v_p-v_{p-1})\\
=\sum_{p=1}^M F(p)(\binom{c_0-1}{p}-\binom{c_0-1}{p-1})\\
=\sum_{p=1}^M F(p) \binom{c_0-2}{p-1}
$$
因为这个直接做的复杂度过高，所以我们考虑数论分块。然后你意识到一个东西就是这个 $S$ 的上标非常不统一，怎么办呢？

你注意到 $S=\left\lfloor \frac{M-1}{p}\right\rfloor$ 因为确实是这样的，那么就非常统一了。将 $F(p)$ 带入柿子中：
$$
Ans=\sum_{p=1}^M\binom{c_0-2}{p-1}( \sum_{x=1}^{\left\lfloor \frac{M-1}{p}\right\rfloor} \mu(x)\prod_{i=1}^n(m_i\left\lfloor \frac{m_i-1}{px}\right\rfloor-\frac{px\left\lfloor \frac{m_i-1}{px}\right\rfloor(\left\lfloor \frac{m_i-1}{px}\right\rfloor+1)}{2}))
$$
然后我们回想一下数论分块怎么搞。

令 $q=px$ 然后枚举 $q,p$ 而不是 $x,p$。

为了方便，我们直接设
$$
H(i,q)=(m_i\left\lfloor \frac{m_i-1}{q}\right\rfloor-\frac{q\left\lfloor \frac{m_i-1}{q}\right\rfloor(\left\lfloor \frac{m_i-1}{q}\right\rfloor+1)}{2})
$$
对于前面，我们枚举 $q$ 就会变成：
$$
Ans=\sum_{q=1}^{\red{M-1}}\prod_{i=1}^n H(i,q)\sum_{p|q}\binom{c_0-2}{p-1}\mu(\frac{q}{p})
$$
后面太难看了，我们需要换一换，令 $W(q)=\sum_{p|q} \binom{c_0-2}{p-1} \mu(\frac{q}{p})$。

此时我们的柿子就变成了：
$$
Ans=\sum_{q=1}^{M-1} W(q) \prod_{i=1}^n H(i,q)
$$
然后就可以发现这个柿子的时间复杂度是 $O(TM\log M+TMN)$ 了就完全可以过。

交上去只有 50pts 大怒。

怎么优化常数？

预处理的时候，你发现 $W(q)$ 的实际取值非常的少，因为 $c\leq 20$ 所以你可以预处理这个函数：

```cpp
for(int q=1;q<=n;++q){
	for(int c=0;c<=20;++c){
		long long w=0;
		for(int p:v[q]){
			w+=C(p-1,c-2)*mu[q/p];
		}
		W[q][c]=w%mod;
	}
}
```

然后发现还是过不去，仍然 50pts。

这个取模怎么这么多？优化取模，一定尽可能的少取模：

```cpp
inline int H(int mi,int q){
    int L=(mi-1)/q;
    long long val=1ll*mi*L-1ll*q*L*(L+1)/2;
    val%=mod;
    val+=(val<0?mod:0);
    return val;
}

long long res=0;

for(int q=1;q<=_m;++q)res+=w*h;
```

这也太垃圾了，我们**循环展开**。你发现这个 $n$ 非常小，所以：

```cpp
long long h=1;
switch(n){
    case 11: h=h*(H(m[11],q));
    case 10: h=h*(H(m[10],q));
    case 9: h=h*(H(m[9],q))%mod;
    case 8: h=h*(H(m[8],q));
    ...
    case 1: h=h*(H(m[1],q));
    default: break;
}
h%=mod;
```

有 80pts 了，还是非常卡常。。。你注意到如果 $n$ 比较小我们需要走完整个 `switch` 语句才可以。

数据分治！

```cpp
if(n==2){[[likely]]
	for(int q=1;q<=_m;++q){
		res=res+1ll*W[q][c0]*H(m[1],q)*H(m[2],q);
	}
}else if(n==1){
	for(int q=1;q<=_m;++q){
		res=res+W[q][c0]*H(m[1],q);
	}
}else{
	...
}
```

然后 90pts TL on #4 1.09s。

~~无力回天。。。~~

优化预处理，对预处理进行循环展开：

```cpp
for(int q=1;q<=n;++q){
    long long sum[19]={0};
    for(int p:v[q]){
        int ff=mu[q/p];
        int idx=(p-1)% mod;
        sum[0]+=1ll*_C[idx][0]*ff;  // c=2
        sum[1]+=1ll*_C[idx][1]*ff;  // c=3
        sum[2]+=1ll*_C[idx][2]*ff;  // c=4
        ...
        sum[18]+=1ll*_C[idx][18]*ff; // c=20
    }
    for(int c=2;c<=20;++c){
        W[q][c]=sum[c-2]%mod;
    }
}
```

然后就过了。。。

坑点：这道题 $\bmod=10007$ 所以需要尤其注意组合数的预处理方式不然。。。。

### Final code:

```cpp
#include<bits/stdc++.h>
using namespace std;
//#define int long long
const int N=1e5+12; 
const int mod=10007;
const int inv2=5004;
const int B=mod;

int pr[N];int prtot=0;bool vis[N];
int mu[N];

int _C[B+5][22];
int W[N][22];
vector<int> v[N];

int Furina(int n,int m){
	return _C[n][m];
}

int C(int n,int m){
	if(n<m||n<0||m<0){
		return 0;
	}
	return Furina(n%B,m%B);
}
void init(int n){
	mu[1]=1;
	for(int i=2;i<=n;++i){
		if(!vis[i]){
			pr[++prtot]=i;
			mu[i]=mod-1;
		}
		for(int j=1;j<=prtot&&pr[j]*i<=n;++j){
			int x=pr[j]*i;
			vis[x]=1;
			mu[x]=(mod-mu[i])%mod;
			if(i%pr[j]==0){
				mu[x]=0;
				break;
			}
		}
	}
	_C[0][0]=1;
	for(int i=1;i<=B;++i){
		_C[i][0]=1;
		for(int j=1;j<=20;++j){
			_C[i][j]=(_C[i-1][j]+_C[i-1][j-1])%mod;
		}
	}
	for(int i=1;i<=n;++i){
		for(int j=i;j<=n;j+=i){
			v[j].emplace_back(i);
		}
	}
	for(int q=1;q<=n;++q){
        long long sum[19]={0};
        for(int p:v[q]){
            int mu_val=mu[q/p];
            int idx=(p-1)% mod;
            sum[0]+=1ll*_C[idx][0]*mu_val;  // c=2
            sum[1]+=1ll*_C[idx][1]*mu_val;  // c=3
            sum[2]+=1ll*_C[idx][2]*mu_val;  // c=4
            sum[3]+=1ll*_C[idx][3]*mu_val;  // c=5
            sum[4]+=1ll*_C[idx][4]*mu_val;  // c=6
            sum[5]+=1ll*_C[idx][5]*mu_val;  // c=7
            sum[6]+=1ll*_C[idx][6]*mu_val;  // c=8
            sum[7]+=1ll*_C[idx][7]*mu_val;  // c=9
            sum[8]+=1ll*_C[idx][8]*mu_val;  // c=10
            sum[9]+=1ll*_C[idx][9]*mu_val;  // c=11
            sum[10]+=1ll*_C[idx][10]*mu_val; // c=12
            sum[11]+=1ll*_C[idx][11]*mu_val; // c=13
            sum[12]+=1ll*_C[idx][12]*mu_val; // c=14
            sum[13]+=1ll*_C[idx][13]*mu_val; // c=15
            sum[14]+=1ll*_C[idx][14]*mu_val; // c=16
            sum[15]+=1ll*_C[idx][15]*mu_val; // c=17
            sum[16]+=1ll*_C[idx][16]*mu_val; // c=18
            sum[17]+=1ll*_C[idx][17]*mu_val; // c=19
            sum[18]+=1ll*_C[idx][18]*mu_val; // c=20
        }
        for(int c=2;c<=20;++c){
        	W[q][c]=sum[c-2]%mod;
		}
	}
}

int n,c0;
int m[N];
int id[N];

inline int H(int mi,int q){
    int L=(mi-1)/q;
    long long val=1ll*mi*L-1ll*q*L*(L+1)/2;
    val%=mod;
    val+=(val<0?mod:0);
    return val;
}

void Solve(){
	cin>>n>>c0;
	for(int i=1;i<=n;++i){
		cin>>m[i];
	}
	int _m=m[1];
	for(int i=2;i<=n;++i){
		_m=min(_m,m[i]);
	}
	long long res=0;
	
	if(n==2){[[likely]]
		for(int q=1;q<=_m;++q){
			res=res+1ll*W[q][c0]*H(m[1],q)*H(m[2],q);
		}
	}else if(n==1){
		for(int q=1;q<=_m;++q){
			res=res+W[q][c0]*H(m[1],q);
		}
	}else{
		for(int q=1;q<=_m;++q){
			int w=W[q][c0];
	//		long long h=H(m[1],q)%mod;
			long long h=1;
			switch(n){
				case 11: h=h*(H(m[11],q));
				case 10: h=h*(H(m[10],q));
				case 9: h=h*(H(m[9],q))%mod;
				case 8: h=h*(H(m[8],q));
				case 7: h=h*(H(m[7],q));
				case 6: h=h*(H(m[6],q))%mod;
				case 5: h=h*(H(m[5],q));
				case 4: h=h*(H(m[4],q));
				case 3: h=h*(H(m[3],q))%mod;
				default: break;
			}
			h=h*(H(m[2],q));h=h*(H(m[1],q));
			h%=mod;
			res=res+w*h;
		}
	}
    
	cout<<res%mod<<"\n";
}

signed main(){
	init(1e5);
	int T;cin>>T;while(T--)Solve();
	return 0;
}
```
