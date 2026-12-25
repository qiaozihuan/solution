先考虑 $q=0$ 的情况怎么做。

定义 $f_{i,0/1,0/1}$ 为考虑到第 $i$ 个数，是不是一直选择上界，当前是否选择 $1$。

转移方程比较抽象，但很稍微想一下很容易理解，把这里想明白了基本就做出来了。

$$f_{i,0,1}=f_{i-1,0,0}+f_{i-1,0,1}$$
$$f_{i,0,0}=9\times f_{i-1,0,0}+8\times f_{i-1,0,1}+\begin{cases}
	f_{i-1,1,0}\times (a_i-1)+f_{i-1,1,1}\times(a_i-2)& 3<a_i<9\\
	f_{i-1,1,0}\times(a_i-1)+f_{i-1,1,1}\times(a_i-1) & 1<a_i\le3\\
	f_{i-1,1,0}+f_{i-1,1,1} & 1<a_i\le3\\
\end{cases}$$
$$f_{i,0,1}=f_{i-1,0,0}+f_{i-1,0,1}+
\begin{cases}
  f_{i-1,1,0}+f_{i-1,1,1} & 1<a_i<9\\
  0 & a_i<1\\
\end{cases}$$
$$f_{i,1,0}=
\begin{cases}
  f_{i-1,1,0} & a_i=3\\
  0 & a_i=1\\
  f_{i-1,1,0}+f_{i-1,1,1} & a_i\ne1,3\\
\end{cases}$$
$$f_{i,1,1}=
\begin{cases}
  f_{i-1,1,0}+f_{i-1,1,1} & a_i=1\\
  0 & a_i\ne1\\
\end{cases}$$

初始化 $f_{0,1,0}=1$ 即可，答案为 $f_{n,0,0}+f_{n,0,1}+f_{n,1,0}+f_{n,1,1}$。

为了美观，这里仅展示部分代码（绝对不是作者码风太丑了，甚至取模都是乱的）
```
f[i][0][0]=(f[i-1][0][0]*9+f[i-1][0][1]*8)%mod;
f[i][0][1]=(f[i-1][0][0]+f[i-1][0][1])%mod;
if(a[i]>0){
	if(a[i]>3){
		f[i][0][0]+=(f[i-1][1][0]*(a[i]-1)+f[i-1][1][1]*(a[i]-2))%mod;
		f[i][0][1]+=(f[i-1][1][0]+f[i-1][1][1])%mod;
	}
	else if(a[i]>1){
		f[i][0][0]+=(f[i-1][1][0]*(a[i]-1)+f[i-1][1][1]*(a[i]-1))%mod;
		f[i][0][1]+=(f[i-1][1][0]+f[i-1][1][1])%mod;
	}	
	else{
		f[i][0][0]+=(f[i-1][1][0]+f[i-1][1][1])%mod;
	}
}
if(a[i]==3)f[i][1][0]=f[i-1][1][0];
else if(a[i]==1)f[i][1][1]=f[i-1][1][0]+f[i-1][1][1];
else f[i][1][0]=f[i-1][1][0]+f[i-1][1][1];
f[i][0][0]%=mod;
f[i][0][1]%=mod;
f[i][1][0]%=mod;
f[i][1][1]%=mod;
```

考虑全分，我们可以把每次转移变成一个矩阵，也就是动态DP，用线段树做一下就好了。

总复杂度为 $O(q \log n+n \log n)$

作者代码过于丑陋，最好不要看。

```
#include<bits/stdc++.h>
#define qwe(i,l,r)for(int i=l;i<=r;++i)
#define ewq(i,l,r)for(int i=l;i>=r;--i)
#define mkp make_pair
#define int long long
#define You_have_no_eggs 0
using namespace std;
inline int read(){
	int x=0,f=1;char ch=getchar();
	while(ch<'0'||ch>'9'){
		f=ch=='-'?-f:f;
		ch=getchar();
	}
	while(ch>='0'&&ch<='9'){
		x=(x<<3)+(x<<1)+(ch^48);
		ch=getchar();
	}
	return f*x;
}
int Max(int a,int b){
	return a>b?a:b; 
}
int Min(int a,int b){
	return a<b?a:b;
}
const int N=1e5+5,mod=1e9+7;
int n,Q;
char s[N];
int b[N],f[N][2][2];
struct node{
	int a[4][4];
	node(){
		memset(a,0,sizeof a);
	}
	node operator*(const node &b)const{
		node ans;
		qwe(i,0,3){
			qwe(j,0,3){
				qwe(k,0,3){
					(ans.a[i][j]+=b.a[i][k]*a[k][j])%=mod;
				}
			}
		}
		return ans;  
	}  
}a[N],sum[N<<2],_1;
node qwq(int v){
	node tot;
	tot.a[0][0]=9;tot.a[0][1]=8;tot.a[1][0]=1;tot.a[1][1]=1;
	if(v>0){
		if(v>3){
			tot.a[0][2]+=v-1;
			tot.a[0][3]+=v-2;
			tot.a[1][2]+=1;
			tot.a[1][3]+=1;
		}
		else if(v>1){
			tot.a[0][2]+=v-1;
			tot.a[0][3]+=v-1;
			tot.a[1][2]+=1;
			tot.a[1][3]+=1;
		}
		else{
			tot.a[0][2]+=1;
			tot.a[0][3]+=1;
		}
	}
	if(v==3){
		tot.a[2][2]+=1;
	}
	else if(v==1){
		tot.a[3][2]+=1;
		tot.a[3][3]+=1;
	}
	else{
		tot.a[2][2]+=1;
		tot.a[2][3]+=1;
	}
	return tot; 
}
void build(int k,int l,int r){
	if(l==r){
		sum[k]=a[l];
		return;
	}
	int mid=l+r>>1;
	build(k<<1,l,mid);
	build(k<<1|1,mid+1,r);
	sum[k]=sum[k<<1]*sum[k<<1|1];
}
void c(int k,int l,int r,int x,int v){
	if(l==x&&r==x){
		sum[k]=qwq(v);
		return;
	}
	if(l>x||r<x)return;
	int mid=l+r>>1;
	c(k<<1,l,mid,x,v);
	c(k<<1|1,mid+1,r,x,v);
	sum[k]=sum[k<<1]*sum[k<<1|1];
}
node q(int k,int l,int r,int x,int y){
	if(l>=x&&r<=y)return sum[k];
	if(l>y||r<x)return _1;
	int mid=l+r>>1;
	return q(k<<1,l,mid,x,y)*q(k<<1|1,mid+1,r,x,y);
}
signed main(){
	qwe(i,0,3)_1.a[i][i]=1;
	n=read();Q=read();
	scanf("%s",s+1);
	qwe(i,1,n)b[i]=s[i]^48;
	qwe(i,1,n)a[i]=qwq(b[i]);
	build(1,1,n);
	node v=q(1,1,n,1,n);
	printf("%lld\n",(v.a[0][2]+v.a[1][2]+v.a[2][2]+v.a[3][2])%mod);
	while(Q--){
		int op=read(),x=read(),y=read();
		if(op==1){
			node u=q(1,1,n,x,y);
			printf("%lld\n",(u.a[0][2]+u.a[1][2]+u.a[2][2]+u.a[3][2])%mod);
		}
		else c(1,1,n,x,y);
	}
	return You_have_no_eggs;
}
```
