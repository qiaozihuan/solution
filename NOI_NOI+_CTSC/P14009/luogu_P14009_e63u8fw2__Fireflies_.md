[题目传送门](https://www.luogu.com.cn/problem/P14009)

## 题意：

$$f(l,r)=\sum^{a_l}_{b_1=1}\sum^{a_{l+1}}_{b_2=1}\sum^{a_{l+2}}_{b_3=1}\dots\sum^{a_{r}}_{b_{r-l+1}=1} [\gcd(b_1,b_2,b_3,\dots,b_{r-l+1})=1]$$

求：

$$\sum_{l=1}^n \sum_{r=l}^n f(l,r)$$

## 推式子：

因为 $[\gcd(x_1,x_2,x_3,...,x_n)] =\sum_{i=1}^{\infty} \mu(i) \prod_{j=1}^n [i|x_j]$

所以：


$$f(l,r)= \sum_{i=1}^{V} \mu(i) \sum^{a_l}_{b_1=1}\sum^{a_{l+1}}_{b_2=1}\sum^{a_{l+2}}_{b_3=1}\dots\sum^{a_{r}}_{b_{r-l+1}=1} \prod_{j=1}^n [i|x_j]$$

由恒等式 $\sum_x \sum_y g(x) h(y) = (\sum_x g(x))(\sum_y h(y))$ 推广得到：

$$\sum_{b_1} \sum_{b_2} \sum _{b_3} \dots \sum_{b_m} \prod_{i=1}^m g_i(b_i)= \prod_{i=1}^m (\sum_{b_i} g_i(b_i))$$


这题的 $g_i(b_i)=[k| b_i]$ 故有：

$$f(l,r)= \sum_{i=1}^{V} \mu(i) \sum^{a_l}_{b_1=1}\sum^{a_{l+1}}_{b_2=1}\sum^{a_{l+2}}_{b_3=1}\dots\sum^{a_{r}}_{b_{r-l+1}=1} \prod_{j=1}^n [i|x_j] = \sum_{i=1}^{V} \mu(i) \left(\sum_{b_1=1}^{a_1} \left[k \mid b_1\right]\right) \cdot \left(\sum_{b_2=1}^{a_{l+1}} \left[k \mid b_2\right]\right) \cdots \left(\sum_{b_m=1}^{a_r} \left[k \mid b_m\right]\right)$$

求区间内有多少个元素能被整除换成下取整表示就是：
$$f(l,r)= \sum_{k=1}^{V} \mu(i) \lfloor\frac{a_l}{k}\rfloor \lfloor\frac{a_{l+1}}{k}\rfloor \lfloor\frac{a_{l+2}}{k}\rfloor \dots  \lfloor\frac{a_{r}}{k}\rfloor $$


求和后：

$$\sum_{l=1}^n \sum_{r=l}^n f(l,r) =\sum_{k=1}^{V} \mu(i)  \sum_{l=1}^n \sum_{r=l}^n  \lfloor\frac{a_l}{k}\rfloor \lfloor\frac{a_{l+1}}{k}\rfloor \lfloor\frac{a_{l+2}}{k}\rfloor \dots  \lfloor\frac{a_{r}}{k}\rfloor  $$


后面这一坨（$\sum_{l=1}^n \sum_{r=l}^n  \lfloor\frac{a_l}{k}\rfloor \lfloor\frac{a_{l+1}}{k}\rfloor \lfloor\frac{a_{l+2}}{k}\rfloor \dots  \lfloor\frac{a_{r}}{k}\rfloor  $）就是求一个序列所有子区间的积之和，直接线段树即可。

$\frac{a_i}{k}$ 最多只有 $\sqrt V$ 种取值，于是可以单点修改，$O(n \sqrt V \log n)$。

被卡常，考虑在需要大量单点修改时直接重构线段树，可以优化为 $O(n \sqrt {V \log n})$。

::::success[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int ll
#define ll long long
#define pb emplace_back
#define pr pair<int,int>
#define mp make_pair
#define endl "\n"

const int mod = 998244353;
const int MAXA=70000;

inline int read()
{
	int x=0,f=1;char ch=getchar();
	while (ch<'0'||ch>'9'){if (ch=='-') f=-1;ch=getchar();}
	while (ch>='0'&&ch<='9'){x=x*10+ch-48;ch=getchar();}
	return x*f;
}
void write(int x)
{
    if(x<0)putchar('-'),x=-x;
    if(x<10)putchar(x+'0');
    else write(x/10),putchar(x%10+'0');
}
bool f[70005];
vector<int>as;
int mu[70005];
void sfmu(int n){
	f[1]=true;
	mu[1]=1;
	for(int i=2;i<=n;i++){
		if(f[i]==false){
			as.push_back(i);
			mu[i]=-1;
		}
		int sz=as.size();
		for(int j=0;j<sz&&i*as[j]<=n;j++){
			f[i*as[j]]=true;
			if(i%as[j]==0){
				mu[i*as[j]]=0;
				break;
			}
			mu[i*as[j]]=-mu[i];
		}
	}
}

int n;
int a[70005];

#define le q<<1
#define ri q<<1|1

struct da{int qz,hz,mul,ans;};

int N;
da seg[400005];

void pushup(int q){
	seg[q].mul=seg[le].mul*seg[ri].mul%mod;
	seg[q].qz=(seg[le].qz+seg[le].mul*seg[ri].qz)%mod;
	seg[q].hz=(seg[ri].hz+seg[ri].mul*seg[le].hz)%mod;
	seg[q].ans=(seg[le].ans+seg[ri].ans+seg[le].hz*seg[ri].qz)%mod;
}

void build(int v){
	for(N=1;N<n;N<<=1);
	for(int i=1;i<=n;i++){
		int val=a[i]/v%mod;
		seg[N+i-1]={val,val,val,val};
	}
	for(int i=n+1;i<=N;i++){
		seg[N+i-1]={0,0,1,0};
	}
	for(int i=N-1;i>=1;i--){
		pushup(i);
	}
}

void update(int mb,int v){
	int p=N+mb-1;
	int val=v%mod;
	seg[p]={val,val,val,val};
	for(p>>=1;p;p>>=1){
		pushup(p);
	}
}

vector<int> buk[MAXA+5];
int V=0;
long long s=0;

pr b[70005], c[70005];
int bcnt = 0, ccnt = 0;

signed main(){
	n=read();
	for(int i=1;i<=n;i++){a[i]=read();V=max(V,a[i]);buk[a[i]].push_back(i);}
	sfmu(70000);
	build(V);
	for(int i=V;i>=1;i--){
		bcnt = 0;
		ccnt = 0;
		for(int pos:buk[i]){
			int x=a[pos];
			int g=x/i;
			b[bcnt++] = mp(pos,g);
			int nx=x/(g+1);
			c[ccnt++] = mp(nx,pos);
		}
		if(bcnt>5000) build(i);
		else{
			for(int j=0;j<bcnt;j++){
				update(b[j].first,b[j].second);
			}
		}
		for(int j=0;j<ccnt;j++) buk[c[j].first].push_back(c[j].second);
		s+=mu[i]*seg[1].ans;
		s=(s%mod+mod)%mod;
	}
	cout<<s;
	return 0;
}
```

::::
