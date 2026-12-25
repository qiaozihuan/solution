## P4834 萨塔尼亚的期末考试

[题目传送门](https://www.luogu.com.cn/problem/P4834)。\
被这题折磨了好久，细节还是挺多的（尤其是取模）。\
[提交记录](https://www.luogu.com.cn/record/list?pid=P4834\&user=1865558)。

## 题目思路

题面十分长，但是其实挺简洁，就是：

$$
\frac{\sum_{i=1}^{n} iF_i}{\frac{n(n+1)}{2}}
$$

其中 $F_i$ 代表 斐波那契数列的第 $i$ 项。

### 思路：

分母很好求，主要是分子 $n$ 的数据范围太大，无法暴力求得。\
考虑**矩阵加速**实现。\
推式子：

$$
\sum_{i=1}^{n} iF_i
$$

$$
= n \sum_{i=1}^{n} F_i - (F_{n+1} + F_n + ... + F_5 + F_4 + F_1 - (n-2))
$$

$$
= n \sum_{i=1}^{n} F_i - (\sum_{i=1}^{n+1}F_i -1 -n)
$$

$$
= n \sum_{i=1}^{n} F_i - (F_{n+3} -2 -n)
$$

$$
= nF_{n+2} - F_{n+3} + 2 + n - n
$$

$$
= nF_{n+2} - F_{n+3} + 2
$$

### 实现：

运用矩阵快速幂实现，不要忘记**取模**。

### AC CODE:

```cpp
#include <bits/stdc++.h>
using namespace std;
long long a[5][5],c[5][5];
long long res[5][5];
const int m=998244353;
void mul(long long a[5][5],long long b[5][5],long long c[5][5]){
	memset(res,0,sizeof(res));
	for(int i=1;i<=2;i++){
		for(int j=1;j<=2;j++){
			for(int p=1;p<=2;p++){
				res[i][j]=(res[i][j]+1ll*a[i][p]*b[p][j]%m)%m;
			}
		}
	}
	for(int i=1;i<=2;i++){
		for(int j=1;j<=2;j++){
			c[i][j]=res[i][j];
		}
	}
}
void q(long long a[5][5],long long b,long long c[5][5]){
	if(b==0){
		memset(c,0,sizeof(c));
		for(int i=1;i<=2;i++)
		c[i][i]=1;
		return ;
	}
	if(b%2==1){
		q(a,b-1,c);
		mul(c,a,c);
		return ;
	}
	q(a,b/2,c);
	mul(c,c,c);
	return ;
}
long long fibo(long long n){
    memset(a,0,sizeof(a));
    memset(c,0,sizeof(c));
    if(n==1||n==2)return 1;
    a[1][1]=1;a[1][2]=1;
    a[2][1]=1;a[2][2]=0;
	q(a,n-2,c);
	return (c[1][1]+c[2][1])%m;
}
long long ksm(long long a,long long b){
	if(b==0)return 1;//边界
	if(b%2==1)return 1ll*ksm(a,b-1)*a%m;
	long long r=ksm(a,b/2)%m;
	return 1ll*r*r%m;
}
int main(){
    int t;cin>>t;
    while(t--){
        long long n;cin>>n;
        long long Fn2=fibo(n+2)%m;
        long long Fn3=fibo(n+3)%m;
        long long sum=2*(((n*Fn2%m-Fn3)%m+m)%m+2)%m;
        long long SUM=n%m*(n+1)%m;
        long long niyuan=ksm(SUM,m-2)%m;
        cout<<sum*niyuan%m<<"\n";
    }
    return 0;
}
```
