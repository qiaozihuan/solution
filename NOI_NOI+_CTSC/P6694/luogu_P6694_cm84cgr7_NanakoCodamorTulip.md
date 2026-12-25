设 $g(i)$ 表示 $i$ 个点的圆的图有多少种：\
一条边会把图分成两半，设 $1$ 与 $k$ 连边，且 $k$ 是与 $1$ 连边中编号最小的那个，则有：
$$g(i)=g(i-1)+\sum_{k=2}^n\frac {g(k)} 2g(n-k+1)$$
除以 $2$ 是因为刚好在 $[1,k]$ 中连 $1$ 与 $k$ 的占一半。\
化简得：
$$g(n) = 2g(n-1) + \sum_{k=2}^{n-1} g(k) g(n-k+1)$$
注意到后面那个东西和卷积很像，凑一下：\
令 $f(n)=g(n+1)$：
$$f(n)=\frac 2 3 f(n-1)+\frac 1 3\sum_{k=0}^{n} f(k) f(n-k)$$
设 $F(x)$ 为 $f$ 序列的生成函数：
$$\sum_{n=1}^{\infty} f_n x^n = \frac{2}{3} \sum_{n=1}^{\infty} f_{n-1} x^n + \frac{1}{3} \sum_{n=1}^{\infty} \left( \sum_{i=0}^n f_i f_{n-i} \right) x^n$$
$$\sum_{n=1}^{\infty} f_n x^n = F(x) - f_0$$
$$\frac{2}{3} \sum_{n=1}^{\infty} f_{n-1} x^n = \frac{2}{3} x \sum_{n=1}^{\infty} f_{n-1} x^{n-1}=\frac{2}{3} x \sum_{n=0}^{\infty} f_{n} x^{n}=\frac 2 3xF(x)$$
$$\frac{1}{3} \sum_{n=1}^{\infty} \left( \sum_{i=0}^n f_i f_{n-i} \right) x^n = \frac{1}{3} \left( F(x)^2 - f_0^2 \right)$$
$$f_0=1$$
$$F(x) = \frac{2}{3} F(x)x + \frac{1}{3} F^2(x) + \frac{2}{3}$$
解完带入多项式即可 $O(n\log n )$ 求。\
考虑每条边对答案的贡献，答案如下：
$$\frac{\sum\limits_{t=1}^{m-1}f_tf_{n-t}\sum\limits_{i=0}^{n-1}a_ia_{(i+t)\bmod n}}{8f_{n-1}}$$
怎么求出来的看其他题解，这不难，主要讲解如何卷积。\
将 $a$ 复制一份拼在末尾，分子后面可以化简为：
$$s(t)=\sum\limits_{i=0}^{n-1}a_ia_{i+t}$$
令 $b$ 为复制前的 $a$ 的反转。
$$\sum\limits_{i=0}^{n-1}b_{n-i-1}a_{i+t}$$
令 $k=n-i-1$ 则 $i+t=n-k+t-1$：
$$\sum_{k=0}^{n-1}b_ka_{(n+t-1)-k}$$
那么这两个多项式卷积的结果第 $n+t-1$ 次方就是原来的式子 $s(t)$ 的结果，NTT 即可。
```cpp
#include<bits/stdc++.h>
using namespace std;
using poly=vector<int>;
const int N=2e5+50;
const int P=998244353,G=3;
int qpow(int x,int y){
    int res=1;
    while(y){
    	if(y&1)res=1ll*res*x%P;
    	x=1ll*x*x%P,y/=2;
	}
    return res;
}
poly sqr(poly a){
	int n=a.size();
    if(n==0)return{};
    int sz=1,pw=0;
    while(sz<2*n-1)sz*=2,pw++;
    a.resize(sz);
    vector<int>rev(sz);
    for(int i=0;i<sz;i++){
        rev[i]=(rev[i/2]>>1)|((i&1)<<(pw-1));
    }
    vector<int>w(sz);
    for(int mid=1;mid<sz;mid*=2){
        int wn=qpow(G,(P-1)/(mid*2));
        w[mid]=1;
        for(int k=1;k<mid;k++){
            w[mid+k]=1ll*w[mid+k-1]*wn%P;
        }
    }
    auto ntt=[&](poly&f){
        for(int i=0;i<sz;i++){
            if(i<rev[i])swap(f[i],f[rev[i]]);
		}
        for(int mid=1;mid<sz;mid*=2){
            for(int j=0;j<sz;j+=mid*2){
                for(int k=0;k<mid;k++){
                    int x=f[j+k];
                    int y=1ll*w[mid+k]*f[j+k+mid]%P;
                    f[j+k]=(x+y>=P?x+y-P:x+y);
                    f[j+k+mid]=(x<y?x-y+P:x-y);
                }
            }
        }
    };
    ntt(a);
    for(int i=0;i<sz;i++){
		a[i]=1ll*a[i]*a[i]%P;
	}
    ntt(a);
    reverse(a.begin()+1,a.begin()+sz);
    int idiv=qpow(sz,P-2);
    for(int i=0;i<sz;i++){
		a[i]=1ll*a[i]*idiv%P;
	}
    a.resize(2*n-1);
    return a;
}
poly mul(poly a,poly b){
    int n=a.size(),m=b.size();
    if(n==0||m==0)return{};
    int sz=1,pw=0;
    while(sz<n+m-1)sz*=2,pw++;
    a.resize(sz),b.resize(sz);
    vector<int>rev(sz);
    for(int i=0;i<sz;i++){
        rev[i]=(rev[i/2]>>1)|((i&1)<<(pw-1));
    }
    vector<int>w(sz);
    for(int mid=1;mid<sz;mid*=2){
        int wn=qpow(G,(P-1)/(mid*2));
        w[mid]=1;
        for(int k=1;k<mid;k++){
            w[mid+k]=1ll*w[mid+k-1]*wn%P;
        }
    }
    auto ntt=[&](poly&f){
        for(int i=0;i<sz;i++){
            if(i<rev[i])swap(f[i],f[rev[i]]);
		}
        for(int mid=1;mid<sz;mid*=2){
            for(int j=0;j<sz;j+=mid*2){
                for(int k=0;k<mid;k++){
                    int x=f[j+k];
                    int y=1ll*w[mid+k]*f[j+k+mid]%P;
                    f[j+k]=(x+y>=P?x+y-P:x+y);
                    f[j+k+mid]=(x<y?x-y+P:x-y);
                }
            }
        }
    };
    ntt(a),ntt(b);
    for(int i=0;i<sz;i++){
		a[i]=1ll*a[i]*b[i]%P;
	}
    ntt(a);
    reverse(a.begin()+1,a.begin()+sz);
    int idiv=qpow(sz,P-2);
    for(int i=0;i<sz;i++){
		a[i]=1ll*a[i]*idiv%P;
	}
    a.resize(n+m-1);
    return a;
}
poly mul(poly a,int b){
	for(int i=0;i<(int)a.size();i++){
		a[i]=1ll*a[i]*b%P;
	}
	return a;
}
poly add(poly a,poly b){
	if(a.size()<b.size())swap(a,b);
	for(int i=0;i<(int)b.size();i++){
		a[i]=(a[i]+b[i]>=P?a[i]+b[i]-P:a[i]+b[i]);
	}
	return a;
}
poly sub(poly a,poly b){
	a.resize(max(a.size(),b.size()));
	for(int i=0;i<(int)b.size();i++){
		a[i]=(a[i]<b[i]?a[i]-b[i]+P:a[i]-b[i]);
	}
	return a;
}
poly inv(poly a){
	poly b(1);
	b[0]=qpow(a[0],P-2);
	for(int i=2;i<2*(int)a.size();i*=2){
		poly A(a.begin(),a.begin()+min(i,(int)a.size()));
		poly B2=sqr(b);
		B2.resize(i);
		poly tmp=mul(A,B2);
		tmp.resize(i);
		b=sub(mul(b,2),tmp);
		b.resize(i);
	}
	b.resize(a.size());
	return b;
}
poly diff(poly a){
	if(a.size()==1)return{0};
	for(int i=0;i<(int)a.size()-1;i++){
		a[i]=1ll*a[i+1]*(i+1)%P;
	}
	a.pop_back();
	return a;
}
poly integ(poly a){
	poly b(a.size()+1);
	for(int i=0;i<(int)a.size();i++){
		b[i+1]=1ll*a[i]*qpow(i+1,P-2)%P;
	}
	return b;
}
poly ln(poly a){
    poly ans=integ(mul(diff(a),inv(a)));
    ans.resize(a.size());
	return ans;
}
poly exp(poly a){
	poly b(1);
	b[0]=1;
	for(int i=2;i<2*(int)a.size();i*=2){
		poly d(a.begin(),a.begin()+min(i,(int)a.size()));
		b.resize(i);
		poly c=sub(d,ln(b));
		c[0]++;
		b=mul(b,c);
		b.resize(i);
	}
	b.resize(a.size());
	return b;
}
poly sqrt(poly a){
	poly b(1);
	b[0]=1;
	int inv2=qpow(2,P-2);
	for(int i=2;i<2*(int)a.size();i*=2){
		poly c(a.begin(),a.begin()+min(i,(int)a.size()));
		b.resize(i);
		poly sqrb=sqr(b);
		sqrb.resize(i);
		b=mul(add(c,sqrb),inv(b));
		b.resize(i);
		for(int j=0;j<i;j++){
			b[j]=1ll*b[j]*inv2%P;
		}
	}
	b.resize(a.size());
	return b;
}
int n,a[N];
poly g;
void solveg(){
	g.resize(n+1);
	g[0]=1,g[1]=P-12,g[2]=4;
	g=sqrt(g);
	for(int i=0;i<=n;i++){
		g[i]=(-g[i]+P)%P;
	}
	g[0]=(g[0]+3)%P;
	g[1]=(g[1]-2+P)%P;
	int inv2=qpow(2,P-2);
	for(int i=0;i<=n;i++){
		g[i]=1ll*g[i]*inv2%P;
	}
}
int ans=0;
void solveans(){
	poly c(2*n),d(n);
	for(int i=0;i<n;i++){
		c[i]=c[n+i]=a[i];
		d[i]=a[n-1-i];
	}
	d=mul(c,d);
	for(int t=1;t<=n-1;t++){
		ans=(ans+1ll*g[t]*g[n-t]%P*d[n-1+t]%P)%P;
	}
	ans=1ll*ans*qpow(8ll*g[n-1]%P,P-2)%P;
}
int main(){
	scanf("%d",&n);
	for(int i=0;i<n;i++){
		scanf("%d",&a[i]);
	}
	solveg();
	solveans();
	printf("%d",ans);
}
```
