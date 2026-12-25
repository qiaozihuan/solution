[或许更好的阅读体验：莫比乌斯反演学习笔记](https://www.cnblogs.com/rgw2010/p/18180275)

## 杜教筛：

求 $s(n)=\sum\limits_{i=1}^n f(i)$，其中 $f$ 为积性函数。

时间复杂度为 $O(n^{\frac{2}{3}})$。

### 思路：

构造出一个积性函数 $g$，使得 $f * g$ 的前缀和容易计算。

根据递推式：

$$g(1) \times s(n)=\sum_{i=1}^n (f \times g)(i) - \sum_{i=2}^n g(i) \times s(\frac{n}{i})$$

然后可以递推计算 $s(n)$。

### 证明：

$$\begin{aligned}
LHS &= \sum_{i=1}^n (f * g)(i) \\ 
&=\sum_{i=1}^n \sum_{d \mid i} f(\frac{i}{d}) \times g(d) \\
&= \sum_{i=1}^n \sum_{d=1}^n [d\mid i] f(\frac{i}{d}) \times g(d)\\
&=\sum_{d=1}^n \sum_{i=1}^n [d\mid i] f(\frac{i}{d}) \times g(d) \\
&=\sum_{d=1}^n \sum_{i=1}^{\frac{n}{d}} f(i) \times g(d)\\
&=\sum_{d=1}^n s(\frac{n}{d}) \times g(d)\\
&=g(1) \times s(n) + \sum_{d=2}^n s(\frac{n}{d}) \times g(d)
\end{aligned}$$

**常用优化：**

- 使用线性筛预处理出 $n$ 较小时的 $s(n)$ 来剪枝。

- 使用哈希表做记忆化剪枝。

- 使用整除分块做递归。

#### 例题 [P4213 【模板】杜教筛](https://www.luogu.com.cn/problem/P4213)

给定一个正整数 $n$，求

$$ans_1=\sum_{i=1}^n\varphi(i)$$

$$ans_2=\sum_{i=1}^n \mu(i)$$

**思路：**

因 $\varphi * 1=id$，则：

$$\begin{aligned} s(n) & =\sum_{i=1}^n id(i)  - \sum_{i=2}^n s(\frac{n}{i}) \\ &=\frac{n \times (n+1)}{2} - \sum_{i=2}^n s(\frac{n}{i}) \end{aligned}$$

递推求解即可。

因 $\mu * 1 = \varepsilon$，则：

$$\begin{aligned} s(n) & =\sum_{i=1}^n \varepsilon(i)  - \sum_{i=2}^n 1(i) \times s(\frac{n}{i}) \\ &=1 - \sum_{i=2}^n s(\frac{n}{i}) \end{aligned}$$

递推求解即可。

**[link](https://www.luogu.com.cn/record/141612759)**

### 完整代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef double db;
const ll T=10001000;
inline ll read(){
    ll x=0,f=1;
    char c=getchar();
    while(c<'0'||c>'9'){
        if(c=='-')
          f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9'){
        x=(x<<1)+(x<<3)+(c^48);
        c=getchar();
    }
    return x*f;
}
inline void write(ll x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9)
	  write(x/10);
	putchar(x%10+'0');
}
int t,cnt,n;
short M[T];
int P[T];
ll phi[T];
bool f[T];
unordered_map<ll,ll> A,B;
void init(){
	phi[1]=M[1]=1;
	for(int i=2;i<T;i++){
		if(!f[i]){
			P[++cnt]=i;
			M[i]=-1;
			phi[i]=i-1;
		}
		for(int j=1;j<=cnt&&i*P[j]<T;j++){
			f[i*P[j]]=1;
			if(i%P[j]){
				phi[i*P[j]]=phi[i]*phi[P[j]];
				M[i*P[j]]=-M[i];
			}
			else{
				phi[i*P[j]]=phi[i]*P[j];
				break;
			}
		}
	}
	for(int i=1;i<T;i++){
		M[i]+=M[i-1];
		phi[i]+=phi[i-1];
	}
}
ll S(ll l,ll r){
	return (l+r)*(r-l+1)/2;
}
ll dfs1(ll n){
	if(n<T)
	  return phi[n];
	if(A[n])
	  return A[n];
	ll l,r,ans=S(1,n);
	for(l=2;l<=n;l=r+1){
		r=n/(n/l);
		ans-=(r-l+1)*dfs1(n/l);
	}
	A[n]=ans;
	return ans;
}
ll dfs2(ll n){
	if(n<T)
	  return M[n];
	if(B[n])
	  return B[n];
	ll l,r,ans=1;
	for(l=2;l<=n;l=r+1){
		r=n/(n/l);
		ans-=(r-l+1)*dfs2(n/l);
	}
	B[n]=ans;
	return ans;
}
int main(){
	init();
	t=read();
	while(t--){
		n=read();
		write(dfs1(n));
		putchar(' ');
		write(dfs2(n));
		putchar('\n');
	}
	return 0;
}
```

几年前写的了，码风过于奇怪，见谅。
