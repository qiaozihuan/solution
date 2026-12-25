枚举答案位数，对每一位进行分类讨论。

设 $n=p_1^{a_1}p_2^{a_2}\cdots p_k^{a_k}$，则 $n$ 的约数个数为 $(a_1+1)(a_2+1)\cdots (a_k+1)$。所以可以得到以下结果

- $1$ 位数时，只有 $1$ 满足条件。
- $2$ 位数时，只有 $p$ 满足条件。
- $3$ 位数时，只有 $p^2$ 满足条件。
- $4$ 位数时，只有 $p^3$ 或 $pq$ 满足条件。
- $5$ 位数时，只有 $p^4$ 满足条件。
- $6$ 位数时，只有 $p^5$ 或 $p^2q$ 满足条件。
- $7$ 位数时，只有 $p^6$ 满足条件。
- $8$ 位数时，只有 $p^7$ 或 $p^3q$ 或 $pqr$ 满足条件。
- $9$ 位数时，只有 $p^8$ 或 $p^2q^2$ 满足条件。

筛出 $1$ 到 $2\times 10^7$ 的质数，对于 $p^k$ 形式的数可以直接暴力枚举，而 $p^kq^l$ 形式的数可以枚举 $p$，再二分出 $q$ 的范围，可以发现这样枚举的次数不会超过 $168$。

$pqr$ 可以先设 $p<q<r$，然后枚举 $p,q$，二分出 $r$ 的范围，这样枚举的次数不会超过 $12000$。

这样这题就做完了。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,p[2114514],tot,l,r,ans;
bitset<21145141>b;
const int t[9]={0,1,5,26,169,1230,9593,78499,1329944};
inline int read(){
	int x=0,f=1;char ch=getchar();
	for(;ch>'9'||ch<'0';ch=getchar())if(ch=='-')f=-1;
	for(;ch>='0'&&ch<='9';ch=getchar())x=(x<<1)+(x<<3)+(ch^48);
	return x*f;
}
inline int qp(int x,int y){
	int ans=1;
	for(;y;y>>=1){
		if(y&1)ans=ans*x;
		x=x*x;
	}
	return ans;
}
inline int er1(int l,int r,int v,int k){
	int mid,ans=l-1;
	for(;l<=r;){
		mid=(l+r)>>1;
		if(p[mid]*v<=k)ans=mid,l=mid+1;
		else r=mid-1;
	}
	return ans;
}
inline int er2(int l,int r,int v,int k){
	int mid,ans=l-1;
	for(;l<=r;){
		mid=(l+r)>>1;
		if(p[mid]*p[mid]*v<=k)ans=mid,l=mid+1;
		else r=mid-1;
	}
	return ans;
}
inline int qry(int l,int r,int w){
	int ans=0;
	if(w==1)ans=(l==1);
	else if(w==2)ans=er1(t[2],t[3],1,r)-er1(t[2],t[3],1,l-1);
	else if(w==3)for(int i=5;i<=11;i++)ans+=l<=p[i]*p[i]&&p[i]*p[i]<=r;
	else if(w==4){
		for(int i=1;i<=25;i++)ans+=er1(i+1,t[5],p[i],r)-er1(i+1,t[5],p[i],l-1);
		for(int i=5;i<=8;i++)ans+=l<=qp(p[i],3)&&qp(p[i],3)<=r;
	}
	else if(w==5)ans+=(l<=14641&&14641<=r)+(l<=28561&&28561<=r)+(l<=83521&&83521<=r);
	else if(w==6){
		for(int i=1;i<=168;i++)ans+=er1(1,t[7],p[i]*p[i],r)-er1(1,t[7],p[i]*p[i],l-1)-(l<=qp(p[i],3)&&qp(p[i],3)<=r);
		ans+=(l<=161051&&161051<=r)+(l<=371293&&371293<=r);
	}
	else if(w==7)ans+=(l<=1771561&&1771561<=r)+(l<=4826809&&4826809<=r);
	else if(w==8){
		for(int i=1;i<=90;i++)ans+=er1(1,t[8],p[i]*p[i]*p[i],r)-er1(1,t[8],p[i]*p[i]*p[i],l-1)-(l<=qp(p[i],4)&&qp(p[i],4)<=r);
		for(int i=1;i<=90;i++)for(int j=i+1;p[i]*p[j]*p[j]<=r;j++)ans+=er1(j+1,t[8],p[i]*p[j],r)-er1(j+1,t[8],p[i]*p[j],l-1);
		ans+=(l<=19487171&&19487171<=r)+(l<=62748517&&62748517<=r);
	}
	else if(w==9){
		for(int i=1;i<=91;i++)ans+=er2(i+1,t[7],p[i]*p[i],r)-er2(i+1,t[7],p[i]*p[i],l-1);
		ans+=(l<=214358881&&214358881<=r)+(l<=815730721&&815730721<=r);
	}
	return ans;
}
signed main(){
	for(int i=2;i*i<21000000;i++)if(!b[i])for(int j=i*i;j<21000000;j+=i)b.set(j);
	for(int i=2;i<21000000;i++)if(!b[i])p[++tot]=i;
	n=read();
	for(;n;n--){
		l=read();r=read();ans=0;
		for(int i=1,j=1;i<=r;i*=10,j++)if(l<=i*10-1)ans+=qry(max(l,i),min(r,i*10-1),j);
		cout<<ans<<'\n';
	}
	return 0;
}
/*
*/

```
