扫描线板子，但是有很多细节，如果你能做出这类题，你的扫描线能力是毋庸置疑的。

考虑拆贡献，对于一个方案，如果 $l$ 到 $r$ 是极长颜色段，那么就是 $(\sum_{i=l}^r 1)^2=(r-l+1)+2\sum_{i=l}^r\sum_{j=i+1}^r1=2\sum_{i=l}^r\sum_{j=i}^r1-(r-l+1)$。

一个方案的 $r-l+1$ 之和显然为 $n$。

考虑 $\sum_{i=l}^r\sum_{j=i}^r1$ 其实就是有多少对 $x,y$，满足 $x$ 到 $y$ 都是同一颜色。

一个平方做法就是枚举 $x,y$，此时贡献就是 $\sum_{c=1}^V\prod_{i=x}^y \frac{[l_i\le c\le r_i]}{r_i-l_i+1}=\frac{\max(\min_{i=x}^y r_i-\max_{i=x}^y l_i+1,0)}{\prod r_i-l_i+1}$，容易计算。

我们考虑扫描线，时限和数据范围告诉我们不能线段树。

我们考虑珂朵莉块。

我们在枚举 $y$ 时，能产生贡献的 $x$ 显然是一个以 $y$ 为结尾的后缀。

这个随着 $x$ 减小，$\max_{i=x}^yl_i$ 单调不降，$\min_{i=x}^yr_i$ 单调不减。

我们考虑每次更新二者都肯定是更新后缀，这个后缀的 $\max_{i=x}^yl_i$ 都变成 $l_y$。

于是我们暴力修改，然后 $l_i$ 相同的合并到一起考虑，这样复杂度就是对的。

也就是我们要维护若干块，每一个块表示的是对于 $a\le x\le y$，有 $\max_{i=x}^yl_i$ 都相同，并且记录这个值和 $a,b$。

每次更新时，我们要减掉贡献，发现需要计算 $\sum_{x=a}^b\prod_{i=x}^y\frac{1}{r_i-l_i+1}$。

扫描线每次移动会导致整体乘，可以定义全局永久化标记来维护。

接下来加上当前 $y$ 的贡献。

我们减完贡献后要干掉贡献负数的贡献，并删掉这样的数，考虑从前暴力判断并干掉负数贡献，复杂度就是对的（具体细节不再赘述）。

最后再整体乘。

为了线性，提前预处理出所有 $r_i-l_i+1$ 的逆元，以及时刻维护全局永久标记的逆元。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int mod=998244353;
int ksm(int a,int b){
	int ans;
	ans=1;
	while(b){
		if(b&1){
			ans*=a;
			ans%=mod;
		}
		a*=a;
		a%=mod;
		b>>=1;
	}
	return ans;
}
int l[2000009],r[2000009];
int n;
struct st{
	int l,r,t;
	int w;
};
st q1[2000009];
int h1=1,t1;
st q2[2000009];
int h2=1,t2;
int ny[2000009];
signed main(){
	//freopen("a.in","r",stdin);
	//freopen("1.out","w",stdout);
	std::ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	int zz;
	zz=1;
	for(int i=1;i<=n;i++){
		cin>>l[i]>>r[i];
		zz*=r[i]-l[i]+1;
		zz%=mod;
	}
	zz=ksm(zz,mod-2);
	for(int i=n;i>=1;i--){
		ny[i]=r[i]-l[i]+1;
		if(i<n){
			ny[i]*=ny[i+1];
			ny[i]%=mod;
		}
	}
	ny[n+1]=1;
	int gg;
	gg=1;
	for(int i=1;i<=n;i++){
		ny[i]=ny[i+1]*gg%mod*zz%mod;
		gg*=r[i]-l[i]+1;
		gg%=mod;
	}
	int ans;
	ans=0;
	int sum;
	sum=0;
	int z,nz;
	z=1,nz=1;
	int g;
	g=1;
	for(int i=1;i<=n;i++){//c*w*z
		for(int j=t1;j>=h1;j--){
			if(q1[j].t<=l[i]){
				sum-=(l[i]-q1[j].t+mod)*q1[j].w%mod*z%mod;
				sum+=mod;
				sum%=mod;
				q1[j].t=l[i];
				if(j!=t1){
					q1[j].r=q1[j+1].r;
					q1[j].w+=q1[j+1].w;
					q1[j].w%=mod;
					t1--;
				}
			}else{
				break;
			}
		}
		for(int j=t2;j>=h2;j--){
			if(q2[j].t>=r[i]){
				sum-=(q2[j].t-r[i]+mod)*q2[j].w%mod*z%mod;
				sum+=mod;
				sum%=mod;
				q2[j].t=r[i];
				if(j!=t2){
					q2[j].r=q2[j+1].r;
					q2[j].w+=q2[j+1].w;
					q2[j].w%=mod;
					t2--;
				}
			}else{
				break;
			}
		}
		q1[++t1]={i,i,l[i],nz};
		q2[++t2]={i,i,r[i],nz};
		sum+=r[i]-l[i]+1;
		sum%=mod;
		while(q1[h1].t>q2[h2].t){
			sum-=(q2[h2].t-q1[h1].t+1+mod)%mod*g%mod;
			sum+=mod;
			sum%=mod;
			q1[h1].w-=g*nz%mod;
			q1[h1].w+=mod;
			q1[h1].w%=mod;
			q2[h2].w-=g*nz%mod;
			q2[h2].w+=mod;
			q2[h2].w%=mod;
			g*=r[q1[h1].l]-l[q1[h1].l]+1;
			g%=mod;
			q1[h1].l++;
			if(q1[h1].l>q1[h1].r){
				++h1;
			}
			q2[h2].l++;
			if(q2[h2].l>q2[h2].r){
				++h2;
			}
		}
		g*=ny[i];
		g%=mod;
		z*=ny[i];
		z%=mod;
		nz*=r[i]-l[i]+1;
		nz%=mod;
		sum*=ny[i];
		sum%=mod;
		ans+=sum;
		ans%=mod;
	}
	cout<<(2*ans-n+mod)%mod;
	return 0;
}
```
