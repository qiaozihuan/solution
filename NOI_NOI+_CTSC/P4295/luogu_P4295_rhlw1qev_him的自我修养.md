~~给小学生在赛场上做紫题不要命啦！~~

## solution

直接求 $n$ 元 $d$ 层树不太好求，所以考虑把 $dp_i$ 表示为不超过深度不超过 $i$ 的 $n$ 元 $d$ 层树。

转移方程就是 $dp_i=(dp_{i-1})^n+1$。

至于为什么，因为加一层就相当于新建一个根节点，这个根节点可以是叶子结点，情况 $+1$，否则就有 $n$ 个孩子节点，每个节点有 $dp_{i-1}$ 种选择，根据乘法原理，就有 $(dp_{i-1})^n$ 种选择，加起来就是上面的转移方程。

答案就是 $dp_d-dp_{d-1}$。

## code
```
#include <bits/stdc++.h>
using namespace std;
int n,d;
struct node{
	int len,a[1000];
}dp[40],b,c,p,val;
node sum(node a,node b){
	memset(c.a,0,sizeof(c.a));
	c.len=max(a.len,b.len)+1;
	for(int i=1;i<=c.len;i++){
		c.a[i]+=a.a[i]+b.a[i];
		c.a[i+1]+=c.a[i]/10000;
		c.a[i]%=10000;
	}
	while(c.len && !c.a[c.len]) c.len--;
	return c;
}
node sub(node a,node b){
	memset(c.a,0,sizeof(c.a));
	c.len=max(a.len,b.len);
	for(int i=1;i<=a.len;i++){
		c.a[i]=a.a[i]-b.a[i];
		if(c.a[i]<0) c.a[i]+=10000,a.a[i+1]--;
	}
	while(c.len && !c.a[c.len]) c.len--;
	return c;
}
node mul(node a,node b){
	memset(c.a,0,sizeof(c.a));
	c.len=(a.len+b.len)*2;
	for(int i=1;i<=a.len;i++){
		for(int j=1;j<=b.len;j++){
			c.a[i+j-1]+=a.a[i]*b.a[j];
			c.a[i+j]+=c.a[i+j-1]/10000,c.a[i+j-1]%=10000;
		}
	}	
	while(c.len && !c.a[c.len]) c.len--;
	return c;
}
int main(){
	cin >>n>>d;
	dp[0].a[1]=dp[0].len=val.a[1]=val.len=1;
	for(int i=1;i<=d;dp[i++]=sum(b,val)){
		memset(b.a,0,sizeof(b.a));
		p=dp[i-1];
		b.a[1]=b.len=1;
		int k=n;
		while(k){
			if(k&1) b=mul(b,p);
			p=mul(p,p);
			k>>=1;
		}
	}
	dp[d]=sub(dp[d],dp[d-1]);
	printf("%d",dp[d].a[dp[d].len]);
	for(int i=dp[d].len-1;i;i--){
		printf("%04d",dp[d].a[i]);
	}
	return ovo;
}
```
