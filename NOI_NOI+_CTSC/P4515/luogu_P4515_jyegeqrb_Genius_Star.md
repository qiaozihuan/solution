### 思路：

#### Sub1：

首先考虑容斥原理，因为要求被覆盖奇数次的位置，所以要重新求一个容斥系数 $f(i)$，要使得：

$$\sum_{i=0}^n C_{n,i} \times f(i) = [2 \nmid n]$$

发现符合二项式反演的式子，令 $g(i)= [ 2 \nmid i]$，则推出：

$$\begin{cases} g(n) = \sum\limits_{i=0}^n C_{n,i} \times f(i) \\ f(n) = \sum\limits_{i=0}^n C_{n,i} \times (-1)^{n-i} \times g(i)\end{cases}$$

因为 $i$ 为偶数的时候没有贡献，所以只用看 $n$ 的奇偶性，则原式可以化为：

$$(-1)^{n-1} \sum_{i=0}^n C_{n,i}  \times g(i)$$

发现 $g(i)$ 是一个 $0/1$ 交替的序列，无法直接套用二项式定理。

考虑一个加减消元：

$$(a+b)^n + (a-b)^n = \sum_{i=0}^n C_{n,i} \times a^{n-i}  \times b_i + \sum_{i=0}^n (-1)^i \times C_{n,i} \times a^{n-i}  \times b_i$$

因为有同类项，是可以合并的，则当 $2 \nmid i$ 时，该项直接为 $0$，即可以转化为：

$$2 \times \sum_{i=0}^n [2 \nmid i] C_{n,i} \times a^{n-i} \times b_i = 2 \times \sum_{i=0}^n g(i) \times C_{n,i} \times a^{n-i} \times b_i$$

原式是：

$$\sum_{i=0}^n C_{n,i} \times  1^{n-i} \times 1^i \times g(i) = \frac{(1-1)^n + (1+1)^n}{2} = 2^{n-1}$$

所以得：

$$f(n) = (-2)^{n-1}$$

#### Sub2：

现在想一下如何求两个三角形的交，首先有两个结论：

- 两个三角形的交一定也是一个三角形（后称新三角）。

- 新三角的三条边是由原来两三角形的边组成的。

对于一个三角形有三个元素 $(X_i,Y_i,R_i)$ 和三条边其三条边所在的直线解析式分别是：

- 底：$y=Y_i$。

- 高：$x=X_i%$。

- 斜边：$x+y=X_i+Y_i+R_i$。

对于两个三角形 $(X_i,Y_i,R_i)$ 和 $(X_j,Y_j,R_j)$；画一下图可知，新三角的底所在的直线为 $y=\max(Y_i,Y_j)$，高所在的直线为 $x=\max(X_i,Y_i)$，斜边所在的直线为 $x+y=\min(X_i+Y_i+R_i,X_j+Y_j+R_j)$。

那么可以得到新三角的三元素为 $(\max(X_i,Y_i),\max(Y_i,Y_j),\min(X_i+Y_i+R_i,X_j+Y_j+R_j)-\max(X_i,Y_i)-\max(Y_i,Y_j))$，若新的 $R \le 0$，那么这两个三角形就不存在交集。

每次求出交的时间复杂度是 $O(1)$ 的。

-----

于是直接枚举二进制的全集，算出这些三角形的并，然后乘上容斥系数计算即可，时间复杂度为 $O(2^N \times N)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define NLL Node(0,0,0)
using namespace std;
typedef long long ll;
typedef double db;
const ll N=12;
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
struct Node{
	ll x,y,r;
	Node(ll _x,ll _y,ll _r){
		x=_x;
		y=_y;
		r=_r;
	}
	Node(){}
	bool operator==(const Node&rhs)const{
		return x==rhs.x&&y==rhs.y&&r==rhs.y;
	} 
}a[N];
ll n,sum;
db ans;
Node t;
Node merge(Node x,Node y){
	Node ans;
	ans.x=max(x.x,y.x);
	ans.y=max(x.y,y.y);
	ans.r=min(x.x+x.y+x.r,y.x+y.y+y.r)-ans.x-ans.y;
	if(ans.r<=0)
	  ans=NLL;
	return ans;
}
ll size(Node x){
	return x.r*x.r;
}
int main(){
	n=read();
	for(int i=1;i<=n;i++)
	  a[i]={read(),read(),read()};
	for(int i=1;i<(1ll<<n);i++){
		sum=0; 
		for(int j=1;j<=n;j++){
			if((i>>(j-1))&1ll){
				if(sum)
				  t=merge(t,a[j]);
				else
				  t=a[j];
				sum++;
			}
		}
		if((sum-1)&1ll)
		  ans-=(1ll<<(sum-1))*size(t);
		else
		  ans+=(1ll<<(sum-1))*size(t);
	}
	printf("%.1lf\n",ans/2.00);
	return 0;
}
```
