不知道题解通道还开不开，但就推柿子而言我觉得这题是非常好玩的。

交不上题解就当笔记了。

---

打个表扔到 OEIS 上发现和 $n^2$ 有点关系，于是做个差，发现答案就是 $n^2$ 加上 $n$ 最大的完全平方数因子的根号。

分解质因数上个 pollard rho 就草过去了。

时间复杂度 $O(Tn^{\frac{1}{4}})$ 做完了。

因为 pr 板子是紫，所以建议评紫。

此之谓：

> OIer / ACMer 的题解则大多会提示我们从哪里入手，却不加严谨的证明。

```cpp
#include<bits/stdc++.h>
#define int __int128
#define mod 1000000007
using namespace std;
#define flc_INF LLONG_MAX
int Abs(int x){
    return(x<0?-x:x);
}
int read(){
    int sum=0,fish=1;
    char c=getchar_unlocked();
    while((c<'0'||c>'9')&&c!='-')c=getchar_unlocked();
    if(c=='-')fish=-1,c=getchar_unlocked();
    while(c>='0'&&c<='9')sum=sum*10+(c-'0'),c=getchar_unlocked();
    return sum*fish;
}
void print(int x){
    if(x<0)putchar('-'),x=-x;
    if(x<10)putchar(x+'0');
    else print(x/10),putchar(x%10+'0');
}
int qpow(int a,int b,int p=flc_INF){
	int ans=1;
	if(b==0)return 1;
	while(b){
		if(b&1)ans*=a,ans%=p;
		a*=a,b>>=1,a%=p;
	}
	return ans;
}
const int a[12]={2,3,5,7,11,13,17,19,23,29,31,37};
bool check(int id,int p){
    int x=a[id];
    int y=p-1;
    int ans=qpow(x,y,p);
    if(ans!=1)return 0;
    while(!(y&1)){
        y>>=1;
        ans=qpow(x,y,p);
        if(ans!=1)
            return ans==p-1;
    }
    return 1;
}
bool Miller(int x){
    if(x<=a[11]){
        bool ans=0;
        for(int i=0;i<12;i++)
            ans|=(a[i]==x);
        return ans;
    }
    bool ans=1;
    for(int i=0;i<12;i++)
        ans&=check(i,x);
    return ans;
}
int get_rand(int x,int c,int p){
    return (x*x%p+c)%p;
}
void nxt(int &x,int &y,int c,int n){
    x=get_rand(x,c,n);
    y=get_rand(get_rand(y,c,n),c,n);
}
int Rho(int n){
    if(n==4)return 2;
    int c=rand()%(n-3)+3;
    int x=rand()%n;
    int y=x,ret=1;
    nxt(x,y,c,n);
    for(long long i=1;x!=y;i*=2,i=min(i,128ll)){
        int sum=1;
        for(int j=1;j<=i;j++){
            if(sum*Abs(x-y)%n==0)break;
            sum=sum*Abs(x-y)%n;
            nxt(x,y,c,n);
        }
        ret=__gcd(n,sum);
        if(ret!=1)return ret;
    }
    return n;
}
int Po(int n){
    if(Miller(n))return n;
    int flc=n;
    while(flc==n)flc=Rho(n);
    return max(Po(n/flc),Po(flc));
}
void solve(){
    int n=read();
    int ans=n*n%mod;
    int qwq=1;
    while(n!=1){
        int P=Po(n);
        int sum=0;
        while(n%P==0)n/=P,sum++;
        sum/=2;
        qwq=qwq*qpow(P,sum,mod)%mod;
    }
    print((ans+qwq)%mod),puts("");
}
signed main(){
    srand(time(0));
    int t=read();
    while(t--)solve();
    return 0;
}
// 缇亚忒呼喊著她的名字，但没有回应的声音。

// 菈琪旭只是看似有一点高兴地微笑著。
// 这个笑容，缇亚忒已经看过不知道多少次了。
// 这名少女要让嚎啕大哭的孩子们平复心情时，脸上总会浮现这样的表情。
```

为什么这是对的？

赛后学习了 @HHC883 的证明，拜谢拜谢。

推柿子：

$$$$
\sum_{x=1}^{n} \left(\left\lfloor \frac{x^2}{n} \right\rfloor + \left\lfloor \sqrt{nx} \right\rfloor\right)
$$$$

$$$$
\sum_{x=1}^{n} \left\lfloor \frac{x^2}{n} \right\rfloor + \sum_{x=1}^{n} \left\lfloor \sqrt{nx} \right\rfloor
$$$$

$$$$
\sum_{x=1}^{n} \left\lfloor \frac{x^2}{n} \right\rfloor + \sum_{i=1}^{n} \sum_{x=1}^{n} \left[\sqrt{nx} \ge i\right]
$$$$

$$$$
\sum_{x=1}^{n} \left\lfloor \frac{x^2}{n} \right\rfloor + \sum_{i=1}^{n} \sum_{x=1}^{n} \left[nx \ge i^2\right]
$$$$

$$$$
\sum_{x=1}^{n} \left\lfloor \frac{x^2}{n} \right\rfloor + \sum_{i=1}^{n} \sum_{x=1}^{n} \left[x \ge \left\lceil\frac{i^2}{n}\right\rceil\right]
$$$$

$$$$
\sum_{x=1}^{n} \left\lfloor \frac{x^2}{n} \right\rfloor + \sum_{x=1}^{n} \left(n-\left\lceil\frac{x^2}{n}\right\rceil+1\right)
$$$$

$$$$
n(n+1)-
\sum_{x=1}^{n}\left(\left\lceil \frac{x^2}{n} \right\rceil -\left\lfloor\frac{x^2}{n} \right\rfloor\right)
$$$$

$$$$
n^2+n-
\sum_{x=1}^{n}\left[n \nmid x^2\right]
$$$$

$$$$
n^2+
\sum_{x=1}^{n}\left[n \mid x^2\right]
$$$$

然后你会发现 $n$ 的所有质因子在合法的 $x$ 中必然都存在，且个数不小于一半。

也就是说，若：

$$n=\prod_{p\mid n}p_i^{a_i}$$

那么定义:

$$d=\prod_{p\mid n}p_i^{\left\lceil\frac{a_i}2\right\rceil}$$

显然的有 $d\mid x$，于是容易发现后面跟着的那一坨其实等价于 $\frac n d$。

而这恰好也就是 $n$ 最大的完全平方数因子的根号。

于是就证明完了。

此之谓：

> 数竞党的防御性证明会用严谨的逻辑说明结论的正确性，而对“解题思路是如何想到的”一类的问题没有任何启发。
