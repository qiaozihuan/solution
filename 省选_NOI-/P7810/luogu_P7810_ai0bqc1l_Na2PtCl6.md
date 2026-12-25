### 本题解法
首先，我们可以想到设 $f(i)$ 为 $[1, i]$ 的元素最多能分成几份，然后就可以列出一下状态转移方程
$$ f(j)=\operatorname{max}{\{f(j),f(i)+1\}}(j>i,\operatorname{gcd}(a_i,a_j)>1,a_j>a_i)$$

我们发现，如果把每个数质因数分解，然后对每个质因数分别维护，就成了实现

$$ f(p,j)=\operatorname{max}\{f(p,j),f(p,i)+1\}(j>i,a_j>a_i)$$

考虑对每一个质因数开一颗区间取 max ，单点求值的线段树去维护这个东西。可以这么做的原因是前面对后面没有影响，且贡献可以重复计算。

### 本题代码
```cpp
#include<bits/stdc++.h>
#define ls lver[ver]
#define rs rver[ver]
using namespace std;
const int maxn=1e5+4;
char notpr[maxn];
int n,cnt,a[maxn],cpy[maxn],rk[maxn],f[maxn],lver[maxn<<8],rver[maxn<<8],val[maxn<<8];
vector< int > compo,pr; 
map< int,int > rt; 

void getpr(){
	int lim=100000;
	for(int i=2;i<=lim;i++){
		if(!notpr[i])
			pr.push_back(i);
		for(int j:pr){
			if(i%j==0||i*j>lim)
				break;
			notpr[i*j]=1;
		}
	}
}

void sep(int k){
	compo.clear();
	for(int i:pr){
		if(i*i>k)
			break;
		if(k%i==0)
			compo.push_back(i);
		while(k%i==0)	
			k/=i;
	}
	if(k>1)
		compo.push_back(k);
}

void modify(int l,int r,int &ver,int start,int end,int v){
	if(!ver)
		ver=++cnt;
	if(start<=l&&r<=end){
		val[ver]=max(val[ver],v);
		return ;
	}
	int mid=(l+r)>>1;
	if(start<=mid)
		modify(l,mid,ls,start,end,v);
	if(end>mid)
		modify(mid+1,r,rs,start,end,v);
}

int query(int l,int r,int ver,int p){
	int ret=-2;
	while(l<r){
		if(!ver)
			return ret;
		ret=max(ret,val[ver]);
		int mid=(l+r)>>1;
		if(p<=mid)
			r=mid,ver=ls;
		else
			l=mid+1,ver=rs;
	}
	if(!ver)
		return ret;
	ret=max(ret,val[ver]);
	return ret;
}

void init(){
	for(int i=1;i<=n;i++)
		cpy[i]=a[i];
	sort(cpy+1,cpy+n+1);
	int R=unique(cpy+1,cpy+n+1)-cpy;
	for(int i=1;i<=n;i++)
		rk[i]=lower_bound(cpy+1,cpy+R,a[i])-cpy;
}

void dp(){
	memset(val,-0x3f,sizeof(val));
	memset(f,-1,sizeof(f));
	f[0]=0;
	for(int i=1;i<=n;i++){
		sep(a[i]);
		for(int j:compo){
			f[i]=max(f[i],query(1,n,rt[j],rk[i])+1);
			if(f[i-1]>=0)
				modify(1,n,rt[j],rk[i]+1,n,f[i-1]);
		}
	}
}

int main(){
	getpr();
	scanf("%d",&n);
	for(int i=1;i<=n;i++)
		scanf("%d",&a[i]);
	init();
	dp();
	printf("%d\n",f[n]);
	return 0;
} 
```
### Bonus Version
如果把 $\operatorname{gcd}(a_l,a_r)>1$ 改成 $\operatorname{gcd}(a_l,a_{l+1}...,a_{r-1},a_r)$ 呢？

其实转移方程就只有一点点不一样的地方，实现起来区别也不会很大。

先建维护区间 $\operatorname{gcd}$ 的 st 表，用 st 表上二分求出每个 $l$ 最远能取的 $r$ 的范围，然后就用二维线段树维护区间取 $\operatorname{max}$ 和单点求值来维护 $f$。
