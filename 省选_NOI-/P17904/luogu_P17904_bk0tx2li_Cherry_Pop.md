## 思路

不难注意到若墙 $k$ 在风 $x$ 下安全，那么对 $x$ 的每个质因子 $p$，都有 $p\nmid \binom{k}{i}\quad (1\le i\le k)$。由 Lucas 定理，这等价于令 $m=k+1$，则 $m=u\cdot p^e,\quad 1\le u<p$。那么答案就是在区间 $[l,r]$ 风中有多少墙安全。

若 $x$ 有至少两个不同质因子，设 $p$ 是最小质因子，$q$ 是第二小质因子。则安全条件等价于：

令 $m=k+1$ 满足 $m=u p^e\ (1\le u<p),\quad m<q$。

若 $x$ 是质数幂，则没有第二小质因子，可看成 $q=+\infty$。  

若 $x=1$，则所有墙都安全，贡献为 $n$。

于是对 $x\ge 2$，令

$$M=\min(n+1,\ q-1)$$

若 $q=+\infty$ 则 $M=n+1$。

则

$$S(x)=\sum_{e\ge 0}\min\left(p-1,\left\lfloor\frac{M}{p^e}\right\rfloor\right)-1.
$$

减 $1$ 是因为 $k=0\Rightarrow m=1$ 不属于 $1\le k\le n$。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
int rd(){
	int x=0;bool f=0;char ch=getchar();
	while(ch>'9'||ch<'0'){
		if(ch=='-')f=1;
		ch=getchar();
	}do{x=(x<<3)+(x<<1)+(ch^48);ch=getchar();}while(ch>='0'&&ch<='9');
	return f?-x:x;
}
int n=rd(),l=rd(),r=rd();
long long ans,pw3[25];
uint16_t mp[30000001];
vector<int>v;
long long sv(int p,int k){
	if(p==2)return 31-__builtin_clz(k);
	if(p==3){
		int id=upper_bound(pw3,pw3+25,k/2)-pw3;
		return 2ll*id+k/pw3[id]-1;
	}
	long long R=k/(p-1),j=1,sum=0;
	while(j<=R)j*=p,sum++;
	return (p-1)*sum+k/j-1;
}
signed main(){
	pw3[0]=1;for(int i=1;i<25;i++)pw3[i]=pw3[i-1]*3;
	if(l==1)ans+=n;
	if(r!=1){
		for(int i=2;i<=r;i++){
			if(!mp[i])v.push_back(i);
			for(int j:v){
				if(1ll*i*j>r)break;
				mp[i*j]=j;
				if(i%j==0)break;
			}
		}
		for(int i=max(2,l),p,k,j;i<=r;i++){
			p=mp[i];
			if(!p){
				p=i,j=1;
				if(p>n+1){ans+=n;continue;}
			}
			else{
				j=i;
				if(p==2)while((j&1)==0)j>>=1;
				else while(j%p==0)j/=p;
			}
			if(j==1)k=n+1;
			else k=min(n+1,mp[j]?mp[j]-1:j-1);
			ans+=sv(p,k);
		}
	}
	printf("%lld",ans);
	return 0;
}
```
